# Bench Studio â€” como funciona por dentro

Documento de referÃªncia. O `README.md` Ã© para instalar e usar; este Ã© para
entender por que o sistema Ã© assim, e onde mexer quando precisar mudÃ¡-lo.

VersÃ£o descrita: **1.3.2**. MediÃ§Ãµes feitas em 2026-08-17.

---

## 1. O que o sistema Ã©

Um agregador local. Ele guarda as suas chaves, conhece o formato que cada modelo
espera, reescreve o seu pedido no estilo daquele modelo, envia, acompanha, baixa
o arquivo e anota o custo.

Nada disso Ã© difÃ­cil â€” e esse Ã© justamente o ponto. Ã‰ a camada pela qual os
serviÃ§os de wrapper cobram assinatura.

**NÃ£o hÃ¡ nenhum LLM gerenciando o sistema.** Roteamento, catÃ¡logo, preÃ§o,
disponibilidade, curadoria, retry e polling sÃ£o cÃ³digo determinÃ­stico. O modelo
Ã© ferramenta contratada por tarefa, nunca gerente. Ã‰ por isso que o custo Ã©
previsÃ­vel.

---

## 2. Anatomia: dois processos

| Processo | O quÃª | Porta | Entrega |
|---|---|---|---|
| **Vite** | servidor da interface | 5200 | HTML, CSS, JS â€” o molde vazio da tela |
| **Express** | a API | 8787 | modelos, resultados, mÃ­dia, ledger, configuraÃ§Ã£o |

O navegador carrega a casca do Vite; a casca pergunta os dados Ã  API. O Vite
repassa `/api`, `/media`, `/previews`, `/inputs` e `/projects` para a API, entÃ£o
do ponto de vista do navegador tudo vem da 5200.

Essa separaÃ§Ã£o tem consequÃªncia de seguranÃ§a â€” veja Â§8.

---

## 3. A camada PROVIDERS

O nÃºcleo nÃ£o sabe o que Ã© fal, Agnes ou Kling. Ele conhece **um contrato**, e
cada provedor o implementa:

```
submit(modelId, params)  â†’ job
poll(job)                â†’ { status, outputs }
quote(modelId, params)   â†’ { value, unit }   // orÃ§amento antes de rodar
actual(job)              â†’ custo real medido
availability()           â†’ { available, reason, hint }
accepts                  â†’ que formato de referÃªncia o provedor aceita
```

O modelo declara o backend pelo campo `provider` no registry. Ausente = `fal`,
entÃ£o as 37 rotas originais continuaram funcionando sem alteraÃ§Ã£o no dia em que
a camada nasceu.

**Os cinco provedores (73 modelos):**

| Provedor | Modelos | CobranÃ§a | AutenticaÃ§Ã£o |
|---|---|---|---|
| fal.ai | 37 | dÃ³lar, preÃ§o ao vivo | `FAL_KEY` |
| Kling | 26 | crÃ©ditos do plano | CLI oficial com OAuth |
| Agnes AI | 4 | zero | `AGNES_API_KEY` |
| kie.ai | 4 | crÃ©ditos | `KIE_API_KEY` |
| ARCKHÉimg | 2 | zero (local, sua GPU) | nenhuma |

### Armadilhas medidas, por provedor

**Agnes** â€” nÃ£o Ã© local: Ã© gateway em `apihub.agnes-ai.com`. Recusa portuguÃªs
com HTTP 400 no filtro de conteÃºdo, entÃ£o o refino Ã© obrigatÃ³rio, nÃ£o enfeite.
503 pede backoff; 429 pede recuo de 70s; o polling Ã© espaÃ§ado em 15s porque a
prÃ³pria consulta de status tem limite de taxa. 400/404 na consulta significa job
morto, nÃ£o "esperando". Teto de 2 referÃªncias.

**kie.ai** â€” `createTask` + polling em `recordInfo` (o `getTask` de projetos
antigos estÃ¡ aposentado e devolve 404). CÃ³digo 422 `recordInfo is null` nos
primeiros segundos Ã© espera, nÃ£o falha. **HTTP 200 com cÃ³digo interno diferente
de 200 Ã© recusa** â€” tratar sÃ³ o status HTTP deixaria a falha passar por sucesso.
ReferÃªncia exige URL pÃºblica; data URI nÃ£o serve.

**Kling** â€” nÃ£o Ã© HTTP com chave: Ã© subprocesso autenticado por OAuth. O
catÃ¡logo se gera sozinho a partir de `kling who_am_i`, que publica parÃ¢metros,
defaults e valores aceitos de cada modelo. **Sem retry automÃ¡tico, de propÃ³sito**
â€” a prÃ³pria ferramenta avisa que todo job Ã© cobrado e que nÃ£o se deve
re-submeter. O CLI **trunca a saÃ­da em 65536 bytes** quando o stdout Ã© pipe
(`who_am_i` tem 187 KB), entÃ£o toda captura passa por arquivo temporÃ¡rio.

**ARCKHÉimg** â€” responde em base64, nÃ£o em URL. O adapter grava o PNG e devolve
`local_path`; o espelhamento pula saÃ­das que jÃ¡ sÃ£o locais, senÃ£o o servidor
baixaria de si mesmo. Faz hot-swap de modelo em memÃ³ria (~32 GB de VRAM), entÃ£o
sÃ³ um modelo fica registrado. Seed vazia Ã© derivada do prompt, nÃ£o constante â€”
com seed fixa, o retry devolveria a mesma imagem e seria ilusÃ£o de retry.

**fal** â€” o maior catÃ¡logo e o Ãºnico com preÃ§o ao vivo por modelo, lido dos
schemas OpenAPI pÃºblicos.

### Modelos que existem em duas rotas

Seis famÃ­lias aparecem por mais de um caminho (Veo, Nano Banana, gpt-image,
gemini-image, Kling t2v/i2v). Ã‰ de propÃ³sito: **a mesma famÃ­lia por rotas
diferentes tem contas e cobranÃ§as diferentes** â€” dÃ³lar ao vivo no fal contra
crÃ©dito do plano no Kling. O rÃ³tulo carrega "via Kling" e a API expÃµe `provider`
explicitamente, porque sem isso escolher a rota seria adivinhaÃ§Ã£o.

---

## 4. Custo: trÃªs unidades que nÃ£o se somam

O ledger registra `cost` em dÃ³lar. CrÃ©dito de plano **nÃ£o Ã© convertido** em
dÃ³lar, e nÃ£o hÃ¡ taxa publicada â€” inventar um nÃºmero corromperia o total gasto.

A classe de custo de cada modelo Ã© **derivada do orÃ§amento que o adapter
declara**, nunca de uma lista de nomes na interface:

| Classe | Significado | Medido hoje |
|---|---|---|
| `free` | custo zero agora | 6 (agnes 4, ARCKHÉimg 2) |
| `credits` | consome crÃ©dito de um plano | 26 (kling) |
| `paid` | cobra em dÃ³lar | 24 (fal 21, kie 3) |
| `unknown` | sÃ³ dÃ¡ para saber depois de rodar | 17 (fal 16 por segundo de compute, kie 1) |

"GrÃ¡tis" nÃ£o Ã© propriedade de um provedor â€” Ã© o que a conta cobra **hoje**. A
Agnes pode passar a cobrar; o free tier do Gemini esgotou no meio de uma sessÃ£o
de desenvolvimento. Se a cobranÃ§a mudar, muda no adapter e a tela acompanha.

**Consumo real** Ã© medido, nÃ£o estimado: no kie pelo delta de saldo em
`/chat/credit`, no Kling pelo delta de `kling account`, no fal pelo preÃ§o ao vivo.

---

## 5. Duas camadas no catÃ¡logo: disponibilidade e curadoria

A separaÃ§Ã£o Ã© o ponto. Misturadas, um modelo some sem que ninguÃ©m saiba se foi
falta de chave ou escolha â€” e aÃ­ nÃ£o dÃ¡ para agir.

**Disponibilidade** Ã© fato, calculado, nunca gravado, com cache de 60s. Cada
adapter responde por si: fal/agnes/kie olham a chave, Kling olha a credencial do
CLI, ARCKHÉimg pergunta ao `/health` do servidor local. Modelo indisponÃ­vel
aparece cinza com o motivo e como resolver â€” **nÃ£o some**.

**Curadoria** Ã© preferÃªncia, em `data/catalog-prefs.json`, e guarda **sÃ³ as
exceÃ§Ãµes** (os ids desligados). Assim o padrÃ£o Ã© "tudo que estÃ¡ disponÃ­vel
aparece": quem clona abre um estÃºdio funcionando, e nÃ£o um catÃ¡logo vazio que
parece quebrado. Modelo novo entra sozinho; apagar o arquivo volta ao estado de
fÃ¡brica.

Os dois estados tÃªm tratamento **oposto** na geraÃ§Ã£o:

- **sem chave** â†’ `/api/generate` recusa dizendo o que falta, porque falharia de
  qualquer jeito, sÃ³ que mais tarde e com erro do provedor;
- **desligado** â†’ some das listas mas **ainda gera** se pedido pelo id. Bloquear
  quebraria o Redo de um resultado antigo cujo modelo foi desligado depois.
  Esconder Ã© curadoria, nÃ£o proibiÃ§Ã£o.

A curadoria vale nos trÃªs lugares onde um modelo Ã© escolhido: catÃ¡logo, seletor
do Create e MCP. Duas listas divergentes seriam duas verdades.

---

## 6. Refino de prompt: uma corrente, nÃ£o um elo

`gemini-3-flash-preview` â†’ `openrouter` â†’ `codex local`

O refino traduz a ideia para inglÃªs e a reescreve no estilo que **aquele** modelo
espera. Para a Agnes, ele Ã© o que impede o HTTP 400.

Com um Ãºnico reescritor, a cota dele derruba o estÃºdio inteiro â€” foi o que
aconteceu: o free tier do Gemini bateu o limite diÃ¡rio e todos os modelos
passaram a receber o prompt cru, em portuguÃªs. A resposta diz **quem assumiu**
(`rewriter`) e **de quem caiu** (`fallback_from`), senÃ£o parece que o perfil do
modelo parou de funcionar.

O Codex Ã© o Ãºltimo recurso porque jÃ¡ estÃ¡ instalado e autenticado para os
workspaces de Website/Document: nÃ£o custa chave nova nem dinheiro novo, e roda
sem rede e sem escrita em disco â€” Ã© sÃ³ texto.

**Perfis de refino** (64) ensinam o refinador o que cada famÃ­lia espera. O da
Agnes, por exemplo, carrega regras medidas: saÃ­da sempre em inglÃªs, descritor de
estilo sÃ³ com estÃ©tica (`fur`, `expressive eyes` injetam personagem em cena
vazia), reafirmar o atributo do sujeito depois do estilo (o estilo sequestra:
"futurista" prateou um esquilo ruivo), e contagem **sempre na forma positiva**,
nomeando todas as partes duplicÃ¡veis de uma vez â€” `exactly one head` sozinho
voltou com duas caudas.

---

## 7. Construtor de sites e documentos: agentes contra modelos

O construtor nÃ£o Ã© "uma chamada de LLM": Ã© algo que **produz arquivos**. DaÃ­ duas
famÃ­lias, e a diferenÃ§a importa:

**Agentes** (`codex`, `claude`) escrevem os arquivos eles mesmos, iterando, e se
autocorrigem. O Codex depende do sandbox `bwrap`, bloqueado por AppArmor nesta
mÃ¡quina (ver `apparmor-bwrap.md`); o Claude Code tem permissÃ£o prÃ³pria e nÃ£o
depende dele.

**Modelos** (`ollama` local, `openrouter`) sÃ³ devolvem texto â€” quem grava Ã© o
servidor. Nenhum sandbox entra na jogada, entÃ£o funcionam em qualquer mÃ¡quina.

**Pedir os arquivos em JSON falha.** Medido: o Qwen devolveu 18 mil caracteres e
o parse morreu na posiÃ§Ã£o 5731. NÃ£o Ã© falha do modelo â€” escapar milhares de
caracteres de HTML dentro de string JSON, sem errar uma vez, Ã© frÃ¡gil por
construÃ§Ã£o. O formato Ã© delimitador de linha (`=== FILE: nome ===`), onde nada
precisa ser escapado.

**VerificaÃ§Ã£o de integridade:** depois de gravar, o motor lÃª o HTML e confere se
todo arquivo local referenciado foi criado. Um modelo esqueceu o `app.js` em trÃªs
builds seguidas, sempre referenciando-o â€” a pÃ¡gina abria com tÃ­tulo e conteÃºdo
invisÃ­veis, porque o CSS deixava elementos em `opacity: 0` esperando o JS.
Faltando arquivo, o motor faz **uma** rodada de conserto pedindo sÃ³ o que falta,
com o HTML junto; se ainda faltar, falha dizendo o quÃª.

**ReferÃªncia de acabamento:** um site ou PDF **seu** que o construtor pode
inspecionar para calibrar o nÃ­vel de acabamento. Ele recebe um **resumo de
design** (tokens, fontes, paleta ordenada por frequÃªncia, raios, pesos), nÃ£o o
HTML cru. Medido: injetar 20 mil caracteres de referÃªncia ocupou ~99% do prompt e
a saÃ­da **ignorou a referÃªncia por completo** â€” nÃ£o foi falta de capacidade, foi
diluiÃ§Ã£o.

---

## 8. SeguranÃ§a

### O que protege o quÃª

| Camada | Protege | Como |
|---|---|---|
| Chaves no servidor | suas credenciais | nunca vÃ£o ao navegador; a tela de Config mostra presenÃ§a, origem e 4 Ãºltimos caracteres |
| Trava de loopback | gravaÃ§Ã£o de chave e senha | sÃ³ de quem estÃ¡ na mÃ¡quina, mesmo autenticado |
| Senha (opcional) | API e arquivos gerados | hash scrypt, cookie httpOnly, sessÃ£o de 12h |

### A trava de loopback e o proxy

Esta Ã© a sutileza que quase passou. A trava olha o socket â€” mas o navegador
**nÃ£o fala com a API direto**: fala com o Vite, que repassa. Quem abre o socket Ã©
o proxy, na mesma mÃ¡quina, entÃ£o olhar sÃ³ o socket faz **todo mundo parecer
local**. Medido com o estÃºdio em `--lan`:

```
http://192.168.1.172:5200/api/config â†’ writable = true    â† a porta que se usa
http://192.168.1.172:8787/api/config â†’ writable = false   â† a porta que ninguÃ©m usa
```

A correÃ§Ã£o tem duas metades: o Vite repassa a origem (`xfwd`), e a API sÃ³ aceita
`X-Forwarded-For` **quando o socket jÃ¡ Ã© loopback**. Essa condiÃ§Ã£o Ã© o que torna
o cabeÃ§alho confiÃ¡vel â€” quem vem de fora nÃ£o consegue abrir socket loopback, logo
nÃ£o consegue forjar a origem. Aceitar o cabeÃ§alho sem essa guarda seria pior do
que nÃ£o ter trava nenhuma.

### A senha

`BENCH_PASSWORD` vazia = sem senha, e Ã© assim que o estÃºdio vem. Falar com a
prÃ³pria mÃ¡quina nÃ£o deveria pedir senha.

Definida, ela protege a API e os estÃ¡ticos. Detalhes com o porquÃª:

- **Hash scrypt com sal.** Quem tem o `.env` pode *apagar* a senha (e o estÃºdio
  abre), mas nÃ£o descobre qual era â€” o que importa se ela foi reusada em outro
  lugar.
- **ComparaÃ§Ã£o em tempo constante.** `===` vaza, pelo tempo de resposta, quantos
  bytes iniciais bateram.
- **Cookie `httpOnly` + `SameSite=Lax`.** Um XSS nÃ£o lÃª o cookie; outro site nÃ£o
  usa a sua sessÃ£o por tabela. **Sem `Secure`**, de propÃ³sito: o estÃºdio roda em
  http na rede local, e um cookie `Secure` simplesmente nÃ£o seria enviado.
- **Atraso progressivo, sem bloqueio permanente.** Travar a conta deixaria o dono
  do lado de fora da prÃ³pria mÃ¡quina.
- **Trocar a senha vale na hora e derruba as sessÃµes abertas.** Esperar restart
  deixaria aberta justamente a janela em que o estÃºdio estÃ¡ exposto; manter
  sessÃµes antigas faria "trocar a senha" nÃ£o proteger de nada.

**O limite honesto:** a senha protege a API. A casca da interface continua sendo
servida a quem alcanÃ§a a porta â€” sem sessÃ£o ela nÃ£o mostra nada, mas a pessoa
descobre que existe um Bench Studio ali. Esconder tambÃ©m a casca Ã© trabalho de
proxy reverso (Caddy, nginx), nÃ£o deste processo.

**RecuperaÃ§Ã£o:** apagar `BENCH_PASSWORD` do `.env` e reiniciar. NÃ£o hÃ¡
recuperaÃ§Ã£o por e-mail, e isso Ã© uma propriedade: quem tem o arquivo jÃ¡ tem as
chaves que estÃ£o nele, entÃ£o um mecanismo mais elaborado nÃ£o protegeria de nada.

### ConfiguraÃ§Ã£o: precedÃªncia

```
variÃ¡vel exportada no shell  >  .env do projeto  >  ~/.env
```

A tela de Config diz de onde cada valor veio, e avisa quando uma gravaÃ§Ã£o seria
**sombreada** por um export do shell â€” sem esse aviso, a tela diria "salvo" e o
servidor continuaria usando o valor antigo.

---

## 9. PersistÃªncia e arquivos

SQLite (`node:sqlite`, sem dependÃªncia externa) em `data/bench.db`. Guarda
geraÃ§Ãµes, ativos, gasto e projetos.

**Toda mÃ­dia Ã© espelhada localmente, de propÃ³sito** â€” as URLs dos provedores
expiram (24h no Kling, temporÃ¡rias na Agnes). Isso Ã© o que dimensiona o disco:
~1,3 MB por imagem, 0,7â€“5 MB por vÃ­deo.

`data/` tambÃ©m guarda `catalog-prefs.json` (curadoria), `modes.json` (seus modos),
`settings.json` (referÃªncias e frequÃªncia de sync), `outputs/`, `previews/`,
`inputs/` e `projects/`.

Um recibo **nunca** carrega os bytes de um anexo: registra que houve anexo e
qual. Antes de tratar isso, uma referÃªncia em data URI colocava 2 MB de base64 no
banco e o `/api/ledger` trafegava 8 MB a cada abertura da tela. Medido depois da
correÃ§Ã£o: 8210 kB â†’ 98 kB.

---

## 10. Uso de recursos

Medido com os 73 modelos carregados:

| Recurso | Uso |
|---|---|
| RAM | 274 MB (101 servidor + 173 Vite) |
| Disco app + node_modules | 482 MB |
| Disco de dados | 60 MB e crescendo |
| CPU | ocioso quase sempre â€” quem gera sÃ£o as APIs remotas |

**O que dimensiona Ã© disco, nÃ£o CPU.**

---

## 11. Testes

```
npm run test:contracts   # 30 testes: banco, API, contratos, config, auth
npm run test:mcp         # o servidor MCP responde e expÃµe as ferramentas
npm run test:e2e         # navegador de verdade (Playwright)
```

O e2e exige `npx playwright install chromium` uma vez. Um teste depende de um
modelo especÃ­fico estar ligado no catÃ¡logo, entÃ£o pode falhar conforme a sua
curadoria â€” nÃ£o Ã© regressÃ£o.

---

## 12. Onde mexer

| Queroâ€¦ | Arquivo |
|---|---|
| adicionar um provedor | `server/providers/` + registrar em `PROVIDERS` (server.mjs) |
| mudar o refino de uma famÃ­lia | `server/profiles/` |
| mudar o que a tela de Config conhece | `server/config_store.mjs` (`FIELDS`) |
| mexer na senha | `server/auth.mjs` |
| adicionar um motor de site/documento | `server/project_engines.mjs` (`ENGINES`) |
| mudar o catÃ¡logo do fal | `server/catalog_sync.mjs`, `server/build_registry.mjs` |
| mudar o catÃ¡logo do Kling | `node server/providers/kling_sync.mjs` |

# Bench Studio ê¢â¬â como funciona por dentro

Documento de referêÂªncia. O `README.md` êÂ© para instalar e usar; este êÂ© para
entender por que o sistema êÂ© assim, e onde mexer quando precisar mudêÂ¡-lo.

VersêÂ£o descrita: **1.3.2**. MediêÂ§êÂµes feitas em 2026-08-17.

---

## 1. O que o sistema êÂ©

Um agregador local. Ele guarda as suas chaves, conhece o formato que cada modelo
espera, reescreve o seu pedido no estilo daquele modelo, envia, acompanha, baixa
o arquivo e anota o custo.

Nada disso êÂ© difêÂ­cil ê¢â¬â e esse êÂ© justamente o ponto. êâ° a camada pela qual os
serviêÂ§os de wrapper cobram assinatura.

**NêÂ£o hêÂ¡ nenhum LLM gerenciando o sistema.** Roteamento, catêÂ¡logo, preêÂ§o,
disponibilidade, curadoria, retry e polling sêÂ£o cêÂ³digo determinêÂ­stico. O modelo
êÂ© ferramenta contratada por tarefa, nunca gerente. êâ° por isso que o custo êÂ©
previsêÂ­vel.

---

## 2. Anatomia: dois processos

| Processo | O quêÂª | Porta | Entrega |
|---|---|---|---|
| **Vite** | servidor da interface | 5200 | HTML, CSS, JS ê¢â¬â o molde vazio da tela |
| **Express** | a API | 8787 | modelos, resultados, mêÂ­dia, ledger, configuraêÂ§êÂ£o |

O navegador carrega a casca do Vite; a casca pergunta os dados êÂ  API. O Vite
repassa `/api`, `/media`, `/previews`, `/inputs` e `/projects` para a API, entêÂ£o
do ponto de vista do navegador tudo vem da 5200.

Essa separaêÂ§êÂ£o tem consequêÂªncia de seguranêÂ§a ê¢â¬â veja êÂ§8.

---

## 3. A camada PROVIDERS

O nêÂºcleo nêÂ£o sabe o que êÂ© fal, Agnes ou Kling. Ele conhece **um contrato**, e
cada provedor o implementa:

```
submit(modelId, params)  ê¢â â job
poll(job)                ê¢â â { status, outputs }
quote(modelId, params)   ê¢â â { value, unit }   // orêÂ§amento antes de rodar
actual(job)              ê¢â â custo real medido
availability()           ê¢â â { available, reason, hint }
accepts                  ê¢â â que formato de referêÂªncia o provedor aceita
```

O modelo declara o backend pelo campo `provider` no registry. Ausente = `fal`,
entêÂ£o as 37 rotas originais continuaram funcionando sem alteraêÂ§êÂ£o no dia em que
a camada nasceu.

**Os cinco provedores (73 modelos):**

| Provedor | Modelos | CobranêÂ§a | AutenticaêÂ§êÂ£o |
|---|---|---|---|
| fal.ai | 37 | dêÂ³lar, preêÂ§o ao vivo | `FAL_KEY` |
| Kling | 26 | crêÂ©ditos do plano | CLI oficial com OAuth |
| Agnes AI | 4 | zero | `AGNES_API_KEY` |
| kie.ai | 4 | crêÂ©ditos | `KIE_API_KEY` |
| ARCKHêimg | 2 | zero (local, sua GPU) | nenhuma |

### Armadilhas medidas, por provedor

**Agnes** ê¢â¬â nêÂ£o êÂ© local: êÂ© gateway em `apihub.agnes-ai.com`. Recusa portuguêÂªs
com HTTP 400 no filtro de conteêÂºdo, entêÂ£o o refino êÂ© obrigatêÂ³rio, nêÂ£o enfeite.
503 pede backoff; 429 pede recuo de 70s; o polling êÂ© espaêÂ§ado em 15s porque a
prêÂ³pria consulta de status tem limite de taxa. 400/404 na consulta significa job
morto, nêÂ£o "esperando". Teto de 2 referêÂªncias.

**kie.ai** ê¢â¬â `createTask` + polling em `recordInfo` (o `getTask` de projetos
antigos estêÂ¡ aposentado e devolve 404). CêÂ³digo 422 `recordInfo is null` nos
primeiros segundos êÂ© espera, nêÂ£o falha. **HTTP 200 com cêÂ³digo interno diferente
de 200 êÂ© recusa** ê¢â¬â tratar sêÂ³ o status HTTP deixaria a falha passar por sucesso.
ReferêÂªncia exige URL pêÂºblica; data URI nêÂ£o serve.

**Kling** ê¢â¬â nêÂ£o êÂ© HTTP com chave: êÂ© subprocesso autenticado por OAuth. O
catêÂ¡logo se gera sozinho a partir de `kling who_am_i`, que publica parêÂ¢metros,
defaults e valores aceitos de cada modelo. **Sem retry automêÂ¡tico, de propêÂ³sito**
ê¢â¬â a prêÂ³pria ferramenta avisa que todo job êÂ© cobrado e que nêÂ£o se deve
re-submeter. O CLI **trunca a saêÂ­da em 65536 bytes** quando o stdout êÂ© pipe
(`who_am_i` tem 187 KB), entêÂ£o toda captura passa por arquivo temporêÂ¡rio.

**ARCKHêimg** ê¢â¬â responde em base64, nêÂ£o em URL. O adapter grava o PNG e devolve
`local_path`; o espelhamento pula saêÂ­das que jêÂ¡ sêÂ£o locais, senêÂ£o o servidor
baixaria de si mesmo. Faz hot-swap de modelo em memêÂ³ria (~32 GB de VRAM), entêÂ£o
sêÂ³ um modelo fica registrado. Seed vazia êÂ© derivada do prompt, nêÂ£o constante ê¢â¬â
com seed fixa, o retry devolveria a mesma imagem e seria ilusêÂ£o de retry.

**fal** ê¢â¬â o maior catêÂ¡logo e o êÂºnico com preêÂ§o ao vivo por modelo, lido dos
schemas OpenAPI pêÂºblicos.

### Modelos que existem em duas rotas

Seis famêÂ­lias aparecem por mais de um caminho (Veo, Nano Banana, gpt-image,
gemini-image, Kling t2v/i2v). êâ° de propêÂ³sito: **a mesma famêÂ­lia por rotas
diferentes tem contas e cobranêÂ§as diferentes** ê¢â¬â dêÂ³lar ao vivo no fal contra
crêÂ©dito do plano no Kling. O rêÂ³tulo carrega "via Kling" e a API expêÂµe `provider`
explicitamente, porque sem isso escolher a rota seria adivinhaêÂ§êÂ£o.

---

## 4. Custo: trêÂªs unidades que nêÂ£o se somam

O ledger registra `cost` em dêÂ³lar. CrêÂ©dito de plano **nêÂ£o êÂ© convertido** em
dêÂ³lar, e nêÂ£o hêÂ¡ taxa publicada ê¢â¬â inventar um nêÂºmero corromperia o total gasto.

A classe de custo de cada modelo êÂ© **derivada do orêÂ§amento que o adapter
declara**, nunca de uma lista de nomes na interface:

| Classe | Significado | Medido hoje |
|---|---|---|
| `free` | custo zero agora | 6 (agnes 4, ARCKHêimg 2) |
| `credits` | consome crêÂ©dito de um plano | 26 (kling) |
| `paid` | cobra em dêÂ³lar | 24 (fal 21, kie 3) |
| `unknown` | sêÂ³ dêÂ¡ para saber depois de rodar | 17 (fal 16 por segundo de compute, kie 1) |

"GrêÂ¡tis" nêÂ£o êÂ© propriedade de um provedor ê¢â¬â êÂ© o que a conta cobra **hoje**. A
Agnes pode passar a cobrar; o free tier do Gemini esgotou no meio de uma sessêÂ£o
de desenvolvimento. Se a cobranêÂ§a mudar, muda no adapter e a tela acompanha.

**Consumo real** êÂ© medido, nêÂ£o estimado: no kie pelo delta de saldo em
`/chat/credit`, no Kling pelo delta de `kling account`, no fal pelo preêÂ§o ao vivo.

---

## 5. Duas camadas no catêÂ¡logo: disponibilidade e curadoria

A separaêÂ§êÂ£o êÂ© o ponto. Misturadas, um modelo some sem que ninguêÂ©m saiba se foi
falta de chave ou escolha ê¢â¬â e aêÂ­ nêÂ£o dêÂ¡ para agir.

**Disponibilidade** êÂ© fato, calculado, nunca gravado, com cache de 60s. Cada
adapter responde por si: fal/agnes/kie olham a chave, Kling olha a credencial do
CLI, ARCKHêimg pergunta ao `/health` do servidor local. Modelo indisponêÂ­vel
aparece cinza com o motivo e como resolver ê¢â¬â **nêÂ£o some**.

**Curadoria** êÂ© preferêÂªncia, em `data/catalog-prefs.json`, e guarda **sêÂ³ as
exceêÂ§êÂµes** (os ids desligados). Assim o padrêÂ£o êÂ© "tudo que estêÂ¡ disponêÂ­vel
aparece": quem clona abre um estêÂºdio funcionando, e nêÂ£o um catêÂ¡logo vazio que
parece quebrado. Modelo novo entra sozinho; apagar o arquivo volta ao estado de
fêÂ¡brica.

Os dois estados têÂªm tratamento **oposto** na geraêÂ§êÂ£o:

- **sem chave** ê¢â â `/api/generate` recusa dizendo o que falta, porque falharia de
  qualquer jeito, sêÂ³ que mais tarde e com erro do provedor;
- **desligado** ê¢â â some das listas mas **ainda gera** se pedido pelo id. Bloquear
  quebraria o Redo de um resultado antigo cujo modelo foi desligado depois.
  Esconder êÂ© curadoria, nêÂ£o proibiêÂ§êÂ£o.

A curadoria vale nos trêÂªs lugares onde um modelo êÂ© escolhido: catêÂ¡logo, seletor
do Create e MCP. Duas listas divergentes seriam duas verdades.

---

## 6. Refino de prompt: uma corrente, nêÂ£o um elo

`gemini-3-flash-preview` ê¢â â `openrouter` ê¢â â `codex local`

O refino traduz a ideia para inglêÂªs e a reescreve no estilo que **aquele** modelo
espera. Para a Agnes, ele êÂ© o que impede o HTTP 400.

Com um êÂºnico reescritor, a cota dele derruba o estêÂºdio inteiro ê¢â¬â foi o que
aconteceu: o free tier do Gemini bateu o limite diêÂ¡rio e todos os modelos
passaram a receber o prompt cru, em portuguêÂªs. A resposta diz **quem assumiu**
(`rewriter`) e **de quem caiu** (`fallback_from`), senêÂ£o parece que o perfil do
modelo parou de funcionar.

O Codex êÂ© o êÂºltimo recurso porque jêÂ¡ estêÂ¡ instalado e autenticado para os
workspaces de Website/Document: nêÂ£o custa chave nova nem dinheiro novo, e roda
sem rede e sem escrita em disco ê¢â¬â êÂ© sêÂ³ texto.

**Perfis de refino** (64) ensinam o refinador o que cada famêÂ­lia espera. O da
Agnes, por exemplo, carrega regras medidas: saêÂ­da sempre em inglêÂªs, descritor de
estilo sêÂ³ com estêÂ©tica (`fur`, `expressive eyes` injetam personagem em cena
vazia), reafirmar o atributo do sujeito depois do estilo (o estilo sequestra:
"futurista" prateou um esquilo ruivo), e contagem **sempre na forma positiva**,
nomeando todas as partes duplicêÂ¡veis de uma vez ê¢â¬â `exactly one head` sozinho
voltou com duas caudas.

---

## 7. Construtor de sites e documentos: agentes contra modelos

O construtor nêÂ£o êÂ© "uma chamada de LLM": êÂ© algo que **produz arquivos**. DaêÂ­ duas
famêÂ­lias, e a diferenêÂ§a importa:

**Agentes** (`codex`, `claude`) escrevem os arquivos eles mesmos, iterando, e se
autocorrigem. O Codex depende do sandbox `bwrap`, bloqueado por AppArmor nesta
mêÂ¡quina (ver `apparmor-bwrap.md`); o Claude Code tem permissêÂ£o prêÂ³pria e nêÂ£o
depende dele.

**Modelos** (`ollama` local, `openrouter`) sêÂ³ devolvem texto ê¢â¬â quem grava êÂ© o
servidor. Nenhum sandbox entra na jogada, entêÂ£o funcionam em qualquer mêÂ¡quina.

**Pedir os arquivos em JSON falha.** Medido: o Qwen devolveu 18 mil caracteres e
o parse morreu na posiêÂ§êÂ£o 5731. NêÂ£o êÂ© falha do modelo ê¢â¬â escapar milhares de
caracteres de HTML dentro de string JSON, sem errar uma vez, êÂ© frêÂ¡gil por
construêÂ§êÂ£o. O formato êÂ© delimitador de linha (`=== FILE: nome ===`), onde nada
precisa ser escapado.

**VerificaêÂ§êÂ£o de integridade:** depois de gravar, o motor lêÂª o HTML e confere se
todo arquivo local referenciado foi criado. Um modelo esqueceu o `app.js` em trêÂªs
builds seguidas, sempre referenciando-o ê¢â¬â a pêÂ¡gina abria com têÂ­tulo e conteêÂºdo
invisêÂ­veis, porque o CSS deixava elementos em `opacity: 0` esperando o JS.
Faltando arquivo, o motor faz **uma** rodada de conserto pedindo sêÂ³ o que falta,
com o HTML junto; se ainda faltar, falha dizendo o quêÂª.

**ReferêÂªncia de acabamento:** um site ou PDF **seu** que o construtor pode
inspecionar para calibrar o nêÂ­vel de acabamento. Ele recebe um **resumo de
design** (tokens, fontes, paleta ordenada por frequêÂªncia, raios, pesos), nêÂ£o o
HTML cru. Medido: injetar 20 mil caracteres de referêÂªncia ocupou ~99% do prompt e
a saêÂ­da **ignorou a referêÂªncia por completo** ê¢â¬â nêÂ£o foi falta de capacidade, foi
diluiêÂ§êÂ£o.

---

## 8. SeguranêÂ§a

### O que protege o quêÂª

| Camada | Protege | Como |
|---|---|---|
| Chaves no servidor | suas credenciais | nunca vêÂ£o ao navegador; a tela de Config mostra presenêÂ§a, origem e 4 êÂºltimos caracteres |
| Trava de loopback | gravaêÂ§êÂ£o de chave e senha | sêÂ³ de quem estêÂ¡ na mêÂ¡quina, mesmo autenticado |
| Senha (opcional) | API e arquivos gerados | hash scrypt, cookie httpOnly, sessêÂ£o de 12h |

### A trava de loopback e o proxy

Esta êÂ© a sutileza que quase passou. A trava olha o socket ê¢â¬â mas o navegador
**nêÂ£o fala com a API direto**: fala com o Vite, que repassa. Quem abre o socket êÂ©
o proxy, na mesma mêÂ¡quina, entêÂ£o olhar sêÂ³ o socket faz **todo mundo parecer
local**. Medido com o estêÂºdio em `--lan`:

```
http://192.168.1.172:5200/api/config ê¢â â writable = true    ê¢â Â a porta que se usa
http://192.168.1.172:8787/api/config ê¢â â writable = false   ê¢â Â a porta que ninguêÂ©m usa
```

A correêÂ§êÂ£o tem duas metades: o Vite repassa a origem (`xfwd`), e a API sêÂ³ aceita
`X-Forwarded-For` **quando o socket jêÂ¡ êÂ© loopback**. Essa condiêÂ§êÂ£o êÂ© o que torna
o cabeêÂ§alho confiêÂ¡vel ê¢â¬â quem vem de fora nêÂ£o consegue abrir socket loopback, logo
nêÂ£o consegue forjar a origem. Aceitar o cabeêÂ§alho sem essa guarda seria pior do
que nêÂ£o ter trava nenhuma.

### A senha

`BENCH_PASSWORD` vazia = sem senha, e êÂ© assim que o estêÂºdio vem. Falar com a
prêÂ³pria mêÂ¡quina nêÂ£o deveria pedir senha.

Definida, ela protege a API e os estêÂ¡ticos. Detalhes com o porquêÂª:

- **Hash scrypt com sal.** Quem tem o `.env` pode *apagar* a senha (e o estêÂºdio
  abre), mas nêÂ£o descobre qual era ê¢â¬â o que importa se ela foi reusada em outro
  lugar.
- **ComparaêÂ§êÂ£o em tempo constante.** `===` vaza, pelo tempo de resposta, quantos
  bytes iniciais bateram.
- **Cookie `httpOnly` + `SameSite=Lax`.** Um XSS nêÂ£o lêÂª o cookie; outro site nêÂ£o
  usa a sua sessêÂ£o por tabela. **Sem `Secure`**, de propêÂ³sito: o estêÂºdio roda em
  http na rede local, e um cookie `Secure` simplesmente nêÂ£o seria enviado.
- **Atraso progressivo, sem bloqueio permanente.** Travar a conta deixaria o dono
  do lado de fora da prêÂ³pria mêÂ¡quina.
- **Trocar a senha vale na hora e derruba as sessêÂµes abertas.** Esperar restart
  deixaria aberta justamente a janela em que o estêÂºdio estêÂ¡ exposto; manter
  sessêÂµes antigas faria "trocar a senha" nêÂ£o proteger de nada.

**O limite honesto:** a senha protege a API. A casca da interface continua sendo
servida a quem alcanêÂ§a a porta ê¢â¬â sem sessêÂ£o ela nêÂ£o mostra nada, mas a pessoa
descobre que existe um Bench Studio ali. Esconder tambêÂ©m a casca êÂ© trabalho de
proxy reverso (Caddy, nginx), nêÂ£o deste processo.

**RecuperaêÂ§êÂ£o:** apagar `BENCH_PASSWORD` do `.env` e reiniciar. NêÂ£o hêÂ¡
recuperaêÂ§êÂ£o por e-mail, e isso êÂ© uma propriedade: quem tem o arquivo jêÂ¡ tem as
chaves que estêÂ£o nele, entêÂ£o um mecanismo mais elaborado nêÂ£o protegeria de nada.

### ConfiguraêÂ§êÂ£o: precedêÂªncia

```
variêÂ¡vel exportada no shell  >  .env do projeto  >  ~/.env
```

A tela de Config diz de onde cada valor veio, e avisa quando uma gravaêÂ§êÂ£o seria
**sombreada** por um export do shell ê¢â¬â sem esse aviso, a tela diria "salvo" e o
servidor continuaria usando o valor antigo.

---

## 9. PersistêÂªncia e arquivos

SQLite (`node:sqlite`, sem dependêÂªncia externa) em `data/bench.db`. Guarda
geraêÂ§êÂµes, ativos, gasto e projetos.

**Toda mêÂ­dia êÂ© espelhada localmente, de propêÂ³sito** ê¢â¬â as URLs dos provedores
expiram (24h no Kling, temporêÂ¡rias na Agnes). Isso êÂ© o que dimensiona o disco:
~1,3 MB por imagem, 0,7ê¢â¬â5 MB por vêÂ­deo.

`data/` tambêÂ©m guarda `catalog-prefs.json` (curadoria), `modes.json` (seus modos),
`settings.json` (referêÂªncias e frequêÂªncia de sync), `outputs/`, `previews/`,
`inputs/` e `projects/`.

Um recibo **nunca** carrega os bytes de um anexo: registra que houve anexo e
qual. Antes de tratar isso, uma referêÂªncia em data URI colocava 2 MB de base64 no
banco e o `/api/ledger` trafegava 8 MB a cada abertura da tela. Medido depois da
correêÂ§êÂ£o: 8210 kB ê¢â â 98 kB.

---

## 10. Uso de recursos

Medido com os 73 modelos carregados:

| Recurso | Uso |
|---|---|
| RAM | 274 MB (101 servidor + 173 Vite) |
| Disco app + node_modules | 482 MB |
| Disco de dados | 60 MB e crescendo |
| CPU | ocioso quase sempre ê¢â¬â quem gera sêÂ£o as APIs remotas |

**O que dimensiona êÂ© disco, nêÂ£o CPU.**

---

## 11. Testes

```
npm run test:contracts   # 30 testes: banco, API, contratos, config, auth
npm run test:mcp         # o servidor MCP responde e expêÂµe as ferramentas
npm run test:e2e         # navegador de verdade (Playwright)
```

O e2e exige `npx playwright install chromium` uma vez. Um teste depende de um
modelo especêÂ­fico estar ligado no catêÂ¡logo, entêÂ£o pode falhar conforme a sua
curadoria ê¢â¬â nêÂ£o êÂ© regressêÂ£o.

---

## 12. Onde mexer

| Queroê¢â¬Â¦ | Arquivo |
|---|---|
| adicionar um provedor | `server/providers/` + registrar em `PROVIDERS` (server.mjs) |
| mudar o refino de uma famêÂ­lia | `server/profiles/` |
| mudar o que a tela de Config conhece | `server/config_store.mjs` (`FIELDS`) |
| mexer na senha | `server/auth.mjs` |
| adicionar um motor de site/documento | `server/project_engines.mjs` (`ENGINES`) |
| mudar o catêÂ¡logo do fal | `server/catalog_sync.mjs`, `server/build_registry.mjs` |
| mudar o catêÂ¡logo do Kling | `node server/providers/kling_sync.mjs` |

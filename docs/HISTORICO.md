# HistêÂ³rico: do kit original ao 1.3.2

O que foi construêÂ­do em cima do Bench Studio original, e todos os defeitos
encontrados no caminho ê¢â¬â **separando os que jêÂ¡ existiam dos que eu introduzi**.

Base: 43 commits, de 2026-08-13 a 2026-08-17.

> **Sobre os hashes:** este repositêÂ³rio comeêÂ§a com um commit êÂºnico, entêÂ£o os
> hashes citados abaixo sêÂ£o do repositêÂ³rio de desenvolvimento e nêÂ£o resolvem
> aqui. Eles ficam porque identificam cada mudanêÂ§a de forma êÂºnica no relato ê¢â¬â o
> valor do documento estêÂ¡ no que aconteceu e por quêÂª, nêÂ£o em clicar no link.

---

## Parte 1 ê¢â¬â O ponto de partida

O kit original (`62ae1d5`, `574aa0e`) entregava:

- 37 rotas de imagem e vêÂ­deo, **todas no fal.ai**
- refino de prompt por perfil de modelo
- ledger de custo em dêÂ³lar
- espelhamento local dos arquivos
- servidor MCP para conectar Claude, Codex e Cursor
- construtor de sites e documentos via Codex

Era um sistema de **um provedor**. NêÂ£o existia o conceito de "provider": o
cêÂ³digo falava fal diretamente, em todos os pontos.

---

## Parte 2 ê¢â¬â O que foi implementado

### Multi-provider: de 37 para 73 modelos

| Commit | O quêÂª |
|---|---|
| `8f95c30` | **Camada PROVIDERS** ê¢â¬â um contrato (submit/poll/quote/actual), N backends. Modelo sem `provider` = fal, entêÂ£o as 37 rotas nêÂ£o mudaram no dia zero. |
| `9177c2d` | **Agnes** (4 modelos, custo zero) ê¢â¬â primeiro provedor nêÂ£o-fal |
| `43c31af` | **ARCKHêimg** (2 modelos, local na GPU) |
| `85aeb23` | **kie.ai** (4 modelos, crêÂ©ditos) |
| `1120d1a`, `7ac3f10` | **Kling** (26 modelos) via CLI oficial com OAuth; catêÂ¡logo gerado sozinho do `who_am_i` |

### CatêÂ¡logo e curadoria

| Commit | O quêÂª |
|---|---|
| `91240ab` | Disponibilidade real por provedor (fato) separada de curadoria (preferêÂªncia) |
| `2cf724c` | Filtros, aêÂ§êÂ£o em lote sobre o recorte, atualizaêÂ§êÂ£o sob demanda com frequêÂªncia ajustêÂ¡vel |
| `5c479fb` | Free e Local viraram interruptores de verdade; entra "Clear all" |
| `6df3037` | Provedor virou chip com filtro e interruptor prêÂ³prio; rota visêÂ­vel no Create |
| `cabe485` | Classe de custo derivada do adapter (free/credits/paid/unknown) |
| `d046777` | Curadoria passa a valer tambêÂ©m no seletor do Create e no MCP |

### Resultados e fluxo de trabalho

| Commit | O quêÂª |
|---|---|
| `87e6747` | **Redo** ê¢â¬â refazer um resultado com a configuraêÂ§êÂ£o exata |
| `f30185e` | Filtros de resultados por tipo, provedor e modelo |
| `d4209b2` | **Aba Modes** ê¢â¬â criar modos e submodos sem tocar em cêÂ³digo |

### Construtor de sites e documentos

| Commit | O quêÂª |
|---|---|
| `09ae4fe` | Motor escolhêÂ­vel: codex, claude code, qwen local, openrouter |
| `d7ebd9a` | Editar e apagar arquivos da build; detectar arquivo referenciado e ausente |
| `8f6cfc9` | Build falhada mostra o motivo real e os arquivos que sobraram |
| `c0378f4` | Rodada de conserto quando o modelo esquece um arquivo |
| `7b66049` | ReferêÂªncia de acabamento configurêÂ¡vel pela tela + resumo de design |

### ConfiguraêÂ§êÂ£o e seguranêÂ§a (esta sessêÂ£o)

| Commit | O quêÂª |
|---|---|
| `1b444d6` | `.env.example` com as 16 variêÂ¡veis reais (documentava 5) |
| `8814c7d` | **Tela de Config** + trava de loopback + error boundary por workspace |
| `0738f85` | **Senha opcional** (scrypt, cookie httpOnly) + correêÂ§êÂ£o da trava |

### Infraestrutura

| Commit | O quêÂª |
|---|---|
| `459df15` | `BENCH_WEB_HOST` ê¢â¬â publicar a interface na rede local |
| `b263aa5` | VersêÂ£o no topo, lida do `package.json`; interface toda em inglêÂªs |
| `e61b7c4` | Cadeia de refino com trêÂªs elos |

---

## Parte 3 ê¢â¬â Bugs DO SISTEMA ORIGINAL

Defeitos que jêÂ¡ estavam no cêÂ³digo do kit, ou em premissas que ele assumia.
Nenhum destes foi introduzido por mim.

### 3.1 ê¢â¬â Chrome do macOS fixo no cêÂ³digo

`09ae4fe` êÂ· **Gerar PDF nunca funcionaria em Linux.** O caminho do Chrome estava
escrito fixo, no formato do macOS. Corrigido: procura os nomes usuais e aceita
`BENCH_CHROME`.

### 3.2 ê¢â¬â `stderrReason` pegava a linha errada do stack trace

`09ae4fe` êÂ· A mensagem de um stack trace estêÂ¡ na **primeira** linha; o cêÂ³digo
pegava a êÂºltima, entregando `at async file:///...project_runner.mjs:87:1` como
"motivo do erro".

Complemento em `8f6cfc9`: numa falha real do usuêÂ¡rio, a tela mostrou
`Node.js v24.13.0` ê¢â¬â o rodapêÂ© do stack. O motivo passou a sair do
`codex-events.jsonl`, onde a êÂºltima fala do agente explica a causa muito melhor.
A falha real passou a dizer: *"o sandbox do workspace falhou ao iniciar (bwrap:
Failed RTM_NEWADDR: Operation not permitted)"*.

### 3.3 ê¢â¬â O padrêÂ£o de erro nêÂ£o casava com `Error:` puro

`7b66049` êÂ· O padrêÂ£o exigia prefixo antes de `Error`, casando com `TypeError` e
falhando justamente no `Error:` puro ê¢â¬â que êÂ© o que `throw new Error` produz. A
tela mostrava um quadro do stack no lugar do motivo escrito êÂ  mêÂ£o.

### 3.4 ê¢â¬â `publicProviderError` escondia os bugs

`85aeb23` êÂ· Trocava **toda** mensagem de erro por "tente de novo". Isso nêÂ£o
protegia ninguêÂ©m: escondia defeitos reais (os do item 3.5) de quem podia
consertêÂ¡-los. Agora repassa a mensagem do adapter, redigindo a chave.

### 3.5 ê¢â¬â Data URI de referêÂªncia inchava o recibo e vazava como texto na tela

`39380ec` êÂ· Uma referêÂªncia enviada como data URI chega com o arquivo **inteiro**
em base64 ê¢â¬â 2 MB para uma imagem comum. Dois estragos:

1. **Na tela:** o painel listava os params como texto, entêÂ£o 2 MB de base64 eram
   despejados na tela.
2. **No peso:** os bytes iam para o banco, e o `/api/ledger` passou a trafegar
   8 MB a cada abertura ê¢â¬â por causa de **duas linhas**.

Medido depois da correêÂ§êÂ£o: 8210 kB ê¢â â 98 kB; maior linha 2 MB ê¢â â 3 kB.

### 3.6 ê¢â¬â `.env.example` documentava 5 variêÂ¡veis; o cêÂ³digo lia 16

`1b444d6` êÂ· Quem clonasse descobria o resto no erro.

### 3.7 ê¢â¬â O `.env` do projeto nunca era lido

`8814c7d` êÂ· O servidor sêÂ³ carregava `~/.env`, embora o `.env.example` sempre
tenha documentado a precedêÂªncia com o arquivo do projeto no meio. **Copiar o
exemplo para `.env` nêÂ£o fazia efeito nenhum.**

### 3.8 ê¢â¬â `BENCH_DATA_DIR` vindo de arquivo era ignorado em silêÂªncio

`8814c7d` êÂ· O carregamento do ambiente rodava **depois** de `DATA` jêÂ¡ ter sido
resolvido. A variêÂ¡vel era lida quando jêÂ¡ nêÂ£o servia para nada.

### 3.9 ê¢â¬â Sem `FAL_KEY`, o estêÂºdio nêÂ£o subia

`8814c7d` êÂ· Morria no boot com `exit(1)`, contradizendo a regra de todos os
outros provedores ê¢â¬â cada um aparece indisponêÂ­vel com o motivo. Quem usasse sêÂ³
Agnes ou modelos locais nêÂ£o conseguia nem abrir a interface para descobrir o que
faltava. Isso tambêÂ©m inviabilizava VPS e distribuiêÂ§êÂ£o.

### 3.10 ê¢â¬â Grid do catêÂ¡logo esticava os cards ao filtrar

`b263aa5` êÂ· `repeat(auto-fit, ...)` colapsa as trilhas vazias e estica os cards
restantes pela largura toda: com 4 modelos filtrados, cada card virava uma faixa.
`auto-fill` mantêÂ©m as trilhas.

### 3.11 ê¢â¬â A lista do seletor era invisêÂ­vel

`b263aa5` êÂ· O `select` tinha fundo `rgba(255,255,255,.03)`, e a lista suspensa
**nativa** herda essa cor ê¢â¬â texto claro sobre fundo claro. A lista existia e nêÂ£o
dava para ler.

### 3.12 ê¢â¬â Contraste reprovado no WCAG AA

`8814c7d` êÂ· Interruptores ligados eram branco sobre o roxo do accent: 3,05:1,
contra os 4,5:1 exigidos. Sempre foram ê¢â¬â sêÂ³ nêÂ£o apareciam porque a aba Models
estava quebrada (ver 4.1).

### 3.13 ê¢â¬â Nenhum error boundary na êÂ¡rvore

`8814c7d` êÂ· Qualquer exceêÂ§êÂ£o em qualquer aba desmontava o app inteiro. NêÂ£o era um
bug ativo, era a **ausêÂªncia de contenêÂ§êÂ£o** que transformou o bug 4.1 numa tela
preta total em vez de um cartêÂ£o de erro.

### 3.14 ê¢â¬â A suêÂ­te e2e nunca tinha rodado nesta mêÂ¡quina

`1bd64c6` êÂ· O Chromium do Playwright nêÂ£o estava instalado. Havia um teste
chamado *"primary navigation exposes every workspace without console errors"* que
cobria exatamente o bug 4.1 ê¢â¬â e nunca teve como executar.

### 3.15 ê¢â¬â Curadoria nêÂ£o valia onde o modelo êÂ© escolhido

`d046777` êÂ· Buraco encontrado pelo usuêÂ¡rio: desligar modelos mudava sêÂ³ a
aparêÂªncia do catêÂ¡logo. O seletor do Create e o `list_models` do MCP seguiam
oferecendo os 73. "Desliguei 60 modelos" nêÂ£o mudava nada no lugar onde o modelo êÂ©
de fato escolhido.

### 3.16 ê¢â¬â Clicar num card levava embora em vez de ligar

`ac35c47` êÂ· Ligar/desligar sêÂ³ existia dentro de um "modo curadoria" escondido.
Fora dele, clicar num card ia para o Create ê¢â¬â quem clicava querendo **ativar** um
modelo era levado embora, e o modelo continuava desligado. Modelo desligado
tambêÂ©m sumia da lista, entêÂ£o nêÂ£o havia como ligêÂ¡-lo de volta.

---

## Parte 4 ê¢â¬â Bugs QUE EU INTRODUZI

Defeitos criados por mim durante esta implementaêÂ§êÂ£o. EstêÂ£o aqui com a mesma
prioridade dos outros, porque um histêÂ³rico que sêÂ³ conta os erros dos outros nêÂ£o
serve para nada.

### 4.1 ê¢â¬â `creditIds` nunca declarado: a aba Models apagava o app inteiro

Introduzido em `cabe485`, corrigido em `1bd64c6`.

O commit acrescentou o botêÂ£o "Plan credits" usando `creditIds` e **nêÂ£o declarou a
variêÂ¡vel**. `ReferenceError` no render, React desmonta a êÂ¡rvore, e a pêÂ¡gina fica
**preta** ê¢â¬â nêÂ£o sêÂ³ o catêÂ¡logo, o app todo.

Foi o usuêÂ¡rio quem reportou. A API estava intacta o tempo todo (`/api/models`:
200, 73 modelos, 11ms). O mesmo commit deixou pela metade o que prometia: a lista
fixa `["agnes","ARCKHêimg"]` continuou na interface enquanto o servidor jêÂ¡
derivava a classe do adapter.

**Por que passou:** o teste que cobria isso existia e nunca rodou (3.14).

### 4.2 ê¢â¬â A trava de rede nêÂ£o travava ninguêÂ©m

Introduzido em `8814c7d`, corrigido em `0738f85`.

Entreguei a trava de loopback testando contra a API direto (porta 8787), onde ela
funcionava. Mas o navegador **nêÂ£o fala com a API direto**: fala com o Vite, que
repassa. Quem abre o socket êÂ© o proxy, na mesma mêÂ¡quina ê¢â¬â entêÂ£o todo mundo
parecia local. Medido com o estêÂºdio em `--lan`:

```
http://192.168.1.172:5200/api/config ê¢â â writable = true    ê¢â Â a porta que se usa
http://192.168.1.172:8787/api/config ê¢â â writable = false   ê¢â Â a porta que testei
```

**A liêÂ§êÂ£o:** testei a porta que provava meu ponto, nêÂ£o a porta que as pessoas
usam.

### 4.3 ê¢â¬â ReferêÂªncia local quebrava a geraêÂ§êÂ£o remota

Introduzido junto com o Redo (`87e6747`), corrigido em `2db8ba4`.

O Redo recarregava a referêÂªncia preferindo `local_url` (`/media/...`), que êÂ©
caminho **relativo** ê¢â¬â sêÂ³ este servidor sabe resolver. Mandado a um provedor
remoto, ele respondeu o êÂ³bvio: *"image must be a public http(s) URL or valid
base64 image data"*.

NêÂ£o dava para resolver com um formato êÂºnico, porque cada provedor aceita uma
coisa (medido): Agnes aceita base64 (a doc afirma exigir URL pêÂºblica, e êÂ© falso);
Kling recebe caminho local e faz o upload sozinho; kie e fal sêÂ³ URL pêÂºblica;
ARCKHêimg base64 cru. O adapter passou a **declarar** o que aceita.

### 4.4 ê¢â¬â Miniatura quebrada ao restaurar referêÂªncia no Redo

Introduzido em `87e6747`, corrigido em `59907a7`.

A barra desenha a miniatura a partir de `preview`, que no upload êÂ© um object URL
criado do `File` ê¢â¬â memêÂ³ria do navegador, nunca persistida. A referêÂªncia
restaurada aparecia quebrada mesmo estando **êÂ­ntegra no disco** (a URL gravada
responde 200).

### 4.5 ê¢â¬â Redo nêÂ£o subia para o painel de criaêÂ§êÂ£o

Introduzido em `87e6747`, corrigido em `24418c4`.

Dois motivos: quem rola nesta aplicaêÂ§êÂ£o êÂ© o container `.scroll`, nêÂ£o a janela
(entêÂ£o `window.scrollTo` nêÂ£o movia nada), e o salto precisava acontecer **depois**
do React trocar de aba. Com o arquivo cheio, a rolagem suave levava segundos ê¢â¬â
durante os quais a tela parecia nêÂ£o ter reagido ao clique.

### 4.6 ê¢â¬â Sufixo de rota indo para a API do provedor

Corrigido em `43c31af` (ARCKHêimg) e `85aeb23` (Agnes).

`/edit` e `/i2v` existem no registry sêÂ³ para declarar a lane. Eu mandava o sufixo
para a API, que respondia `model_not_found`. Na Agnes o defeito ficou **invisêÂ­vel
por um tempo** porque sêÂ³ `t2i` e `t2v` tinham sido testados.

Agravante do mesmo commit: `model_not_found` vinha embrulhado em 503 e disparava
o retry de 503 ê¢â¬â **quatro tentativas com backoff para um erro que nunca
melhoraria**.

### 4.7 ê¢â¬â Pedir arquivos em JSON ao motor de modelo

Corrigido dentro de `09ae4fe`.

Escolhi JSON como formato de saêÂ­da do construtor. O Qwen devolveu 18 mil
caracteres e o parse morreu na posiêÂ§êÂ£o 5731. NêÂ£o êÂ© falha do modelo: escapar
milhares de caracteres de HTML dentro de string JSON, sem errar uma vez, êÂ© frêÂ¡gil
por construêÂ§êÂ£o. Trocado por delimitador de linha, onde nada precisa ser escapado.

### 4.8 ê¢â¬â Injetar a referêÂªncia crua diluêÂ­a o prompt

Corrigido em `7b66049`.

Injetei 20 mil caracteres de HTML da referêÂªncia no prompt. Resultado medido:
~99% do prompt era marcaêÂ§êÂ£o (5.000 tokens contra 60 do brief) e a saêÂ­da **ignorou
a referêÂªncia por completo** ê¢â¬â a referêÂªncia era escura, a saêÂ­da veio clara e
serifada. Trocado por um resumo de design de algumas centenas de tokens.

### 4.9 ê¢â¬â "GrêÂ¡tis" como suposiêÂ§êÂ£o codificada

Corrigido em `cabe485`, apontado pelo usuêÂ¡rio.

Escrevi na interface que Agnes e ARCKHêimg **sêÂ£o** gratuitos. NêÂ£o sêÂ£o: grêÂ¡tis nêÂ£o
êÂ© propriedade de um provedor, êÂ© o que a conta cobra hoje. O free tier do Gemini
esgotou no meio da prêÂ³pria sessêÂ£o em que escrevi isso.

### 4.10 ê¢â¬â RêÂ³tulos com duas aêÂ§êÂµes e um nome sêÂ³

Corrigido em `5c479fb`.

"Free only" e "Local only" faziam **duas** coisas anunciando uma: ligavam aquele
grupo e desligavam todo o resto. A segunda aêÂ§êÂ£o ficava escondida atrêÂ¡s de um
rêÂ³tulo que nêÂ£o a anunciava.

### 4.11 ê¢â¬â Input controlado que apagava o espaêÂ§o

Corrigido em `d4209b2`.

Dividia e dava trim a **cada tecla**: o espaêÂ§o era apagado no instante em que era
digitado, e "selfie de mêÂ£o" virava "selfiedemao".

### 4.12 ê¢â¬â ComentêÂ¡rio JSX quebrando o build

Corrigido em `e61b5a3`.

Um `{/* */}` dentro de `{cond && ( ... )}` vira um segundo filho da expressêÂ£o, o
que nêÂ£o compila. Eu tinha commitado sem olhar a saêÂ­da do build.

### 4.13 ê¢â¬â `mergeEnvText` punha linha em branco no topo

Corrigido antes do commit, pego pelo teste que eu tinha acabado de escrever.
Arquivo vazio (`""`) virava `[""]` no split, e a primeira linha do `.env` saêÂ­a em
branco.

---

## Parte 5 ê¢â¬â PadrêÂµes que se repetiram

Ler os 37 commits de uma vez faz alguns padrêÂµes saltarem:

**A documentaêÂ§êÂ£o do provedor mente.** A doc da Agnes afirma exigir URL pêÂºblica
para referêÂªncia ê¢â¬â aceita base64. A doc antiga falava em modos `t2v`/`ti2vid` que
devolvem 400. O `getTask` do kie estêÂ¡ aposentado. Em todos os casos, quem decidiu
foi o teste contra a API viva.

**Testar sêÂ³ o caminho feliz esconde metade.** `/edit` e `/i2v` quebrados por
meses porque sêÂ³ `t2i` e `t2v` tinham sido exercitados. A trava de rede testada na
porta errada. O teste e2e que existia e nunca rodou.

**Erro engolido êÂ© pior que erro cru.** `publicProviderError` trocando tudo por
"tente de novo" escondeu dois bugs reais. Pegar a linha errada do stack trace
entregou `Node.js v24.13.0` como diagnêÂ³stico.

**Um êÂºnico elo êÂ© um ponto êÂºnico de falha.** O free tier do Gemini esgotou e
derrubou o refino de todos os modelos, o que fez a Agnes recusar por portuguêÂªs.
O sintoma apareceu longe da causa.

**Falhar em silêÂªncio êÂ© o pior jeito de falhar.** A build que passou por
"completa" sem o `app.js` entregou uma pêÂ¡gina com o conteêÂºdo invisêÂ­vel. Parecia
fonte que nêÂ£o carregou; era conteêÂºdo que nunca apareceria.

**O que nêÂ£o êÂ© medido êÂ© inventado.** Custo em crêÂ©dito nêÂ£o vira dêÂ³lar. PreêÂ§o que
nêÂ£o veio nêÂ£o êÂ© "atualizado". Modelo cobrado por segundo de compute êÂ© `unknown`,
nêÂ£o um chute.

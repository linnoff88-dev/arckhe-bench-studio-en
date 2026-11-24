# HistÃ³rico: do kit original ao 1.3.2

O que foi construÃ­do em cima do Bench Studio original, e todos os defeitos
encontrados no caminho â€” **separando os que jÃ¡ existiam dos que eu introduzi**.

Base: 43 commits, de 2026-08-13 a 2026-08-17.

> **Sobre os hashes:** este repositÃ³rio comeÃ§a com um commit Ãºnico, entÃ£o os
> hashes citados abaixo sÃ£o do repositÃ³rio de desenvolvimento e nÃ£o resolvem
> aqui. Eles ficam porque identificam cada mudanÃ§a de forma Ãºnica no relato â€” o
> valor do documento estÃ¡ no que aconteceu e por quÃª, nÃ£o em clicar no link.

---

## Parte 1 â€” O ponto de partida

O kit original (`62ae1d5`, `574aa0e`) entregava:

- 37 rotas de imagem e vÃ­deo, **todas no fal.ai**
- refino de prompt por perfil de modelo
- ledger de custo em dÃ³lar
- espelhamento local dos arquivos
- servidor MCP para conectar Claude, Codex e Cursor
- construtor de sites e documentos via Codex

Era um sistema de **um provedor**. NÃ£o existia o conceito de "provider": o
cÃ³digo falava fal diretamente, em todos os pontos.

---

## Parte 2 â€” O que foi implementado

### Multi-provider: de 37 para 73 modelos

| Commit | O quÃª |
|---|---|
| `8f95c30` | **Camada PROVIDERS** â€” um contrato (submit/poll/quote/actual), N backends. Modelo sem `provider` = fal, entÃ£o as 37 rotas nÃ£o mudaram no dia zero. |
| `9177c2d` | **Agnes** (4 modelos, custo zero) â€” primeiro provedor nÃ£o-fal |
| `43c31af` | **ARCKHÉimg** (2 modelos, local na GPU) |
| `85aeb23` | **kie.ai** (4 modelos, crÃ©ditos) |
| `1120d1a`, `7ac3f10` | **Kling** (26 modelos) via CLI oficial com OAuth; catÃ¡logo gerado sozinho do `who_am_i` |

### CatÃ¡logo e curadoria

| Commit | O quÃª |
|---|---|
| `91240ab` | Disponibilidade real por provedor (fato) separada de curadoria (preferÃªncia) |
| `2cf724c` | Filtros, aÃ§Ã£o em lote sobre o recorte, atualizaÃ§Ã£o sob demanda com frequÃªncia ajustÃ¡vel |
| `5c479fb` | Free e Local viraram interruptores de verdade; entra "Clear all" |
| `6df3037` | Provedor virou chip com filtro e interruptor prÃ³prio; rota visÃ­vel no Create |
| `cabe485` | Classe de custo derivada do adapter (free/credits/paid/unknown) |
| `d046777` | Curadoria passa a valer tambÃ©m no seletor do Create e no MCP |

### Resultados e fluxo de trabalho

| Commit | O quÃª |
|---|---|
| `87e6747` | **Redo** â€” refazer um resultado com a configuraÃ§Ã£o exata |
| `f30185e` | Filtros de resultados por tipo, provedor e modelo |
| `d4209b2` | **Aba Modes** â€” criar modos e submodos sem tocar em cÃ³digo |

### Construtor de sites e documentos

| Commit | O quÃª |
|---|---|
| `09ae4fe` | Motor escolhÃ­vel: codex, claude code, qwen local, openrouter |
| `d7ebd9a` | Editar e apagar arquivos da build; detectar arquivo referenciado e ausente |
| `8f6cfc9` | Build falhada mostra o motivo real e os arquivos que sobraram |
| `c0378f4` | Rodada de conserto quando o modelo esquece um arquivo |
| `7b66049` | ReferÃªncia de acabamento configurÃ¡vel pela tela + resumo de design |

### ConfiguraÃ§Ã£o e seguranÃ§a (esta sessÃ£o)

| Commit | O quÃª |
|---|---|
| `1b444d6` | `.env.example` com as 16 variÃ¡veis reais (documentava 5) |
| `8814c7d` | **Tela de Config** + trava de loopback + error boundary por workspace |
| `0738f85` | **Senha opcional** (scrypt, cookie httpOnly) + correÃ§Ã£o da trava |

### Infraestrutura

| Commit | O quÃª |
|---|---|
| `459df15` | `BENCH_WEB_HOST` â€” publicar a interface na rede local |
| `b263aa5` | VersÃ£o no topo, lida do `package.json`; interface toda em inglÃªs |
| `e61b7c4` | Cadeia de refino com trÃªs elos |

---

## Parte 3 â€” Bugs DO SISTEMA ORIGINAL

Defeitos que jÃ¡ estavam no cÃ³digo do kit, ou em premissas que ele assumia.
Nenhum destes foi introduzido por mim.

### 3.1 â€” Chrome do macOS fixo no cÃ³digo

`09ae4fe` Â· **Gerar PDF nunca funcionaria em Linux.** O caminho do Chrome estava
escrito fixo, no formato do macOS. Corrigido: procura os nomes usuais e aceita
`BENCH_CHROME`.

### 3.2 â€” `stderrReason` pegava a linha errada do stack trace

`09ae4fe` Â· A mensagem de um stack trace estÃ¡ na **primeira** linha; o cÃ³digo
pegava a Ãºltima, entregando `at async file:///...project_runner.mjs:87:1` como
"motivo do erro".

Complemento em `8f6cfc9`: numa falha real do usuÃ¡rio, a tela mostrou
`Node.js v24.13.0` â€” o rodapÃ© do stack. O motivo passou a sair do
`codex-events.jsonl`, onde a Ãºltima fala do agente explica a causa muito melhor.
A falha real passou a dizer: *"o sandbox do workspace falhou ao iniciar (bwrap:
Failed RTM_NEWADDR: Operation not permitted)"*.

### 3.3 â€” O padrÃ£o de erro nÃ£o casava com `Error:` puro

`7b66049` Â· O padrÃ£o exigia prefixo antes de `Error`, casando com `TypeError` e
falhando justamente no `Error:` puro â€” que Ã© o que `throw new Error` produz. A
tela mostrava um quadro do stack no lugar do motivo escrito Ã  mÃ£o.

### 3.4 â€” `publicProviderError` escondia os bugs

`85aeb23` Â· Trocava **toda** mensagem de erro por "tente de novo". Isso nÃ£o
protegia ninguÃ©m: escondia defeitos reais (os do item 3.5) de quem podia
consertÃ¡-los. Agora repassa a mensagem do adapter, redigindo a chave.

### 3.5 â€” Data URI de referÃªncia inchava o recibo e vazava como texto na tela

`39380ec` Â· Uma referÃªncia enviada como data URI chega com o arquivo **inteiro**
em base64 â€” 2 MB para uma imagem comum. Dois estragos:

1. **Na tela:** o painel listava os params como texto, entÃ£o 2 MB de base64 eram
   despejados na tela.
2. **No peso:** os bytes iam para o banco, e o `/api/ledger` passou a trafegar
   8 MB a cada abertura â€” por causa de **duas linhas**.

Medido depois da correÃ§Ã£o: 8210 kB â†’ 98 kB; maior linha 2 MB â†’ 3 kB.

### 3.6 â€” `.env.example` documentava 5 variÃ¡veis; o cÃ³digo lia 16

`1b444d6` Â· Quem clonasse descobria o resto no erro.

### 3.7 â€” O `.env` do projeto nunca era lido

`8814c7d` Â· O servidor sÃ³ carregava `~/.env`, embora o `.env.example` sempre
tenha documentado a precedÃªncia com o arquivo do projeto no meio. **Copiar o
exemplo para `.env` nÃ£o fazia efeito nenhum.**

### 3.8 â€” `BENCH_DATA_DIR` vindo de arquivo era ignorado em silÃªncio

`8814c7d` Â· O carregamento do ambiente rodava **depois** de `DATA` jÃ¡ ter sido
resolvido. A variÃ¡vel era lida quando jÃ¡ nÃ£o servia para nada.

### 3.9 â€” Sem `FAL_KEY`, o estÃºdio nÃ£o subia

`8814c7d` Â· Morria no boot com `exit(1)`, contradizendo a regra de todos os
outros provedores â€” cada um aparece indisponÃ­vel com o motivo. Quem usasse sÃ³
Agnes ou modelos locais nÃ£o conseguia nem abrir a interface para descobrir o que
faltava. Isso tambÃ©m inviabilizava VPS e distribuiÃ§Ã£o.

### 3.10 â€” Grid do catÃ¡logo esticava os cards ao filtrar

`b263aa5` Â· `repeat(auto-fit, ...)` colapsa as trilhas vazias e estica os cards
restantes pela largura toda: com 4 modelos filtrados, cada card virava uma faixa.
`auto-fill` mantÃ©m as trilhas.

### 3.11 â€” A lista do seletor era invisÃ­vel

`b263aa5` Â· O `select` tinha fundo `rgba(255,255,255,.03)`, e a lista suspensa
**nativa** herda essa cor â€” texto claro sobre fundo claro. A lista existia e nÃ£o
dava para ler.

### 3.12 â€” Contraste reprovado no WCAG AA

`8814c7d` Â· Interruptores ligados eram branco sobre o roxo do accent: 3,05:1,
contra os 4,5:1 exigidos. Sempre foram â€” sÃ³ nÃ£o apareciam porque a aba Models
estava quebrada (ver 4.1).

### 3.13 â€” Nenhum error boundary na Ã¡rvore

`8814c7d` Â· Qualquer exceÃ§Ã£o em qualquer aba desmontava o app inteiro. NÃ£o era um
bug ativo, era a **ausÃªncia de contenÃ§Ã£o** que transformou o bug 4.1 numa tela
preta total em vez de um cartÃ£o de erro.

### 3.14 â€” A suÃ­te e2e nunca tinha rodado nesta mÃ¡quina

`1bd64c6` Â· O Chromium do Playwright nÃ£o estava instalado. Havia um teste
chamado *"primary navigation exposes every workspace without console errors"* que
cobria exatamente o bug 4.1 â€” e nunca teve como executar.

### 3.15 â€” Curadoria nÃ£o valia onde o modelo Ã© escolhido

`d046777` Â· Buraco encontrado pelo usuÃ¡rio: desligar modelos mudava sÃ³ a
aparÃªncia do catÃ¡logo. O seletor do Create e o `list_models` do MCP seguiam
oferecendo os 73. "Desliguei 60 modelos" nÃ£o mudava nada no lugar onde o modelo Ã©
de fato escolhido.

### 3.16 â€” Clicar num card levava embora em vez de ligar

`ac35c47` Â· Ligar/desligar sÃ³ existia dentro de um "modo curadoria" escondido.
Fora dele, clicar num card ia para o Create â€” quem clicava querendo **ativar** um
modelo era levado embora, e o modelo continuava desligado. Modelo desligado
tambÃ©m sumia da lista, entÃ£o nÃ£o havia como ligÃ¡-lo de volta.

---

## Parte 4 â€” Bugs QUE EU INTRODUZI

Defeitos criados por mim durante esta implementaÃ§Ã£o. EstÃ£o aqui com a mesma
prioridade dos outros, porque um histÃ³rico que sÃ³ conta os erros dos outros nÃ£o
serve para nada.

### 4.1 â€” `creditIds` nunca declarado: a aba Models apagava o app inteiro

Introduzido em `cabe485`, corrigido em `1bd64c6`.

O commit acrescentou o botÃ£o "Plan credits" usando `creditIds` e **nÃ£o declarou a
variÃ¡vel**. `ReferenceError` no render, React desmonta a Ã¡rvore, e a pÃ¡gina fica
**preta** â€” nÃ£o sÃ³ o catÃ¡logo, o app todo.

Foi o usuÃ¡rio quem reportou. A API estava intacta o tempo todo (`/api/models`:
200, 73 modelos, 11ms). O mesmo commit deixou pela metade o que prometia: a lista
fixa `["agnes","ARCKHÉimg"]` continuou na interface enquanto o servidor jÃ¡
derivava a classe do adapter.

**Por que passou:** o teste que cobria isso existia e nunca rodou (3.14).

### 4.2 â€” A trava de rede nÃ£o travava ninguÃ©m

Introduzido em `8814c7d`, corrigido em `0738f85`.

Entreguei a trava de loopback testando contra a API direto (porta 8787), onde ela
funcionava. Mas o navegador **nÃ£o fala com a API direto**: fala com o Vite, que
repassa. Quem abre o socket Ã© o proxy, na mesma mÃ¡quina â€” entÃ£o todo mundo
parecia local. Medido com o estÃºdio em `--lan`:

```
http://192.168.1.172:5200/api/config â†’ writable = true    â† a porta que se usa
http://192.168.1.172:8787/api/config â†’ writable = false   â† a porta que testei
```

**A liÃ§Ã£o:** testei a porta que provava meu ponto, nÃ£o a porta que as pessoas
usam.

### 4.3 â€” ReferÃªncia local quebrava a geraÃ§Ã£o remota

Introduzido junto com o Redo (`87e6747`), corrigido em `2db8ba4`.

O Redo recarregava a referÃªncia preferindo `local_url` (`/media/...`), que Ã©
caminho **relativo** â€” sÃ³ este servidor sabe resolver. Mandado a um provedor
remoto, ele respondeu o Ã³bvio: *"image must be a public http(s) URL or valid
base64 image data"*.

NÃ£o dava para resolver com um formato Ãºnico, porque cada provedor aceita uma
coisa (medido): Agnes aceita base64 (a doc afirma exigir URL pÃºblica, e Ã© falso);
Kling recebe caminho local e faz o upload sozinho; kie e fal sÃ³ URL pÃºblica;
ARCKHÉimg base64 cru. O adapter passou a **declarar** o que aceita.

### 4.4 â€” Miniatura quebrada ao restaurar referÃªncia no Redo

Introduzido em `87e6747`, corrigido em `59907a7`.

A barra desenha a miniatura a partir de `preview`, que no upload Ã© um object URL
criado do `File` â€” memÃ³ria do navegador, nunca persistida. A referÃªncia
restaurada aparecia quebrada mesmo estando **Ã­ntegra no disco** (a URL gravada
responde 200).

### 4.5 â€” Redo nÃ£o subia para o painel de criaÃ§Ã£o

Introduzido em `87e6747`, corrigido em `24418c4`.

Dois motivos: quem rola nesta aplicaÃ§Ã£o Ã© o container `.scroll`, nÃ£o a janela
(entÃ£o `window.scrollTo` nÃ£o movia nada), e o salto precisava acontecer **depois**
do React trocar de aba. Com o arquivo cheio, a rolagem suave levava segundos â€”
durante os quais a tela parecia nÃ£o ter reagido ao clique.

### 4.6 â€” Sufixo de rota indo para a API do provedor

Corrigido em `43c31af` (ARCKHÉimg) e `85aeb23` (Agnes).

`/edit` e `/i2v` existem no registry sÃ³ para declarar a lane. Eu mandava o sufixo
para a API, que respondia `model_not_found`. Na Agnes o defeito ficou **invisÃ­vel
por um tempo** porque sÃ³ `t2i` e `t2v` tinham sido testados.

Agravante do mesmo commit: `model_not_found` vinha embrulhado em 503 e disparava
o retry de 503 â€” **quatro tentativas com backoff para um erro que nunca
melhoraria**.

### 4.7 â€” Pedir arquivos em JSON ao motor de modelo

Corrigido dentro de `09ae4fe`.

Escolhi JSON como formato de saÃ­da do construtor. O Qwen devolveu 18 mil
caracteres e o parse morreu na posiÃ§Ã£o 5731. NÃ£o Ã© falha do modelo: escapar
milhares de caracteres de HTML dentro de string JSON, sem errar uma vez, Ã© frÃ¡gil
por construÃ§Ã£o. Trocado por delimitador de linha, onde nada precisa ser escapado.

### 4.8 â€” Injetar a referÃªncia crua diluÃ­a o prompt

Corrigido em `7b66049`.

Injetei 20 mil caracteres de HTML da referÃªncia no prompt. Resultado medido:
~99% do prompt era marcaÃ§Ã£o (5.000 tokens contra 60 do brief) e a saÃ­da **ignorou
a referÃªncia por completo** â€” a referÃªncia era escura, a saÃ­da veio clara e
serifada. Trocado por um resumo de design de algumas centenas de tokens.

### 4.9 â€” "GrÃ¡tis" como suposiÃ§Ã£o codificada

Corrigido em `cabe485`, apontado pelo usuÃ¡rio.

Escrevi na interface que Agnes e ARCKHÉimg **sÃ£o** gratuitos. NÃ£o sÃ£o: grÃ¡tis nÃ£o
Ã© propriedade de um provedor, Ã© o que a conta cobra hoje. O free tier do Gemini
esgotou no meio da prÃ³pria sessÃ£o em que escrevi isso.

### 4.10 â€” RÃ³tulos com duas aÃ§Ãµes e um nome sÃ³

Corrigido em `5c479fb`.

"Free only" e "Local only" faziam **duas** coisas anunciando uma: ligavam aquele
grupo e desligavam todo o resto. A segunda aÃ§Ã£o ficava escondida atrÃ¡s de um
rÃ³tulo que nÃ£o a anunciava.

### 4.11 â€” Input controlado que apagava o espaÃ§o

Corrigido em `d4209b2`.

Dividia e dava trim a **cada tecla**: o espaÃ§o era apagado no instante em que era
digitado, e "selfie de mÃ£o" virava "selfiedemao".

### 4.12 â€” ComentÃ¡rio JSX quebrando o build

Corrigido em `e61b5a3`.

Um `{/* */}` dentro de `{cond && ( ... )}` vira um segundo filho da expressÃ£o, o
que nÃ£o compila. Eu tinha commitado sem olhar a saÃ­da do build.

### 4.13 â€” `mergeEnvText` punha linha em branco no topo

Corrigido antes do commit, pego pelo teste que eu tinha acabado de escrever.
Arquivo vazio (`""`) virava `[""]` no split, e a primeira linha do `.env` saÃ­a em
branco.

---

## Parte 5 â€” PadrÃµes que se repetiram

Ler os 37 commits de uma vez faz alguns padrÃµes saltarem:

**A documentaÃ§Ã£o do provedor mente.** A doc da Agnes afirma exigir URL pÃºblica
para referÃªncia â€” aceita base64. A doc antiga falava em modos `t2v`/`ti2vid` que
devolvem 400. O `getTask` do kie estÃ¡ aposentado. Em todos os casos, quem decidiu
foi o teste contra a API viva.

**Testar sÃ³ o caminho feliz esconde metade.** `/edit` e `/i2v` quebrados por
meses porque sÃ³ `t2i` e `t2v` tinham sido exercitados. A trava de rede testada na
porta errada. O teste e2e que existia e nunca rodou.

**Erro engolido Ã© pior que erro cru.** `publicProviderError` trocando tudo por
"tente de novo" escondeu dois bugs reais. Pegar a linha errada do stack trace
entregou `Node.js v24.13.0` como diagnÃ³stico.

**Um Ãºnico elo Ã© um ponto Ãºnico de falha.** O free tier do Gemini esgotou e
derrubou o refino de todos os modelos, o que fez a Agnes recusar por portuguÃªs.
O sintoma apareceu longe da causa.

**Falhar em silÃªncio Ã© o pior jeito de falhar.** A build que passou por
"completa" sem o `app.js` entregou uma pÃ¡gina com o conteÃºdo invisÃ­vel. Parecia
fonte que nÃ£o carregou; era conteÃºdo que nunca apareceria.

**O que nÃ£o Ã© medido Ã© inventado.** Custo em crÃ©dito nÃ£o vira dÃ³lar. PreÃ§o que
nÃ£o veio nÃ£o Ã© "atualizado". Modelo cobrado por segundo de compute Ã© `unknown`,
nÃ£o um chute.

# Changelog

Versionamento `X.XX.YY`: dentro do mesmo major, o `YY` nunca volta a zero ê¢â¬â
correêÂ§êÂ£o incrementa `YY`, mudanêÂ§a de comportamento incrementa `XX` carregando o
`YY`, e sêÂ³ a virada de major zera o resto.

## 1.5.2

### Novo
- **A senha êÂ© oferecida no `remote.sh open`.** Ela sêÂ³ pode ser definida na
  prêÂ³pria mêÂ¡quina ê¢â¬â e o script estêÂ¡ na mêÂ¡quina. Perguntar ali êÂ© o êÂºltimo momento
  barato: depois que a porta abre, quem estêÂ¡ do outro lado nêÂ£o consegue definir
  senha nenhuma. Responder `n` (ou nêÂ£o ter terminal) abre sem senha, como antes;
  quem aceita cai no `npm run set-password` de verdade, que pergunta duas vezes e
  nêÂ£o ecoa. A ordem recomendada na VPS virou `npm install` ê¢â â
  `npm run set-password` ê¢â â `remote.sh open`.

### Corrigido
- **O aviso de exposiêÂ§êÂ£o mentia depois de definir a senha.** A tela de Config
  olhava sêÂ³ `lan_exposed` e continuava dizendo "has no authentication" com senha
  ativa ê¢â¬â o jeito mais rêÂ¡pido de ensinar alguêÂ©m a ignorar um aviso. Agora sêÂ£o
  duas mensagens diferentes: porta aberta sem senha (vermelho) e porta aberta com
  senha (informativo, lembrando que o trêÂ¡fego êÂ© HTTP puro).

### Mudado
- **Modo leitura deixa de mostrar formulêÂ¡rio morto.** Vindo da rede, o campo de
  senha e os campos de chave davam a entender que dava para editar e nêÂ£o davam.
  No lugar deles aparece o comando que resolve (`npm run set-password`, na
  mêÂ¡quina) e a explicaêÂ§êÂ£o de por que a trava existe: êÂ© ela que impede quem achou
  a porta aberta de pêÂ´r uma senha prêÂ³pria e trancar o dono para fora.
- **Modo leitura nêÂ£o expêÂµe mais o caminho absoluto do `.env`** (denunciava, entre
  outras coisas, que o processo roda como root) e **desabilita o `Test`** dos
  provedores ê¢â¬â testar êÂ© aêÂ§êÂ£o, nêÂ£o leitura. Os botêÂµes de salvar somem em vez de
  aparecerem cinzentos.

## 1.4.2

### Novo
- **`scripts/remote.sh` ê¢â¬â abrir e fechar o acesso remoto num comando.** Expor o
  estêÂºdio eram trêÂªs passos manuais (`.env`, regra de firewall, lembrar de
  desfazer os dois); agora êÂ© `open` / `close` / `status`. O `close` lêÂª um arquivo
  de estado escrito no `open` e desfaz exatamente aquilo, em vez de chutar. A
  regra de SSH êÂ© liberada antes de qualquer `ufw enable` e nunca êÂ© removida ê¢â¬â êÂ©
  assim que as pessoas se trancam para fora do prêÂ³prio servidor. Flags
  `--ip <endereêÂ§o>` (sêÂ³ aquele endereêÂ§o) e `--firewall` (ligar o ufw).
- **Continua entrando sem senha, e o script diz isso.** A postura de fêÂ¡brica nêÂ£o
  mudou: o `open` avisa na tela, e nêÂ£o bloqueia.

### MudanêÂ§a de comportamento
- **A API passa a escutar sêÂ³ em loopback** (`BENCH_API_HOST`, padrêÂ£o
  `127.0.0.1`). Antes, `app.listen(PORT)` a punha em todas as interfaces: expor a
  interface expunha junto o endereêÂ§o que grava arquivo e gasta dinheiro, sem
  ninguêÂ©m ter pedido. O opt-out consciente êÂ© `BENCH_API_HOST=0.0.0.0`.

### DocumentaêÂ§êÂ£o
- README: seêÂ§êÂµes **Reaching it from another machine** e **Leaving it up safely**;
  URL de clone corrigida para `linnoff88-dev/bench-studio-en`; referêÂªncia ao
  inexistente `./dev.sh --lan` substituêÂ­da; bloco duplicado de SECURITY.md
  removido.
- Guia: passo de acesso remoto e tabela de endurecimento.

## 1.3.2

### Novo
- **Tela de configuraêÂ§êÂ£o** (botêÂ£o `Config`, no topo êÂ  direita, junto de Usage e
  Ledger). Mostra, por variêÂ¡vel: se estêÂ¡ presente, de onde veio (ambiente
  exportado, `.env` do projeto, `~/.env`), os 4 êÂºltimos caracteres e o que ela
  habilita. **Nenhum valor de segredo êÂ© enviado ao navegador** ê¢â¬â presenêÂ§a,
  origem e cauda, nada alêÂ©m disso. Grava no `.env` do projeto com escrita
  atêÂ´mica e permissêÂ£o `600`, preservando comentêÂ¡rios e variêÂ¡veis desconhecidas.
- **GravaêÂ§êÂ£o sêÂ³ da prêÂ³pria mêÂ¡quina.** `POST /api/config` responde 403 quando a
  requisiêÂ§êÂ£o nêÂ£o vem de loopback; com `--lan` a tela fica em modo leitura para
  quem estêÂ¡ na rede. A checagem êÂ© no socket, nêÂ£o numa flag: `BENCH_WEB_HOST`
  governa em que interface o Vite escuta, nêÂ£o de onde a requisiêÂ§êÂ£o chegou.
- **Aviso de exposiêÂ§êÂ£o.** Com o estêÂºdio publicado na rede, a tela diz o que isso
  significa: nêÂ£o hêÂ¡ autenticaêÂ§êÂ£o nenhuma, e quem alcanêÂ§a a porta gera com as
  suas chaves e lêÂª o seu histêÂ³rico.
- **Teste de provedor pela tela** (`POST /api/config/test/:provider`): pinga de
  verdade e devolve o motivo quando falha.
- **Error boundary por workspace.** Uma exceêÂ§êÂ£o numa aba vira um cartêÂ£o de erro
  naquela aba, com o resto do estêÂºdio vivo.

### Corrigido
- **A aba Models derrubava o estêÂºdio inteiro.** `creditIds` era usado no botêÂ£o
  "Plan credits" e nunca declarado: `ReferenceError` no render, React desmonta a
  êÂ¡rvore e a pêÂ¡gina fica preta ê¢â¬â nêÂ£o sêÂ³ o catêÂ¡logo, o app todo. `freeIds` e
  `creditIds` agora saem de `cost_class`, derivado do adapter, em vez da lista
  fixa `["agnes","ARCKHêimg"]` que tinha ficado para trêÂ¡s na interface.
- **O `.env` do projeto nunca era lido.** O servidor sêÂ³ carregava `~/.env`,
  embora `.env.example` sempre tenha documentado a precedêÂªncia com o arquivo do
  projeto no meio. Quem copiava o exemplo para `.env` nêÂ£o via efeito nenhum.
- **`BENCH_DATA_DIR` vindo de arquivo era ignorado em silêÂªncio**: o carregamento
  do ambiente rodava depois de `DATA` jêÂ¡ ter sido resolvido. O carregamento
  passou para antes de qualquer constante derivada de env.
- **Sem `FAL_KEY`, o estêÂºdio nêÂ£o subia.** Morria no boot com `exit(1)`,
  contradizendo a regra que vale para todos os outros provedores ê¢â¬â cada um
  aparece indisponêÂ­vel com o motivo. Quem usa sêÂ³ Agnes ou os modelos locais nêÂ£o
  conseguia nem abrir a interface para descobrir o que faltava. Agora sobe com
  um aviso, e os 37 modelos fal aparecem indisponêÂ­veis.
- **A suêÂ­te e2e nunca tinha rodado nesta mêÂ¡quina** (o Chromium do Playwright nêÂ£o
  estava instalado). O teste `primary navigation ... without console errors`
  cobria exatamente o bug do catêÂ¡logo.

## 1.2.2

### Novo
- **ReferêÂªncia de acabamento configurêÂ¡vel pela tela** (Websites e Documents), em
  vez de sêÂ³ variêÂ¡vel de ambiente. Caminho inexistente êÂ© recusado na hora.
- Motores de modelo (Qwen local, OpenRouter) passam a receber a referêÂªncia como
  **resumo de design** ê¢â¬â tokens, fontes, paleta, raios. Injetar o HTML cru
  afogava o pedido: num teste medido, ocupou ~99% do prompt e a saêÂ­da ignorou a
  referêÂªncia por completo.

### Corrigido
- `stderrReason` ignorava a mensagem de um `throw new Error(...)`: o padrêÂ£o
  exigia prefixo antes de "Error", casando com `TypeError` e falhando no `Error:`
  puro. A tela mostrava um quadro do stack no lugar do motivo.

## 1.1.2

### Novo
- Provedor vira chip com filtro e interruptor prêÂ³prio no catêÂ¡logo.
- Rota (provedor) visêÂ­vel ao lado do nome do modelo no seletor do Create.

### Corrigido
- "GrêÂ¡tis" era suposiêÂ§êÂ£o escrita na interface; virou classe de custo derivada do
  orêÂ§amento de cada adapter (`no cost`, `plan credits`, `paid`, `priced after run`).

## 1.0.1

### Corrigido
- Clicar num card para ligar um modelo levava para a tela de criaêÂ§êÂ£o. O modo
  curadoria escondido acabou: cada card tem interruptor prêÂ³prio, sempre visêÂ­vel.

## 1.0.0

Primeira versêÂ£o desta linha: camada de providers (fal, Agnes, KIE, Kling,
ARCKHêimg), aba de modos, curadoria de catêÂ¡logo, construtor com motor escolhêÂ­vel
e cadeia de refino de prompt com fallback.

# Changelog

Versionamento `X.XX.YY`: dentro do mesmo major, o `YY` nunca volta a zero â€”
correÃ§Ã£o incrementa `YY`, mudanÃ§a de comportamento incrementa `XX` carregando o
`YY`, e sÃ³ a virada de major zera o resto.

## 1.5.2

### Novo
- **A senha Ã© oferecida no `remote.sh open`.** Ela sÃ³ pode ser definida na
  prÃ³pria mÃ¡quina â€” e o script estÃ¡ na mÃ¡quina. Perguntar ali Ã© o Ãºltimo momento
  barato: depois que a porta abre, quem estÃ¡ do outro lado nÃ£o consegue definir
  senha nenhuma. Responder `n` (ou nÃ£o ter terminal) abre sem senha, como antes;
  quem aceita cai no `npm run set-password` de verdade, que pergunta duas vezes e
  nÃ£o ecoa. A ordem recomendada na VPS virou `npm install` â†’
  `npm run set-password` â†’ `remote.sh open`.

### Corrigido
- **O aviso de exposiÃ§Ã£o mentia depois de definir a senha.** A tela de Config
  olhava sÃ³ `lan_exposed` e continuava dizendo "has no authentication" com senha
  ativa â€” o jeito mais rÃ¡pido de ensinar alguÃ©m a ignorar um aviso. Agora sÃ£o
  duas mensagens diferentes: porta aberta sem senha (vermelho) e porta aberta com
  senha (informativo, lembrando que o trÃ¡fego Ã© HTTP puro).

### Mudado
- **Modo leitura deixa de mostrar formulÃ¡rio morto.** Vindo da rede, o campo de
  senha e os campos de chave davam a entender que dava para editar e nÃ£o davam.
  No lugar deles aparece o comando que resolve (`npm run set-password`, na
  mÃ¡quina) e a explicaÃ§Ã£o de por que a trava existe: Ã© ela que impede quem achou
  a porta aberta de pÃ´r uma senha prÃ³pria e trancar o dono para fora.
- **Modo leitura nÃ£o expÃµe mais o caminho absoluto do `.env`** (denunciava, entre
  outras coisas, que o processo roda como root) e **desabilita o `Test`** dos
  provedores â€” testar Ã© aÃ§Ã£o, nÃ£o leitura. Os botÃµes de salvar somem em vez de
  aparecerem cinzentos.

## 1.4.2

### Novo
- **`scripts/remote.sh` â€” abrir e fechar o acesso remoto num comando.** Expor o
  estÃºdio eram trÃªs passos manuais (`.env`, regra de firewall, lembrar de
  desfazer os dois); agora Ã© `open` / `close` / `status`. O `close` lÃª um arquivo
  de estado escrito no `open` e desfaz exatamente aquilo, em vez de chutar. A
  regra de SSH Ã© liberada antes de qualquer `ufw enable` e nunca Ã© removida â€” Ã©
  assim que as pessoas se trancam para fora do prÃ³prio servidor. Flags
  `--ip <endereÃ§o>` (sÃ³ aquele endereÃ§o) e `--firewall` (ligar o ufw).
- **Continua entrando sem senha, e o script diz isso.** A postura de fÃ¡brica nÃ£o
  mudou: o `open` avisa na tela, e nÃ£o bloqueia.

### MudanÃ§a de comportamento
- **A API passa a escutar sÃ³ em loopback** (`BENCH_API_HOST`, padrÃ£o
  `127.0.0.1`). Antes, `app.listen(PORT)` a punha em todas as interfaces: expor a
  interface expunha junto o endereÃ§o que grava arquivo e gasta dinheiro, sem
  ninguÃ©m ter pedido. O opt-out consciente Ã© `BENCH_API_HOST=0.0.0.0`.

### DocumentaÃ§Ã£o
- README: seÃ§Ãµes **Reaching it from another machine** e **Leaving it up safely**;
  URL de clone corrigida para `linnoff88-dev/bench-studio-en`; referÃªncia ao
  inexistente `./dev.sh --lan` substituÃ­da; bloco duplicado de SECURITY.md
  removido.
- Guia: passo de acesso remoto e tabela de endurecimento.

## 1.3.2

### Novo
- **Tela de configuraÃ§Ã£o** (botÃ£o `Config`, no topo Ã  direita, junto de Usage e
  Ledger). Mostra, por variÃ¡vel: se estÃ¡ presente, de onde veio (ambiente
  exportado, `.env` do projeto, `~/.env`), os 4 Ãºltimos caracteres e o que ela
  habilita. **Nenhum valor de segredo Ã© enviado ao navegador** â€” presenÃ§a,
  origem e cauda, nada alÃ©m disso. Grava no `.env` do projeto com escrita
  atÃ´mica e permissÃ£o `600`, preservando comentÃ¡rios e variÃ¡veis desconhecidas.
- **GravaÃ§Ã£o sÃ³ da prÃ³pria mÃ¡quina.** `POST /api/config` responde 403 quando a
  requisiÃ§Ã£o nÃ£o vem de loopback; com `--lan` a tela fica em modo leitura para
  quem estÃ¡ na rede. A checagem Ã© no socket, nÃ£o numa flag: `BENCH_WEB_HOST`
  governa em que interface o Vite escuta, nÃ£o de onde a requisiÃ§Ã£o chegou.
- **Aviso de exposiÃ§Ã£o.** Com o estÃºdio publicado na rede, a tela diz o que isso
  significa: nÃ£o hÃ¡ autenticaÃ§Ã£o nenhuma, e quem alcanÃ§a a porta gera com as
  suas chaves e lÃª o seu histÃ³rico.
- **Teste de provedor pela tela** (`POST /api/config/test/:provider`): pinga de
  verdade e devolve o motivo quando falha.
- **Error boundary por workspace.** Uma exceÃ§Ã£o numa aba vira um cartÃ£o de erro
  naquela aba, com o resto do estÃºdio vivo.

### Corrigido
- **A aba Models derrubava o estÃºdio inteiro.** `creditIds` era usado no botÃ£o
  "Plan credits" e nunca declarado: `ReferenceError` no render, React desmonta a
  Ã¡rvore e a pÃ¡gina fica preta â€” nÃ£o sÃ³ o catÃ¡logo, o app todo. `freeIds` e
  `creditIds` agora saem de `cost_class`, derivado do adapter, em vez da lista
  fixa `["agnes","ARCKHÉimg"]` que tinha ficado para trÃ¡s na interface.
- **O `.env` do projeto nunca era lido.** O servidor sÃ³ carregava `~/.env`,
  embora `.env.example` sempre tenha documentado a precedÃªncia com o arquivo do
  projeto no meio. Quem copiava o exemplo para `.env` nÃ£o via efeito nenhum.
- **`BENCH_DATA_DIR` vindo de arquivo era ignorado em silÃªncio**: o carregamento
  do ambiente rodava depois de `DATA` jÃ¡ ter sido resolvido. O carregamento
  passou para antes de qualquer constante derivada de env.
- **Sem `FAL_KEY`, o estÃºdio nÃ£o subia.** Morria no boot com `exit(1)`,
  contradizendo a regra que vale para todos os outros provedores â€” cada um
  aparece indisponÃ­vel com o motivo. Quem usa sÃ³ Agnes ou os modelos locais nÃ£o
  conseguia nem abrir a interface para descobrir o que faltava. Agora sobe com
  um aviso, e os 37 modelos fal aparecem indisponÃ­veis.
- **A suÃ­te e2e nunca tinha rodado nesta mÃ¡quina** (o Chromium do Playwright nÃ£o
  estava instalado). O teste `primary navigation ... without console errors`
  cobria exatamente o bug do catÃ¡logo.

## 1.2.2

### Novo
- **ReferÃªncia de acabamento configurÃ¡vel pela tela** (Websites e Documents), em
  vez de sÃ³ variÃ¡vel de ambiente. Caminho inexistente Ã© recusado na hora.
- Motores de modelo (Qwen local, OpenRouter) passam a receber a referÃªncia como
  **resumo de design** â€” tokens, fontes, paleta, raios. Injetar o HTML cru
  afogava o pedido: num teste medido, ocupou ~99% do prompt e a saÃ­da ignorou a
  referÃªncia por completo.

### Corrigido
- `stderrReason` ignorava a mensagem de um `throw new Error(...)`: o padrÃ£o
  exigia prefixo antes de "Error", casando com `TypeError` e falhando no `Error:`
  puro. A tela mostrava um quadro do stack no lugar do motivo.

## 1.1.2

### Novo
- Provedor vira chip com filtro e interruptor prÃ³prio no catÃ¡logo.
- Rota (provedor) visÃ­vel ao lado do nome do modelo no seletor do Create.

### Corrigido
- "GrÃ¡tis" era suposiÃ§Ã£o escrita na interface; virou classe de custo derivada do
  orÃ§amento de cada adapter (`no cost`, `plan credits`, `paid`, `priced after run`).

## 1.0.1

### Corrigido
- Clicar num card para ligar um modelo levava para a tela de criaÃ§Ã£o. O modo
  curadoria escondido acabou: cada card tem interruptor prÃ³prio, sempre visÃ­vel.

## 1.0.0

Primeira versÃ£o desta linha: camada de providers (fal, Agnes, KIE, Kling,
ARCKHÉimg), aba de modos, curadoria de catÃ¡logo, construtor com motor escolhÃ­vel
e cadeia de refino de prompt com fallback.

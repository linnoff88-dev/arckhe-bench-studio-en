# Acesso remoto e instalaÃ§Ã£o em VPS

O que ficou decidido, por quÃª, e o que fazer na prÃ¡tica. Vale para VPS, para a
mÃ¡quina do escritÃ³rio vista de casa, e para qualquer caso em que o estÃºdio
precise ser alcanÃ§ado de fora.

VersÃ£o de referÃªncia: **1.5.2**.

---

## 1. O resumo, se vocÃª sÃ³ quer o comando

Numa mÃ¡quina nova que vai ser alcanÃ§ada de fora, nesta ordem:

```bash
git clone git@github.com:linnoff88-dev/bench-studio-en.git
cd bench-studio-en
npm install
npm run set-password        # antes de abrir a porta, nÃ£o depois
./scripts/remote.sh open    # publica a interface + regra de firewall
npm run dev
```

Ao terminar:

```bash
./scripts/remote.sh close
```

`./scripts/remote.sh status` responde a qualquer momento: aberto ou fechado, em
que porta, com ou sem senha, firewall ativo ou nÃ£o.

---

## 2. Por que a senha vem antes da porta

Esta Ã© a regra que organiza todo o resto:

> **A senha sÃ³ pode ser definida na prÃ³pria mÃ¡quina.** Pela rede Ã© 403 â€” mesmo
> com sessÃ£o vÃ¡lida, mesmo jÃ¡ logado com a senha certa.

`server.mjs:1827` recusa `POST /api/config/password` de qualquer origem que nÃ£o
seja loopback. O mesmo vale para gravar chave de provedor.

NÃ£o Ã© descuido, Ã© a proteÃ§Ã£o principal do modo aberto. O estÃºdio sobe **sem
senha** de propÃ³sito. Se a gravaÃ§Ã£o fosse liberada pela rede, o primeiro estranho
que achasse a porta aberta poderia **definir uma senha e trancar o dono para
fora** â€” sem recuperaÃ§Ã£o por e-mail, sem nada a fazer alÃ©m de voltar ao SSH.
Do jeito atual, quem tem a mÃ¡quina sempre ganha.

A consequÃªncia prÃ¡tica Ã© a assimetria: **depois que a porta abre, ninguÃ©m do
outro lado consegue mais fechar essa brecha**. Por isso o momento de pÃ´r a senha
Ã© a instalaÃ§Ã£o, e por isso o `remote.sh open` pergunta antes de abrir.

### O que o `open` faz com isso

```
!  No password: whoever reaches the address gets in â€” that is the default.
   Set a password now? [Y/n]
```

- `Y` â†’ chama o `npm run set-password` de verdade (pergunta duas vezes, nÃ£o
  ecoa, nÃ£o passa por argumento nem pelo histÃ³rico do shell).
- `n`, Enter, ou **nenhum terminal** (pipe, CI, cron) â†’ abre sem senha e avisa em
  vermelho. NÃ£o bloqueia â€” decisÃ£o consciente.

### Como trocar a senha depois

Sempre na mÃ¡quina:

```bash
npm run set-password              # define ou substitui; vale na hora, sem restart
npm run set-password -- --remove  # remove
```

Esqueceu? Apague a linha `BENCH_PASSWORD` do `.env` e reinicie. Ã‰ o caminho de
recuperaÃ§Ã£o, de propÃ³sito: quem tem o arquivo jÃ¡ tem as chaves dentro dele.

---

## 3. O que o `remote.sh` faz, exatamente

TrÃªs verbos, um arquivo de estado.

| Comando | O que faz |
|---|---|
| `./scripts/remote.sh open` | oferece a senha, publica a interface, abre a porta no ufw, grava o estado |
| `./scripts/remote.sh close` | lÃª o estado e desfaz exatamente aquilo |
| `./scripts/remote.sh status` | aberto/fechado, porta, senha, firewall |

Flags:

```bash
./scripts/remote.sh open --ip 203.0.113.7   # sÃ³ esse endereÃ§o, nÃ£o a internet
./scripts/remote.sh open --firewall         # tambÃ©m liga o ufw (SSH liberado antes)
```

O que ele toca, e nada alÃ©m disso:

- `.env` â†’ `BENCH_WEB_HOST=0.0.0.0` e `BENCH_API_HOST=127.0.0.1`, com `chmod 600`
- `ufw` â†’ `allow OpenSSH`, depois `allow <porta>/tcp`
- `data/remote.state` â†’ porta, valor anterior de `BENCH_WEB_HOST`, se a regra foi
  criada, restriÃ§Ã£o de IP e o horÃ¡rio

DecisÃµes dentro do script:

- **O `close` lÃª o estado, nÃ£o chuta.** Ele desfaz o que aquele `open` fez, nÃ£o
  o que um `open` genÃ©rico costuma fazer.
- **A regra de SSH Ã© liberada antes de qualquer `ufw enable` e nunca Ã©
  removida.** Remover essa regra Ã© como as pessoas se trancam para fora do
  prÃ³prio servidor.
- **Idempotente.** Rodar duas vezes nÃ£o quebra.
- **Ele avisa se a porta continua escutando** depois do `close` â€” Ã© o processo
  antigo, que precisa de restart.
- **Ele nÃ£o liga o firewall sozinho.** Se o ufw estiver instalado e inativo, ele
  diz isso e oferece o `--firewall`, em vez de mudar a polÃ­tica da mÃ¡quina por
  conta prÃ³pria.

---

## 4. A API nunca Ã© publicada

MudanÃ§a de comportamento na 1.4.2: `app.listen(PORT)` virou
`app.listen(PORT, BENCH_API_HOST)`, com padrÃ£o `127.0.0.1`.

Antes, a API escutava em todas as interfaces. Publicar a interface publicava
junto a porta 8787 â€” que Ã© a que grava arquivo, chama provedor e gasta dinheiro â€”
sem ninguÃ©m ter pedido. Agora sÃ³ a interface (5200) vai para fora; a API atende a
interface, que roda na mesma mÃ¡quina.

O opt-out consciente existe: `BENCH_API_HOST=0.0.0.0`. Tenha um motivo.

---

## 5. A tela de Config vista da rede

Ela Ã© a mesma tela para quem estÃ¡ na mÃ¡quina e para quem chega de fora â€” sÃ³ que
em modo leitura, porque o servidor recusa a gravaÃ§Ã£o de qualquer jeito. O que
mudou na 1.5.2 foi parar de mentir sobre isso:

| Antes | Agora |
|---|---|
| dizia "has no authentication" **mesmo com senha definida** | duas mensagens: porta aberta sem senha (vermelho) e porta aberta com senha (informativa, lembrando que o trÃ¡fego Ã© HTTP puro) |
| campo de senha desabilitado, sem dizer o que fazer | o comando que resolve (`npm run set-password`, na mÃ¡quina) e o motivo da trava |
| campos de chave desabilitados | "defina na mÃ¡quina" + link do provedor |
| mostrava o caminho absoluto do `.env` | escondido em modo leitura â€” ele denunciava, entre outras coisas, que o processo roda como root |
| botÃ£o `Test` ativo pela rede | sÃ³ na mÃ¡quina: testar dispara chamada ao provedor, Ã© aÃ§Ã£o, nÃ£o leitura |
| botÃµes de salvar cinzentos | somem |

O que continua visÃ­vel pela rede sem senha: quais provedores existem, se cada
chave estÃ¡ presente e seus 4 Ãºltimos caracteres. **Nunca o valor.**

---

## 6. Deixando no ar com seguranÃ§a

Em ordem do que mais protege:

1. **Senha na instalaÃ§Ã£o.** `npm run set-password` antes do `open`. Sem ela, a
   porta Ã© a Ãºnica barreira entre a internet e seus arquivos gerados.
2. **API em loopback.** Ã‰ o padrÃ£o. `BENCH_API_HOST=0.0.0.0` Ã© opt-out.
3. **Restringir quem alcanÃ§a.** `remote.sh open --ip <seu-ip>` ganha de porta
   aberta. Tailscale ganha das duas, e nÃ£o abre porta nenhuma.
4. **Firewall ligado.** `remote.sh open --firewall`. Confira **tambÃ©m** o painel
   de firewall do provedor da VPS: ele fica na frente do ufw e nÃ£o obedece a
   ninguÃ©m dentro da mÃ¡quina.
5. **HTTPS na frente.** DomÃ­nio apontado, nginx ou Caddy com Let's Encrypt
   servindo o `dist/` do `npm run build` e encaminhando `/api`, `/media`,
   `/previews`, `/inputs` e `/projects` para `127.0.0.1:8787`. Depois disso,
   feche a 5200 de vez.
6. **UsuÃ¡rio prÃ³prio, nÃ£o root**, sob unidade systemd, com `.env` em `600` â€” que
   Ã© como o estÃºdio jÃ¡ grava.
7. **Fechar quando o teste acabar.** `./scripts/remote.sh close`. A exposiÃ§Ã£o
   esquecida Ã© a que custa crÃ©dito de provedor.

### AtenÃ§Ã£o ao montar o nginx

A trava "sÃ³ grava quem estÃ¡ na mÃ¡quina" (`config_store.mjs:isLoopback`) aceita a
requisiÃ§Ã£o quando o socket Ã© loopback **e** o `X-Forwarded-For` tambÃ©m Ã© local â€”
ou quando nÃ£o hÃ¡ `X-Forwarded-For` nenhum.

AtrÃ¡s de um proxy, quem abre o socket Ã© o proxy, em 127.0.0.1. Se o nginx **nÃ£o**
mandar `X-Forwarded-For`, todo mundo passa a parecer local e a gravaÃ§Ã£o de chaves
fica aberta para a internet. O proxy do Vite manda (`xfwd: true` no
`vite.config.js`), por isso hoje funciona.

**Ao colocar nginx na frente, configure `proxy_set_header X-Forwarded-For`.**
Isto estÃ¡ registrado como pendÃªncia: o servidor deveria falhar fechado nesse
caso, em vez de depender da configuraÃ§Ã£o do proxy estar certa.

---

## 7. VariÃ¡veis envolvidas

| VariÃ¡vel | PadrÃ£o | Para que serve |
|---|---|---|
| `BENCH_WEB_HOST` | `127.0.0.1` | em que interface a UI escuta. O `remote.sh` mexe nela; vocÃª nÃ£o precisa |
| `BENCH_API_HOST` | `127.0.0.1` | em que interface a API escuta. Mudar isto Ã© publicar a API |
| `BENCH_WEB_PORT` | `5200` | porta da interface |
| `PORT` / `BENCH_API_PORT` | `8787` | porta da API |
| `BENCH_PASSWORD` | vazio | hash scrypt da senha. NÃ£o edite na mÃ£o: use `npm run set-password` |

Ordem de leitura: exportado no shell > `.env` do projeto > `~/.env`.

---

## 8. O que ficou em aberto

Duas coisas conhecidas, nenhuma delas bloqueia o uso:

1. **`isLoopback` atrÃ¡s de proxy reverso** â€” descrito na seÃ§Ã£o 6. SÃ³ morde com
   nginx/Caddy na frente. A correÃ§Ã£o seria falhar fechado (exigir o cabeÃ§alho
   explÃ­cito quando o estÃºdio estÃ¡ exposto), em vez de confiar na configuraÃ§Ã£o
   do proxy.
2. **O e2e depende de `FAL_KEY`.** Dois testes falham em mÃ¡quina sem chave:
   `e2e.spec.mjs:71` procura no seletor um modelo da fal que nÃ£o aparece sem
   chave, e `e2e.spec.mjs:195` compara um snapshot cuja barra de controles mostra
   outro modelo default. SÃ£o 4 falhas contando desktop e mobile. ConsequÃªncia:
   `npm run test:release` nÃ£o passa para quem clona o repo sem chave. A correÃ§Ã£o
   de verdade Ã© fixar um registry de teste, em vez de depender do que estÃ¡
   disponÃ­vel na mÃ¡quina.

---

## HistÃ³rico das versÃµes envolvidas

- **1.4.2** â€” `scripts/remote.sh` (`open`/`close`/`status`); API em loopback por
  padrÃ£o (`BENCH_API_HOST`); README com as seÃ§Ãµes de acesso remoto e
  endurecimento; correÃ§Ãµes de URL de clone, referÃªncia a um `dev.sh` inexistente
  e bloco duplicado.
- **1.5.2** â€” senha oferecida pelo `open`; tela de Config honesta em modo
  leitura; aviso de exposiÃ§Ã£o deixa de mentir quando hÃ¡ senha.

Detalhe por versÃ£o no [CHANGELOG.md](../CHANGELOG.md).

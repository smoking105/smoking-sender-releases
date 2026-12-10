<div align="center">

# 🚀 Smoking Sender

### Automação completa de vendas e envios de Robux no Discord

**Venda, entregue e gerencie Robux no automático — com loja no Discord, carteira do cliente, pagamentos via PIX e envio pelo LDPlayer rodando em segundo plano.**

[![Versão](https://img.shields.io/github/v/release/smoking105/smoking-sender-releases?label=versão&color=8A2BE2)](https://github.com/smoking105/smoking-sender-releases/releases/latest)
[![Plataforma](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)](#-requisitos)
[![Discord](https://img.shields.io/badge/Discord-Bot-5865F2?logo=discord&logoColor=white)](#-no-discord)
[![PIX](https://img.shields.io/badge/Pagamentos-PIX-32BCAD?logo=pix&logoColor=white)](#-pagamentos)
[![Proteção](https://img.shields.io/badge/Código-Binário%20Nativo-8A2BE2)](#-segurança-e-proteção)

![Banner do /menu](docs/img/menu-banner.png)

</div>

---

## 📖 Visão geral

O **Smoking Sender** é um sistema completo para quem revende **Robux**. Ele junta, num só lugar:

- Uma **loja no Discord** onde o cliente monta o carrinho, paga por **PIX** e recebe os Robux **sozinho**. Cada compra ganha um **tópico privado** no canal, com todo o atendimento ali.
- Uma **carteira do cliente** em **Robux e em reais**: depósito por PIX, compra sem taxa e Robux guardados quando a Roblox não deixa entregar.
- O **`/painel`** no Discord para mudar **tudo** da loja: mensagens, cores, emojis, o `/menu` e os **cargos** de quem compra.
- O **envio automático** dos Robux pelo **Roblox Plus (Premium)**, pelo **LDPlayer** em segundo plano (o seu PC continua livre).
- Um **painel web próprio** para controlar contas, estoque, instâncias, preços, pedidos, divulgação, atendimento e configurações.
- **Divulgação automática** e **atendimento com IA** nos seus servidores e DMs, com filas separadas.
- Gestão de **grupos do Roblox**: entrada em fila e **pagamentos de grupo** (group payout) no automático.

Tudo pensado para rodar **24h**, com segurança e o mínimo de trabalho manual.

---

## 🆕 Novidades da versão 1.0.20

- 💰 **Carteira do cliente** em Robux e em reais, com depósito por PIX nos dois.
- 🔁 **Nada se perde na entrega:** se a Roblox recusa (ex.: conta do cliente no limite), o que faltava vira **Robux na carteira** e ele usa em outro @username.
- 🎛️ **`/painel` no Discord:** mensagens, cores, tema dos emojis, o `/menu` inteiro e cargos por gasto.
- 🧵 **Tópico privado por compra:** carrinho, PIX e entrega visíveis num tópico só do cliente com você, que **fecha sozinho** quando a compra termina.
- 🏷️ **Cargos automáticos** para compradores e para quem gasta mais.
- ⚡ **2 filas de trabalho** (atendimento e divulgação) e respostas **2x mais rápidas**.
- 🛡️ Envio mais firme no LDPlayer: espera a tela carregar e **repete sozinho** quando nada saiu.

---

## ✨ O que o bot faz

### 🛒 Loja automática no Discord
- Painel de loja fixo (`/menu`) com **carrinho**: vários usernames e quantidades no mesmo pedido.
- **Cálculo de preço** na hora e verificação de **estoque** antes de cobrar.
- **Faixas de preço** que você define (três quantidades e o K de cada uma) ou um K fixo.
- **Taxa do PIX** em porcentagem, valor fixo ou os dois juntos.
- **PIX** com QR Code + copia e cola e **confirmação automática** do pagamento (inclusive PIX pago depois de vencer).
- **Entrega automática**: assim que o pagamento cai, os Robux saem sozinhos e o cliente é avisado.
- **Comprovante**: o cliente recebe o print da transferência no Roblox junto com o pedido entregue.
- **Cartão de compra** no canal que você escolher, com a **foto do Discord** de quem comprou, a quantia e o valor.

<div align="center">

| Carrinho | PIX |
|:---:|:---:|
| ![Carrinho](docs/img/carrinho.png) | ![PIX](docs/img/pix.png) |
| **Pedido entregue** | **Cartão de compra no canal** |
| ![Pedido entregue](docs/img/pedido-entregue.png) | ![Cartão de compra](docs/img/cartao-compra.png) |

</div>

### 🧵 Atendimento em tópico privado
- Quem clica em **Comprar Robux** no `/menu` de um canal ganha um **tópico privado** com você.
- Carrinho, PIX, andamento e entrega ficam **visíveis ali**, para os dois, sem mensagens que somem.
- O bot **marca o cliente** quando o pagamento cai e quando entrega. Você recebe o link do tópico no aviso de novo pedido.
- Quando a compra **termina**, o tópico é **trancado e arquivado** sozinho (✅ entregue, ❌ cancelado). O histórico continua lá.
- Clicou em comprar de novo? O bot reaproveita o tópico aberto ou cria um novo.
- Dá para desligar no `/painel` (a compra volta a ser no privado).

### 💰 Carteira do cliente (Robux e reais)
- **`/saldo`** ou o botão **Saldo** do `/menu`: mostra os **Robux** e os **reais** da carteira, o total gasto e o extrato.
- **Depósito por PIX** em **quantidade de Robux** (cobrado pela sua tabela de preços) **ou em reais**.
- No carrinho:
  - **Usar Robux da carteira**: entrega os Robux guardados em **qualquer @username**, sem pagar nada;
  - **Pagar com saldo**: usa os reais, **sem PIX e sem a taxa do PIX**.
- **Entrega recusada pela Roblox** (ex.: a conta do cliente bateu o limite): o que faltava vai **sozinho** para a carteira em Robux. O cliente recebe o aviso com os botões **Abrir carteira** e **Usar em outro nick**.
- Quando o bot **não tem certeza** se o envio saiu, nada vai sozinho: você confere no Roblox e decide entre **reenviar** e **mandar para a carteira** (comando ou botão no painel web).
- Você vê e **ajusta** a carteira de qualquer cliente, em reais ou em Robux.

### 🎛️ `/painel` — personalize a loja inteira pelo Discord
- **Menu:** troque o **texto**, a **imagem** (banner do bot, link próprio ou sem imagem) e o **nome dos botões** do `/menu`, ou esconda os que não usa. O botão **Adquirir Bot** e o link do GitHub ficam fixos.
- **Cores:** 8 cores em hex — painel, carrinho, aguardando PIX, entregando, entregue, problema, cancelado e carteira.
- **Emojis:** 9 temas prontos ou 3 cores suas. O bot **redesenha e publica** os emojis sozinho.
- **Mensagens:** edite as mensagens de pagamento, entrega, problema, carteira, depósito, tópico e o aviso de compra no canal. Aceita variáveis (`{cliente}`, `{robux}`, `{valor}`, `{pedido}`, `{contas}`, `{saldo}`, `{carteira}`, `{gasto}`, `{compras}`, `{cargo}`…), emojis do bot (`{e:loja_ok}`) e quebra de linha, com **prévia** e **voltar ao padrão**.
- **Cargos:** veja abaixo.
- **Carteira:** liga e desliga o uso no carrinho e define os limites do depósito.

<div align="center">

**Temas de emoji do `/painel`**

![Temas de emoji](docs/img/temas-emojis.png)

</div>

### 🏷️ Cargos para compradores
- **Cargo de comprador** na primeira compra entregue.
- **Cargos por valor gasto**: ex. R$ 100 → *VIP*, R$ 500 → *Elite*. Fica **só o da maior faixa** ou **acumula todos**, você escolhe.
- Mensagem de parabéns personalizável quando a pessoa ganha um cargo novo.
- Botão para **dar os cargos a quem já comprou** de uma vez.
- O painel avisa se falta permissão ou se o cargo do bot está abaixo dos cargos da loja.

### ⚡ Envio de Robux (Roblox Plus)
- Envio de uma conta com **Roblox Plus** para **um ou vários** usuários, dividindo entre as contas quando precisa.
- Envio **pelo perfil** (ID da Roblox → Send Robux): sem depender da busca por nick.
- Roda pelo **LDPlayer em segundo plano** (toques via ADB — não usa o mouse/teclado do PC).
- **Mede a velocidade do PC** e ajusta as esperas; em PC fraco usa uma instância e FPS mais baixo.
- **Repete sozinho** a parte em que o botão final de enviar nem chegou a ser tocado (nada saiu). Quando a dúvida é real, confere no **histórico da Roblox** antes de qualquer coisa: **nunca envia duas vezes**.
- O histórico mostra a **etapa** em que um envio parou, com o print da tela.
- **Fila inteligente** de envios. O **PIN** é opcional: dá para definir, trocar ou remover.

### 🔑 Contas do Roblox
- **Login por código do e-mail** (o padrão) ou por **usuário e senha**, numa janela separada e fora da tela.
- Se aparecer **captcha**, a janela vem para a frente para **você** resolver; depois o bot segue sozinho.
- Adicione **várias contas de uma vez** e **copie** o `User:Pass` ou o cookie de cada uma com um clique.
- **Aviso de cookie expirado** e conferência da conta direto na Roblox.

### 👥 Grupos do Roblox
- **Entrada em grupos** pelo link, em fila, com tratamento de grupos fechados (o pedido vai para o dono aprovar).
- **Pagamentos de grupo** (group payout) no automático, inclusive com **2FA**.
- Sincronização de **saldo e limite mensal** do grupo e gerenciamento de links e contas participantes.

### 📣 Divulgação automática
- Publica e **atualiza mensagens** de divulgação nos canais escolhidos, com `{stock}` trocado pelo estoque real.
- Para sozinha quando o estoque fica baixo e volta quando repõe.
- Canal que **sumiu** (apagado ou sem acesso) é desligado sozinho, e você recebe o aviso.
- **Fila própria**, separada do atendimento: uma não atrasa a outra.

### 💬 Atendimento com IA
- Responde clientes na **DM** e em menções, em português, de forma natural, com **Google Gemini**.
- Sabe **preço, taxa, estoque e contas prontas** na hora, e lembra da conversa.
- Manda o **`/menu`** quando a pessoa quer comprar, sem repetir.
- Quando **você responde à mão**, a IA **pausa 30 minutos** só com aquela pessoa.
- Chama você quando o assunto precisa do dono.

### 🖥️ Conta do Discord na janela do bot
- A divulgação e o atendimento usam a sua conta do Discord **logada numa janela própria do bot**: sem extensão e sem colar token.
- Atendimento e divulgação têm **cada um a sua aba e a sua fila**.

### 🤖 Adquirir Bot
- Todo `/menu` tem o botão **Adquirir Bot**. Quem compra paga um PIX que cai na conta do dono do projeto.
- Na DM, a pessoa recebe o **link de download** e chama **@smoking.000** com o comprovante para receber a licença.

### 📱 LDPlayer integrado
- **Detecta** se o LDPlayer 9 está instalado e oferece **baixar e instalar** com um clique.
- **Uma instância por conta**, criadas a partir de uma base com o Roblox já instalado.
- Ajuste de **CPU e memória** por instância (com recomendação automática pro seu PC).
- Ativação de **ADB** em massa e controle de ligar/desligar/ver tela de cada instância.
- Fecha sozinho os **anúncios** do LDPlayer.

### 🖥️ Painel web próprio
- Visão geral de **estoque, saldo, contas prontas, envios do dia e faturamento**.
- Gestão de **contas**, **preços**, **pedidos** (reentregar ou mandar para a carteira) e **histórico**.
- **Cor e fonte do painel** personalizáveis.
- **Acesso remoto seguro** via Tailscale (rede privada, nunca exposto na internet pública).
- **Backup e restauração** com um clique e **atualização automática** ao abrir.

---

## 📸 O painel por dentro

<div align="center">

**Visão geral** — estoque, saldo, contas prontas e envios do dia
![Painel — visão geral](docs/img/painel.jpg)

**Loja** — estoque, reservas, faturamento por período e o gráfico do mês
![Loja](docs/img/loja.jpg)

**Pedidos** — andamento de cada conta, reentregar ou mandar para a carteira do cliente
![Pedidos da loja](docs/img/pedidos.jpg)

**Contas** — saldo, quanto cada conta pode enviar hoje e copiar `User:Pass` ou cookie
![Contas](docs/img/contas.jpg)

**Instâncias** — uma por conta, com CPU, memória e ADB no LDPlayer
![Instâncias do LDPlayer](docs/img/instancias.jpg)

**Configurações** — Discord, a conta da janela do bot, Gemini, cor e fonte do painel
![Configurações](docs/img/configuracoes.jpg)

<sub>Prints com dados de exemplo.</sub>

</div>

---

## 🔒 Segurança e proteção

- **Código protegido:** todo o código do bot é compilado em **binário nativo** — não é possível abrir e ler o código-fonte.
- **Licenciamento KeyAuth:** o programa é liberado por **chave de licença**, validada a cada abertura. Sem internet, ele tenta de novo sozinho.
- **Seus dados ficam no seu PC:** tokens, cookies, PIN e credenciais ficam **só na sua máquina** — nunca são embutidos no programa distribuído.
- **Painel local e privado:** acesso protegido em `127.0.0.1`, com opção de acesso remoto por **rede privada**.
- **Proteção do cookie:** o bot recusa rodar com a internet do PC saindo por VPN, que trocaria o IP e derrubaria os cookies da Roblox.
- **Captcha sempre com você:** o bot nunca tenta resolver nem contornar captcha.
- **PIN opcional** nas ações sensíveis.

---

## 💳 Pagamentos

Receba as vendas por **PIX** com o gateway que preferir — escolha **um** no painel:

| Gateway | Status |
|---|---|
| **PushinPay** | ✅ Suportado |
| **Mercado Pago** | ✅ Suportado |
| **Eclipse Pay** | ✅ Suportado |
| **Sharpify** | ✅ Suportado |

As credenciais ficam salvas com segurança e você troca de gateway quando quiser, sem perder nada. Os depósitos da carteira usam o mesmo gateway.

---

## 🧩 Como funciona (resumo)

```
Cliente clica em Comprar no /menu  ──►  tópico privado com você
                                              │
                    carrinho  ──►  PIX ou carteira  ──►  pagamento confirmado
                                              │
                                              ▼
             Robux enviados automaticamente (LDPlayer + Roblox Plus)
                    │                                      │
          entregue ✅ + comprovante          Roblox recusou ➜ Robux na carteira
                    │                                      │
                    ▼                                      ▼
   cartão no canal · cargos · tópico fecha       cliente usa em outro @username
```

---

## 💻 Requisitos

- **Windows 10 ou 11**
- **LDPlayer 9** (o próprio bot ajuda a instalar)
- Uma ou mais contas do Roblox com **Roblox Plus (Premium)**
- Um **bot do Discord** (token) e uma conta de gateway de **PIX**
- **Licença** do Smoking Sender

---

## ▶️ Primeiros passos

1. **Baixe** a [versão mais recente](https://github.com/smoking105/smoking-sender-releases/releases/latest) e extraia a pasta.
2. Abra o programa **pela primeira vez numa janela do CMD** e **cole a sua licença** quando ele pedir.
3. O painel abre sozinho em **`http://127.0.0.1:8787`**, antes do bot entrar no Discord. Não precisa criar um arquivo `.env`.
4. Em **Configurações**, preencha o token do bot do Discord e o ID do dono. Ao salvar, o bot liga sozinho. No mesmo lugar entram o gateway de PIX e, se quiser, a IA do atendimento.
5. Em **Instâncias**, instale o LDPlayer (se precisar) e deixe o **Roblox** instalado na **instância 0**.
6. Adicione suas **contas** (login pelo código do e-mail) e pronto: é só vender. 🎉

**Para os cargos e o tópico funcionarem**, dê ao bot no servidor as permissões **Gerenciar cargos**, **Criar tópicos privados**, **Enviar mensagens em tópicos** e **Gerenciar tópicos**, e deixe o cargo do bot **acima** dos cargos da loja.

---

## 🎮 No Discord

Os comandos funcionam na **DM** e nos **canais do servidor**. Dá para autorizar o bot no servidor ou como aplicativo de usuário.

**Para os clientes**
- `/menu` — abre a **loja**: comprar Robux, calcular preço, meus pedidos, carteira e **Adquirir Bot**.
- `/comprar` — abre o carrinho.
- `/calcular` — calcula o preço em reais ou quantos Robux um valor compra.
- `/meuspedidos` — o cliente vê os pedidos dele.
- `/saldo` — a **carteira**: Robux, reais, extrato e depósito por PIX.

**Para o dono**
- `/painel` — personaliza a loja: menu, cores, emojis, mensagens, cargos e carteira.
- `/saldo usuario:@pessoa` — vê a carteira de qualquer um; `ajuste:` soma reais e `robux:` soma Robux (negativo tira).
- `/config` — preços da loja e o **canal do cartão de compra**.
- `/pedidos` — últimos pedidos da loja.
- `/reentregar` — põe de novo na fila um pedido pago que deu problema.
- `/paracarteira` — manda para a carteira do cliente os Robux que não saíram.
- `/enviar` — envia Robux direto, sem pagamento.
- `/fila` — mostra os envios na fila.
- `/pin` — define ou troca o PIN. Para tirar o PIN, use o painel.

---

## 📞 Contato e suporte

Ficou com dúvida, quer comprar ou precisa de suporte? Fale comigo:

<div align="center">

### 💬 Discord: **`@smoking.000`**
### 📱 WhatsApp: **[+63 995 188 6276](https://wa.me/639951886276)**

</div>

> Atendimento direto com o dono do projeto. Chame a qualquer momento! 🚀

---

<div align="center">

**Smoking Sender** — feito para revendedores que querem vender Robux no automático, com segurança e profissionalismo.

*Todos os direitos reservados. Uso mediante licença.*

</div>

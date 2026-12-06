<div align="center">

# 🚀 Smoking Sender

### Automação completa de vendas e envios de Robux no Discord

**Venda, entregue e gerencie Robux no automático — com painel próprio, pagamentos via PIX e envio pelo LDPlayer rodando em segundo plano.**

[![Plataforma](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)](#-requisitos)
[![Discord](https://img.shields.io/badge/Discord-Bot-5865F2?logo=discord&logoColor=white)](#-no-discord)
[![PIX](https://img.shields.io/badge/Pagamentos-PIX-32BCAD?logo=pix&logoColor=white)](#-pagamentos)
[![Proteção](https://img.shields.io/badge/Código-Binário%20Nativo-8A2BE2)](#-segurança-e-proteção)

</div>

---

## 📖 Visão geral

O **Smoking Sender** é um sistema completo para quem revende **Robux**. Ele junta, num só lugar:

- Uma **loja no Discord** onde o cliente compra e paga por **PIX** — e recebe os Robux **sozinho**, sem você fazer nada. Os comandos funcionam na **DM e nos canais do servidor**.
- Um **cartão de compra** no canal que você escolher: foto do Discord de quem pagou, quantia de Robux e valor.
- O **envio automático** dos Robux pelo recurso **Roblox Plus (Premium)**, usando o **LDPlayer** em segundo plano (o seu PC continua livre).
- Um **painel web próprio** para você controlar tudo: contas, estoque, instâncias, preços, divulgação, atendimento e configurações.
- **Modo VPN** opcional: a conta do Discord entra pela extensão do navegador, na internet dele.
- **Divulgação automática** e **atendimento com IA** nos seus servidores e DMs.
- Gestão de **grupos do Roblox**: entrada em fila e **pagamentos de grupo** (group payout) no automático.

Tudo pensado para rodar **24h**, com segurança e o mínimo de trabalho manual.

---

## ✨ O que o bot faz

### 🛒 Loja automática no Discord
- Painel de loja fixo com **carrinho** (vários usernames e quantidades no mesmo pedido).
- **Cálculo de preço** na hora e verificação de **estoque** antes de cobrar.
- **Faixas de preço** que você define (três quantidades e o K de cada uma) ou um K fixo.
- **Taxa do PIX** em porcentagem, valor fixo ou os dois juntos.
- Geração de **PIX** (QR Code + copia e cola) e **confirmação automática** do pagamento.
- **Entrega automática**: assim que o pagamento cai, os Robux saem sozinhos e o cliente é avisado.
- **Aviso no servidor**: quando o pedido é entregue, o canal configurado recebe um cartão com a **foto do Discord** de quem comprou, a **quantia** e o **valor**. A legenda é opcional.
- Acompanhamento do pedido pelo próprio cliente (status de cada conta do carrinho).

### ⚡ Envio de Robux (Roblox Plus)
- Envio direto de uma conta com **Roblox Plus** para **um ou vários** usuários.
- Roda pelo **LDPlayer em segundo plano** (toques via ADB — não usa o mouse/teclado do PC).
- **Fila inteligente** de envios. O **PIN** é opcional: dá para definir, trocar ou remover. Sem PIN, o envio segue direto.
- Conferência de **saldo** e de **conta** antes de cada envio, evitando erros.

### 👥 Grupos do Roblox
- **Entrada em grupos** pelo link, mesmo sem escolher uma conta para gerenciar. O menu de saldo e pagamentos só aparece quando essa conta está definida.
- Fila de entrada, com tratamento de grupos fechados: o pedido vai para o dono aprovar.
- **Pagamentos de grupo** (group payout) no automático, inclusive com **2FA**.
- Sincronização de **saldo e limite mensal** do grupo.
- Gerenciamento de links e contas participantes.

### 📣 Divulgação automática
- Publica e **atualiza mensagens** de divulgação nos canais escolhidos.
- **Interruptor liga/desliga** direto no painel.
- Usa os **emojis personalizados** do seu bot.

### 🌐 Modo VPN
- A conta do Discord entra pela extensão **Smoking Sender VPN**, usando a internet do navegador (útil com uma VPN ligada nesse navegador).
- Em **Configurações**, ligue o Modo VPN, abra as extensões do navegador, ative o modo do desenvolvedor e use **Carregar sem compactação** na pasta `extensao`, ao lado do programa.
- Cole o token no ícone da extensão. Ele fica no navegador, não no painel.
- A divulgação e o atendimento da conta só começam depois que a extensão conecta. O bot oficial, o PIX, a IA e o LDPlayer continuam na rede do PC.

### 💬 Atendimento com IA
- Responde clientes na **DM** e em menções, em português, de forma natural.
- Integração com **Google Gemini** (prompt, tom e preços totalmente configuráveis).
- **Interruptor liga/desliga** e registro de cada atendimento.

### 🤖 Adquirir Bot
- Todo `/menu` tem o botão **Adquirir Bot**. Quem compra paga um PIX que cai na conta do dono do projeto.
- Na DM, a pessoa recebe o **link de download** e chama **@smoking.000** com o comprovante para receber a licença.
- O botão vai junto em cada bot instalado. É por ele que o programa se espalha, e a venda fica com o dono do projeto.

### 📱 LDPlayer integrado
- **Detecta** se o LDPlayer 9 está instalado e oferece **baixar e instalar** com um clique.
- **Uma instância por conta**, criadas a partir de uma base com o Roblox já instalado.
- Ajuste de **CPU e memória** por instância (com recomendação automática pro seu PC).
- Ativação de **ADB** em massa e controle de ligar/desligar/ver tela de cada instância.

### 🖥️ Painel web próprio
- Visão geral de **estoque, saldo, contas prontas, envios do dia e faturamento**.
- Gestão de **contas (cookies)**, **preços**, **pedidos** e **histórico**.
- **Cor e fonte do painel** personalizáveis. O menu fica cinza e o item aberto preenche com a cor do tema.
- **Acesso remoto seguro** via Tailscale (rede privada, nunca exposto na internet pública).
- **Backup e restauração** com um clique e **atualização automática** ao abrir.

---

## 📸 O painel por dentro

<div align="center">

**Visão geral** — estoque, saldo, contas prontas e envios do dia
![Painel — visão geral](docs/img/painel.jpg)

**Loja** — estoque, faturamento e a escolha do gateway, com a logo de cada um
![Loja](docs/img/loja.jpg)

**Instâncias** — uma por conta, com CPU, memória e ADB no LDPlayer
![Instâncias do LDPlayer](docs/img/instancias.jpg)

**Configurações** — cor, fonte e o restante do painel
![Configurações](docs/img/configuracoes.jpg)

</div>

---

## 🔒 Segurança e proteção

- **Código protegido:** todo o código do bot é compilado em **binário nativo** — não é possível abrir e ler o código-fonte.
- **Licenciamento KeyAuth:** o programa é liberado por **chave de licença**, validada a cada abertura.
- **Seus dados ficam no seu PC:** tokens, cookies, PIN e credenciais ficam **só na sua máquina** — nunca são embutidos no programa distribuído.
- **Painel local e privado:** acesso protegido por token em `127.0.0.1`, com opção de acesso remoto por **rede privada**.
- **PIN opcional** nas ações sensíveis. Dá para remover no painel; o autenticador desliga junto. Cookies conferidos direto na Roblox.

---

## 💳 Pagamentos

Receba as vendas por **PIX** com o gateway que preferir — escolha **um** no painel:

| Gateway | Status |
|---|---|
| **PushinPay** | ✅ Suportado |
| **Mercado Pago** | ✅ Suportado |
| **Eclipse Pay** | ✅ Suportado |
| **Sharpify** | ✅ Suportado |

As credenciais ficam salvas com segurança e você troca de gateway quando quiser, sem perder nada.

---

## 🧩 Como funciona (resumo)

```
Cliente compra no /menu  ──►  PIX gerado  ──►  Pagamento confirmado
                                                      │
                                                      ▼
            Robux enviados automaticamente (LDPlayer + Roblox Plus)
                                                      │
                                                      ▼
     Cliente recebe o aviso  ·  o canal do servidor recebe o cartão da compra ✅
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

1. **Baixe** a versão mais recente e extraia a pasta.
2. Abra o programa **pela primeira vez numa janela do CMD** e **cole a sua licença** quando ele pedir.
3. O painel abre sozinho em **`http://127.0.0.1:8787`**, antes do bot entrar no Discord. Não precisa criar um arquivo `.env`.
4. Em **Configurações**, preencha o token do bot do Discord e o ID do dono. Ao salvar, o bot liga sozinho. No mesmo lugar entram o gateway de PIX e, se quiser, a IA do atendimento.
5. Em **Instâncias**, instale o LDPlayer (se precisar) e deixe o **Roblox** instalado na **instância 0**.
6. Adicione suas **contas** e pronto: é só vender. 🎉

---

## 🎮 No Discord

Os comandos funcionam na **DM** e nos **canais do servidor**. Dá para autorizar o bot no servidor ou como aplicativo de usuário.

- `/menu` — abre a **loja** para o cliente comprar Robux e **Adquirir Bot**.
- `/comprar` — abre o carrinho.
- `/calcular` — calcula o preço em reais ou quantos Robux um valor compra.
- `/meuspedidos` — o cliente vê os pedidos dele.
- `/config` — (dono) preços da loja e o **canal do cartão de compra**. A legenda é opcional (`{cliente}`, `{nome}`, `{robux}`, `{valor}`, `{pedido}`, `{contas}`).
- `/pedidos` — (dono) últimos pedidos da loja.
- `/reentregar` — (dono) põe de novo na fila um pedido pago que deu problema.
- `/enviar` — (dono) envia Robux direto, sem pagamento.
- `/fila` — (dono) mostra os envios na fila.
- `/pin` — (dono) define ou troca o PIN. Para tirar o PIN, use o painel.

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

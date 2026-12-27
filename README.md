<div align="center">

# Smoking Sender

**Bot de Discord grátis para vender Robux no automático.**<br>
Loja, PIX, carteira do cliente, divulgação e atendimento. As entregas saem pelos servidores do Smoking Delivery.

[![Baixar](https://img.shields.io/github/v/release/smoking105/smoking-sender-releases?label=baixar&color=8A2BE2)](https://github.com/smoking105/smoking-sender-releases/releases/latest)
[![Smoking Delivery](https://img.shields.io/badge/API-Smoking%20Delivery-8A2BE2)](https://painel.smokingstore.shop)
[![Comunidade](https://img.shields.io/badge/Discord-Smoking%20Systems-5865F2?logo=discord&logoColor=white)](https://discord.gg/bpgGNwdagm)

![Painel do Smoking Sender](docs/img/painel-api.jpg)

</div>

## Nada para instalar além do bot

**Não precisa** de LDPlayer, emulador, nem do Roblox aberto ou instalado no seu PC.

| No seu PC | Nos servidores do [Smoking Delivery](https://painel.smokingstore.shop) |
|---|---|
| O bot do Discord e o painel | As suas contas do Roblox |
| Loja, PIX e carteiras | O envio dos Robux e o comprovante |
| Divulgação e atendimento | Os grupos e o pagamento pelos fundos |

O bot é **grátis**, sem licença e sem mensalidade. O **Smoking Delivery é obrigatório**: ele cobra uma taxa por entrega e por entrada em grupo, descontada do saldo que você deposita no site.

## O que precisa

- **Windows 10 ou 11**
- Um **bot do Discord** (o token dele) e o ID da sua conta do Discord
- Uma conta no **[Smoking Delivery](https://painel.smokingstore.shop)** com:
  - uma **chave da API**
  - **saldo** para as taxas
  - uma ou mais contas do Roblox com **Roblox Plus** e Robux
- Para receber por **PIX**: conta na PushinPay, Mercado Pago, Eclipse Pay, Sharpify ou Banco Inter
- Para o atendimento com IA (opcional): uma chave do Google Gemini

## Como começar

1. Baixe a [versão mais recente](https://github.com/smoking105/smoking-sender-releases/releases/latest), extraia a pasta e abra o programa. O painel aparece em `http://127.0.0.1:8787`.
2. No [Smoking Delivery](https://painel.smokingstore.shop), abra **API Keys** e crie uma chave com estas permissões: consultar estoque, consultar e gerenciar contas, consultar e criar tarefas, consultar e gerenciar grupos, consultar saldo.
3. No painel do bot, em **Configurações**, cole a chave da API, o token do bot e o ID do dono.
4. Escolha se a entrega é **normal** ou **prioritária**. A prioritária passa na frente da fila e custa o dobro da taxa.
5. Em **Contas**, adicione as suas contas do Roblox.
6. Em **Loja**, escolha o gateway de PIX e os preços. No Discord, use `/menu`.

![Chave da API nas configurações](docs/img/chave-api.jpg)

**Já usava a versão antiga?** Sua loja, carteiras e preços continuam. Cole a chave da API e, em **Contas**, clique em **Enviar minhas contas para o site**. Nenhuma conta sai do seu PC sem esse clique. Até fazer isso, o bot não entrega.

## Como o cliente compra

O cliente abre o `/menu`, monta o carrinho com um ou vários nicks e paga no PIX. Quando o pagamento cai, os Robux saem sozinhos e ele recebe o comprovante.

![Menu da loja no Discord](docs/img/loja-menu.png)

| Carrinho | PIX |
|---|---|
| ![Carrinho](docs/img/loja-carrinho.png) | ![Pagamento por PIX](docs/img/loja-pix.png) |
| **Pedido entregue** | **Aviso de compra** |
| ![Pedido entregue](docs/img/loja-entregue.png) | ![Aviso de compra](docs/img/loja-compra.png) |

## O painel

**Loja:** preços, taxa do PIX, estoque, pedidos e faturamento.

![Loja](docs/img/painel-loja.jpg)

**Carteiras:** o saldo de cada cliente, em Robux e em reais.

![Carteiras](docs/img/painel-carteiras.jpg)

**Contas:** saldo e limite do dia e do mês de cada conta, lidos do Smoking Delivery.

![Contas](docs/img/painel-contas.jpg)

**Grupos:** entrada das contas nos grupos e pagamento pelos fundos, para qualquer nick e no valor que você escolher.

![Grupos](docs/img/painel-grupos.jpg)

E mais:

- **`/painel` no Discord:** mensagens, cores, emojis, botões e cargos da loja
- **Divulgação** nos canais que você escolher
- **Atendimento** com IA, que você liga e desliga em cada conversa com `!on` e `!off`

<sub>As imagens usam dados de exemplo.</sub>

## Bom saber

- A Roblox só deixa pagar pelos fundos do grupo quem está nele há pelo menos 14 dias.
- Conta de menor de idade só envia com a conta do responsável cadastrada.
- Captcha é sempre você quem resolve.

## Contato e comunidade

- Discord: **[Smoking Systems](https://discord.gg/bpgGNwdagm)** ou `@smoking.000`
- WhatsApp: [+63 995 188 6276](https://wa.me/639951886276)
- API do Smoking Delivery: [documentação](https://painel.smokingstore.shop/docs)

# Contato comercial da Refrain

O formulário envia uma única solicitação para a API do Gabarito, definida
em `config.js`. A API grava o pedido antes de responder. A confirmação inclui
um protocolo que permite à equipe localizar o pedido. O protocolo não dá acesso
a dados do cliente nem abre o portal de um diagnóstico pago.

O formulário não envia dados ao FormSubmit. Se o aplicativo ficar indisponível
ou não confirmar a gravação, o visitante pode repetir o envio na mesma página.
O formulário preserva o texto. O link de e-mail abre uma mensagem para
`contato@refrain.com.br` sem copiar os campos preenchidos.

## Ordem de publicação

1. Disponibilizar primeiro a rota `POST /api/leads` no Gabarito e verificar o fluxo em um ambiente de teste.
2. Publicar o site com o novo `config.js` e a página de contato na mesma revisão.
3. Para reverter, voltar primeiro o site à versão anterior. A API adicional pode continuar disponível.

## Teste local

Na pasta do site, execute `python3 -m http.server 8765 --bind 127.0.0.1`.
Em uma cópia de desenvolvimento do Gabarito, inicie `PORT=3210 python3 dev_server.py`
sem configuração de produção. Abra `http://127.0.0.1:8765/orcamento.html`.

- Complete o diagnóstico e confira se o formulário distingue o plano sugerido do escolhido.
- Sem autorização de contato, o formulário deve indicar o campo pendente.
- Com dados fictícios e autorização, confira o protocolo e a opção de enviar outra mensagem.
- Pare a API e tente novamente. Confira se o texto digitado e a opção de e-mail continuam visíveis.

O fluxo antigo da porta 8787 continua separado. Os links de acesso dos clientes
apontam para `https://app.refrain.com.br/#recover`, sem copiar parâmetros do site.

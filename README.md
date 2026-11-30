# Simulação de Pedidos iFood

Este projeto simula o fluxo de realização de um pedido no iFood, demonstrando como diferentes serviços se comunicam para processar uma solicitação. A ideia é representar o caminho percorrido pelo pedido, desde o cliente até os serviços de pagamento, restaurante e banco de dados.

ACESSE AQUI: https://caua-andrade.github.io/Pedido-Ifood-ADA/

## Funcionalidades

- Simulação de um pedido realizado com sucesso.
- Simulação de diferentes erros durante o processamento.
- Representação das requisições (Request) e respostas (Response).
- Exibição do fluxo de comunicação entre os serviços.
- Mensagens de erro organizadas e amigáveis para o usuário, sem exposição de códigos técnicos.
- Visualização dos detalhes técnicos e dos dados JSON de cada requisição.
- Opção para testar todos os cenários de erro por meio de um checkbox.

## Cenários simulados

O projeto contempla os seguintes cenários:

| Cenário | Código HTTP |
|---|---|
| Pedido realizado com sucesso | 200 |
| Dados inválidos (Bad Request) | 400 |
| Erro no pagamento | 402 |
| Restaurante indisponível | 409 |
| Erro na API de dados | 500 |
| Falha de conexão com o banco de dados | 503 |

## Como executar

Não é necessário instalar dependências ou configurar um servidor.

1. Baixe ou clone este repositório.
2. Abra o arquivo `pedido-ifood.html` em qualquer navegador.
3. Clique em **Fazer teste** para simular um pedido com sucesso.
4. Marque a opção de simulação de erros para testar os demais cenários.

O projeto foi desenvolvido utilizando HTML, CSS e JavaScript, com simulação de requisições HTTP através da API `Response` do JavaScript.

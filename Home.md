# Introdução

***
## Descritivo do problema que o projeto se propõe a resolver
Sistema de controle de pedidos em uma lanchonete de bairro, garantindo que o atendimento aos clientes seja eficiente, com as seguintes funcionalidades:
- O sistema deverá ser de autoatendimento, permitindo ao cliente selecionar itens, finalizar o pedido e realizar pagamento sem precisar interagir com um atendente.
- Pedido
  - Identificação: O cliente pode optar por se identificar via CPF, realizar o cadastro com nome e e-mail ou não se identificar
  - O combo poderá ser escolhido na seguinte sequência: Lanche, acompanhamento e bebida (todos opcionais)
  - Na etapa de seleção deverá ser exibido nome, descrição e preço de cada produto
- Pagamento
  - Opção de pagamento integrada para MVP, QRCode do Mercado Pago.
- Acompanhamento
  - Após pedido finalizado e pagamento confirmado, ele será enviado para preparo na cozinha
  - Monitor para o cliente acompanhar o progresso do pedido com as seguintes etapas: Recebido / Em preparação / Pronto / Finalizado
- Entrega
  - Quando o pedido estiver pronto, o sistema deverá notificar o cliente que ele está pronto para retirada
  - Quando o pedido for retirado, o status deverá ser atualizado para finalizado
- Gerenciar clientes
  - CRUD clientes para campanhas promocionais
- Gerenciar produtos e categorias
  - Categorias necessárias: Lanche, Acompanhamento, Bebida e Sobremesa
- Acompanhamento de pedidos
  - Acompanhar os pedidos em andamento (Estabelecimento) e o tempo de espera

***

## Requisitos técnicos do tech challenge fase 1
**Entregável 1**
- [x] Documento do sistema (DDD) Realização do pedido e pagamento
- [x] Documento do sistema (DDD) Preparação e entrega do pedido

**Entregável 2**
- [x] Uma aplicação para todo o backend (monolito) utilizando arquitetura hexagonal
- [x] APIs
    - [x] Cadastro do Cliente
    - [x] Identificação do Cliente via CPF
    - [x] Criar, editar e remover produto
    - [x] Buscar produtos por categoria
    - [x] Fake checkout, apenas enviar os produtos escolhidos para a fila
    - [x] Listar os pedidos
- [x] Aplicação deverá ser escalável para atender grandes volumes nos horários de pico
- [x] Banco de dados
    - [x] Trabalhar e organizar a fila dos pedidos apenas em banco de dados

**Entregável 3**
- [x] Dockerfile
- [x] docker-compose

## Requisitos técnicos do tech challenge fase 2
**Entregável 1**
- [ ] Checkout Pedido deverá receber os produtos solicitados e retornar a identificação do pedido
- [ ] Consultar statua pagamento do pedido, que informa se o pagamento foi aprovado ou não
- [ ] Webhook para receber a confirmação de pagamento aprovado ou recusado
- [ ] A lista de pedidos deverá retorná-los com duas descrições, ordenados com a seguinte regra:
     - [ ] Pronto > Em preparação > Recebido
     - [ ] Pedidos mais antigos primeiros e mais novos depois
     - [ ] Pedidos com status Finalizado não devem aparecer na lista
- [ ] Visualizar o status do pedido

**Entregável 2**
- [ ] Criar uma arquitetura no Kubernetes - diagrama
- [ ] Com os requisitos funcionais do entregáveis
- [ ] Escalabilidade com aumento e diminuição de Pods conforme demanda
- [ ] Os arquivos manifestos (yaml) precisam estar no Github junto com a nova versão do código

**Entregável 3**
- [ ] Entrega da documentação no ReadMe
- [ ] Desenho da arquitetura com os requisitos do negócios e os requisitos e infraestrutura
- [ ] Collection com todas as APIs desenvolvidas com exemplo de requisição
- [ ] Guia completo com todas as instruções para execução do projeto e a ordem da execução das APIs
- [ ] Link para vídeo demonstrando a arquitetura desenvolvida, postado no Youtube ou Vimeo


## Integrantes

<table> 
<tr>
 
 <td align="center"><a href="https://github.com/tshadz"><img style="border-radius: 50%" src="https://avatars.githubusercontent.com/u/80704054?v=4" width="100px" alt=""/>
 <br />
 <sub><b>Thaís Sombra</b></sub></a> <a href="https://github.com/tshadz">🚀</a></td>

</tr>
  
</table>

***


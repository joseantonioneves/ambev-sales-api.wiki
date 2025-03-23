# Abordagem para implementação
Estratégia para a entrega do solicitado na especificação:

## 4.1. Entidade de Venda (Sale)
### Propriedades:

- Número da venda (SaleNumber)

- Data da venda (SaleDate)

- Cliente (Customer)

- Total da venda (TotalAmount)

- Filial (Branch)

- Lista de produtos (Products)

- Produto (Product)

- Quantidade (Quantity)

- Preço unitário (UnitPrice)

- Desconto (Discount)

- Total do item (ItemTotal)

- Status (Cancelled/Not Cancelled)

## 4.2. Regras de Negócio
### Descontos:

- 4+ itens: 10% de desconto

- 10-20 itens: 20% de desconto

### Limitações:

- Máximo de 20 itens por produto

- Sem desconto para menos de 4 itens

## 4.3. Endpoints da API
- POST /sales: Criar uma nova venda

- GET /sales: Listar todas as vendas (com paginação, filtros e ordenação)

- GET /sales/{id}: Obter detalhes de uma venda específica

- PUT /sales/{id}: Atualizar uma venda

- DELETE /sales/{id}: Cancelar uma venda (marcar como cancelada)

## 4.4. Eventos (Opcional)
- SaleCreated: Quando uma venda é criada

- SaleModified: Quando uma venda é modificada

- SaleCancelled: Quando uma venda é cancelada

- ItemCancelled: Quando um item é cancelado

Implementar esses eventos usando o padrão Mediator e registrar logs no lugar de publicar em um Message Broker.

## 5. Testes
- Testes Unitários: Verificar regras de negócio, handlers e serviços.

- Testes de Integração: Testar a API com o banco de dados.

- Testes Funcionais: Simular fluxos completos de uso.

## 6. Documentação
- README.md: Explica como configurar o projeto, executar os testes e usar a API.

- Swagger/OpenAPI: Documenta os endpoints da API.

# Projeto de Avaliação do Desenvolvedor

`LEIA COM ATENÇÃO`

## Instruções
**O teste abaixo terá até 7 dias corridos para ser entregue a partir da data de recebimento deste manual.**

- O código deve ser versionado em um repositório público do Github e um link deve ser enviado para avaliação após a conclusão
- Carregue este modelo no seu repositório e comece a trabalhar a partir dele
- Leia atentamente as instruções e certifique-se de que todos os requisitos estão sendo atendidos
- O repositório deve fornecer instruções sobre como configurar, executar e testar o projeto
- A documentação e a organização geral também serão levadas em consideração

## Caso de uso
**Você é um desenvolvedor na equipe DeveloperStore. Agora precisamos implementar os protótipos da API.**

À medida que trabalhamos com `DDD`, para referenciar entidades de outros domínios, usamos o padrão `Identidades Externas` com desnormalização de descrições de entidades.

Portanto, você escreverá uma API (CRUD completo) que manipula registros de vendas. A API precisa ser capaz de informar:

* Número de venda
* Data em que a venda foi realizada
* Cliente
* Valor total da venda
* Agência onde foi efetuada a venda
* Produtos
* Quantidades
* Preços unitários
* Descontos
* Valor total de cada item
* Cancelado/Não Cancelado

Não é obrigatório, mas seria um diferencial construir código para publicação de eventos de:
* VendaCriada
* VendaModificado
* VendaCancelada
* ItemCancelado

Se você escrever o código, **não é necessário** realmente publicar em nenhum Message Broker. Você pode registrar uma mensagem no log do aplicativo ou da forma que achar mais conveniente.

### Regras de negócios

* Compras acima de 4 itens idênticos têm 10% de desconto
* Compras entre 10 e 20 itens idênticos têm 20% de desconto
* Não é possível vender mais de 20 itens idênticos
* Compras abaixo de 4 itens não terão desconto

Estas regras de negócios definem níveis e limitações de desconto baseados em quantidade:

1. Níveis de desconto:
   - 4+ itens: 10% de desconto
   - 10-20 itens: 20% de desconto

2. Restrições:
   - Limite máximo: 20 itens por produto
   - Não são permitidos descontos para quantidades abaixo de 4 itens

## Visão geral
Esta seção fornece uma visão geral de alto nível do projeto e das diversas habilidades e competências que ele visa avaliar nos candidatos a desenvolvedores.

Veja [Visão geral](/.doc/overview.md)

## Pilha de tecnologia
Esta seção lista as principais tecnologias usadas no projeto, incluindo os componentes de backend, testes, frontend e banco de dados.

Veja [Tech Stack](/.doc/tech-stack.md)

## Estruturas
Esta seção descreve as estruturas e bibliotecas que são aproveitadas no projeto para melhorar a produtividade e a manutenibilidade do desenvolvimento.

Veja [Frameworks](/.doc/frameworks.md)

<!--
## Estrutura da API
Esta seção inclui links para a documentação detalhada dos diferentes recursos da API:
- [API Geral](./docs/general-api.md)
- [API de produtos](/.doc/products-api.md)
- [API de carrinhos](/.doc/carts-api.md)
- [API de usuários](/.doc/users-api.md)
- [API de autenticação](/.doc/auth-api.md)
-->

## Estrutura do Projeto
Esta seção descreve a estrutura geral e a organização dos arquivos e diretórios do projeto.

Veja [Estrutura do Projeto](/.doc/project-structure.md)
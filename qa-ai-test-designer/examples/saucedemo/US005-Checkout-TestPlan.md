# US005 - Checkout: Overview

## Objetivo

Validar a tela de revisão da compra, garantindo que o usuário consiga visualizar corretamente os produtos, valores e informações antes de concluir o pedido.

## Escopo

- Exibir todos os produtos presentes no carrinho.
- Exibir quantidade e valor unitário de cada produto.
- Calcular subtotal, imposto e valor total.
- Exibir informações de pagamento e entrega.
- Validar ações de Finish, Cancel e Go Back.
- Validar comportamento quando o carrinho é alterado antes da confirmação.

## Persona

Cliente autenticado.

## Pré-condições

- Usuário autenticado.
- Existe pelo menos um produto no carrinho.
- O usuário já informou Nome, Sobrenome e CEP.
- O checkout foi iniciado com sucesso.

## Regras de Negócio

- Todos os produtos adicionados ao carrinho devem ser exibidos.
- Cada produto deve apresentar nome, descrição, quantidade e valor unitário.
- O subtotal deve corresponder à soma dos valores dos produtos.
- O valor total deve ser igual ao subtotal mais o imposto.
- As informações de pagamento e entrega devem ser exibidas antes da confirmação.
- Ao clicar em Finish, o pedido deve ser finalizado.
- Após a confirmação, o carrinho deve ser esvaziado.

## Critérios de Aceitação

- CA01: A tela deve exibir todos os produtos presentes no carrinho.
- CA02: A quantidade apresentada deve corresponder à quantidade adicionada ao carrinho.
- CA03: O subtotal deve ser calculado corretamente.
- CA04: O imposto deve ser calculado corretamente.
- CA05: O valor total deve ser igual à soma do subtotal e do imposto.
- CA06: As informações de pagamento devem ser exibidas.
- CA07: As informações de entrega devem ser exibidas.
- CA08: Ao clicar em Finish, o pedido deve ser concluído com sucesso.
- CA09: Ao clicar em Cancel, o usuário deve retornar à listagem de produtos.
- CA10: Ao clicar em Go Back, o usuário deve retornar à etapa anterior do checkout.

## Massa de Teste

- Carrinho com 1 produto, quantidade 1.
- Carrinho com 2 produtos, quantidades diferentes.
- Carrinho com um produto removido antes da revisão.
- Dados de pagamento e entrega preenchidos.
- Dados de pagamento e entrega alterados antes da confirmação.

## Casos de Teste

### TC01 - Visualizar resumo completo da compra
- Objetivo: validar a exibição completa do resumo antes da confirmação.
- Pré-condições: usuário autenticado, carrinho com produtos, dados de checkout preenchidos.
- Passos:
  1. Acessar a tela Checkout: Overview.
  2. Verificar os produtos exibidos.
  3. Verificar quantidade, valor unitário, subtotal, imposto e valor total.
  4. Verificar as informações de pagamento e entrega.
- Resultado esperado:
  - Todos os produtos do carrinho são exibidos.
  - Quantidade e valores estão corretos.
  - Subtotal, imposto e total são apresentados corretamente.
  - Informações de pagamento e entrega são visualizadas.

### TC02 - Validar cálculo do subtotal
- Objetivo: verificar se o subtotal corresponde à soma dos itens do carrinho.
- Pré-condições: usuário autenticado, carrinho com 2 produtos.
- Passos:
  1. Acessar a tela Checkout: Overview.
  2. Identificar os valores dos produtos exibidos.
  3. Somar os valores manualmente.
- Resultado esperado:
  - O subtotal exibido coincide com a soma dos valores dos produtos.

### TC03 - Validar cálculo do valor total
- Objetivo: verificar se o total é calculado corretamente.
- Pré-condições: usuário autenticado, carrinho com produtos.
- Passos:
  1. Acessar a tela Checkout: Overview.
  2. Identificar subtotal e imposto exibidos.
  3. Comparar o valor total com a soma subtotal + imposto.
- Resultado esperado:
  - O valor total corresponde à soma do subtotal e do imposto.

### TC04 - Finalizar compra com Finish
- Objetivo: validar a conclusão do pedido.
- Pré-condições: usuário autenticado, carrinho com produto, tela Checkout: Overview aberta.
- Passos:
  1. Clicar em Finish.
- Resultado esperado:
  - O pedido é finalizado.
  - O carrinho é esvaziado.
  - O usuário é direcionado para a tela de confirmação da compra.

### TC05 - Cancelar compra com Cancel
- Objetivo: validar o retorno à listagem de produtos.
- Pré-condições: usuário autenticado, carrinho com produto, tela Checkout: Overview aberta.
- Passos:
  1. Clicar em Cancel.
- Resultado esperado:
  - O usuário retorna à listagem de produtos.

### TC06 - Voltar para a etapa anterior com Go Back
- Objetivo: validar o retorno à etapa anterior do checkout.
- Pré-condições: usuário autenticado, carrinho com produto, tela Checkout: Overview aberta.
- Passos:
  1. Clicar em Go Back.
- Resultado esperado:
  - O usuário retorna à etapa anterior do checkout.
  - As informações preenchidas são preservadas.

### TC07 - Alteração do carrinho antes da confirmação
- Objetivo: validar se os valores refletem o estado atual do carrinho.
- Pré-condições: usuário autenticado, carrinho com produto, tela Checkout: Overview aberta.
- Passos:
  1. Remover ou alterar um produto no carrinho.
  2. Retornar à tela de overview.
  3. Verificar os valores exibidos.
- Resultado esperado:
  - Os produtos e valores exibidos correspondem ao conteúdo atual do carrinho.

### TC08 - Cenário de borda com um único produto
- Objetivo: validar o comportamento com o menor volume possível de dados.
- Pré-condições: usuário autenticado, carrinho com um único produto.
- Passos:
  1. Acessar a tela Checkout: Overview.
  2. Verificar a exibição do item e dos valores.
- Resultado esperado:
  - O único produto é exibido corretamente.
  - Subtotal, imposto e total são apresentados sem inconsistências.

## Mapeamento de Cobertura

- CA01: TC01, TC07, TC08
- CA02: TC01, TC07, TC08
- CA03: TC02
- CA04: TC03
- CA05: TC03
- CA06: TC01
- CA07: TC01
- CA08: TC04
- CA09: TC05
- CA10: TC06

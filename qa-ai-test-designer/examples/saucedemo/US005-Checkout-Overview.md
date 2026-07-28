# ID

US005

---

# Título

Checkout: Overview

---

# Objetivo

Como cliente autenticado

Quero visualizar um resumo completo da minha compra antes da confirmação

Para validar os produtos, valores e informações de pagamento antes de finalizar o pedido.

---

# Persona

Cliente autenticado.

---

# Pré-condições

- Usuário autenticado.
- Existe pelo menos um produto no carrinho.
- O usuário já informou Nome, Sobrenome e CEP.
- O checkout foi iniciado com sucesso.

---

# Fluxo Principal

1. O usuário acessa a tela Checkout: Overview.
2. O sistema exibe todos os produtos adicionados ao carrinho.
3. O sistema exibe a quantidade de cada produto.
4. O sistema exibe o preço unitário de cada produto.
5. O sistema calcula o subtotal da compra.
6. O sistema calcula o valor dos impostos.
7. O sistema calcula o valor total da compra.
8. O sistema apresenta as informações de pagamento.
9. O sistema apresenta as informações de entrega.
10. O usuário pode confirmar a compra através do botão Finish.

---

# Fluxos Alternativos

FA01 - Cancelar compra

Quando o usuário clicar em Cancel, o sistema deverá retornar para a lista de produtos.

FA02 - Voltar

Quando o usuário clicar em Go Back, o sistema deverá retornar para a etapa anterior do checkout mantendo todas as informações preenchidas.

FA03 - Carrinho alterado

Caso algum produto tenha sido removido antes da tela de revisão, os valores apresentados deverão refletir o conteúdo atual do carrinho.

---

# Regras de Negócio

RN01

Todos os produtos adicionados ao carrinho deverão ser exibidos.

RN02

Cada produto deverá apresentar:
- Nome
- Descrição
- Quantidade
- Valor Unitário

RN03

O subtotal deverá corresponder à soma do valor de todos os produtos.

RN04

O imposto deverá ser calculado antes do valor total.

RN05

O valor total deverá ser:

Total = Subtotal + Taxa

RN06

As informações de pagamento deverão ser exibidas antes da confirmação da compra.

RN07

As informações de entrega deverão ser exibidas antes da confirmação da compra.

RN08

Ao clicar em Finish, o pedido deverá ser finalizado.

RN09

Após a confirmação da compra, o carrinho deverá ser esvaziado.

---

# Critérios de Aceitação

CA01

A tela deverá exibir todos os produtos presentes no carrinho.

CA02

A quantidade apresentada deverá corresponder à quantidade adicionada ao carrinho.

CA03

O subtotal deverá ser calculado corretamente.

CA04

O imposto deverá ser calculado corretamente.

CA05

O valor total deverá ser igual à soma do subtotal e do imposto.

CA06

As informações de pagamento deverão ser exibidas.

CA07

As informações de entrega deverão ser exibidas.

CA08

Ao clicar em Finish, o pedido deverá ser concluído com sucesso.

CA09

Ao clicar em Cancel, o usuário deverá retornar à listagem de produtos.

CA10

Ao clicar em Go Back, o usuário deverá retornar à etapa anterior do checkout.

---

# Dados necessários

- Produto(s) no carrinho
- Quantidade de cada produto
- Valor unitário
- Subtotal
- Taxa
- Valor total
- Informação de pagamento
- Informação de entrega

---

# Dependências

- US001 - Login
- US002 - Catálogo de Produtos
- US003 - Carrinho
- US004 - Checkout: Your Information

---

# Riscos conhecidos

- Alteração no carrinho após a etapa anterior pode impactar os valores exibidos.
- Cálculo de imposto pode variar conforme regras futuras.

# US003 - Adicionar Produto ao Carrinho

## Informações Gerais

- ID da US: US003
- Épico: Compra de Produtos
- Jornada: Carrinho
- Prioridade: Alta

---

## História de Usuário

**Como** um cliente autenticado

**Quero** adicionar um produto ao carrinho de compras

**Para** concluir a compra posteriormente.

---

## Objetivo

Permitir que o cliente selecione um ou mais produtos e os adicione ao carrinho de compras.

---

## Persona

Cliente autenticado.

---

## Pré-condições

- Usuário autenticado.
- Catálogo de produtos carregado.
- Produto disponível para compra.

---

## Fluxo Principal

1. O usuário acessa a listagem de produtos.
2. O usuário identifica o produto desejado.
3. O usuário clica no botão Add to Cart.
4. O sistema adiciona o produto ao carrinho.
5. O sistema atualiza o contador do carrinho.
6. O botão Add to Cart é alterado para Remove.
7. O usuário poderá acessar o carrinho para revisar os produtos adicionados.

---

## Fluxos Alternativos

### FA001 - Produto já adicionado

Caso o produto já esteja no carrinho, o sistema não deverá adicionar uma nova unidade automaticamente.

### FA002 - Produto indisponível

Caso o produto não esteja disponível para compra, o sistema deverá impedir sua adição ao carrinho e apresentar uma mensagem apropriada.

### FA003 - Sessão expirada

Caso a sessão do usuário expire antes da ação, o sistema deverá solicitar uma nova autenticação.

### FA004 - Falha ao adicionar produto

Caso ocorra uma falha durante a operação, o sistema deverá informar o erro e manter o estado atual do carrinho.

---

## Regras de Negócio

### RN001

Somente usuários autenticados poderão adicionar produtos ao carrinho.

### RN002

Cada clique em Add to Cart deverá adicionar apenas uma unidade do produto.

### RN003

Após a inclusão do produto, o contador do carrinho deverá refletir corretamente a quantidade de itens adicionados.

### RN004

Após adicionar o produto, o botão deverá ser alterado de Add to Cart para Remove.

### RN005

Ao remover o produto, o contador do carrinho deverá ser atualizado.

### RN006

O carrinho deverá manter os produtos adicionados durante a sessão do usuário.

---

## Critérios de Aceitação

### CA001

O sistema deverá adicionar o produto ao carrinho quando o usuário clicar em Add to Cart.

### CA002

Após adicionar um produto, o contador do carrinho deverá ser atualizado.

### CA003

Após adicionar um produto, o botão deverá ser alterado para Remove.

### CA004

Ao remover um produto, ele deverá deixar de aparecer no carrinho.

### CA005

Usuários não autenticados não poderão adicionar produtos ao carrinho.

### CA006

Em caso de falha durante a operação, o sistema deverá apresentar uma mensagem de erro apropriada.

---

## Dados de Teste

- Usuário: standard_user
- Produto: Sauce Labs Bike Light
- Preço: US$ 9.99

---

## Dependências

- US001 - Login
- US002 - Consultar Produtos

---

## Observações

- O contador do carrinho deve refletir a quantidade de produtos adicionados.
- O produto adicionado deve permanecer disponível no carrinho até sua remoção ou conclusão da compra.

---

## cURL

```bash
curl --location 'https://dummyjson.com/carts/add' \
--header 'Content-Type: application/json' \
--data '{
    "userId": 1,
    "products": [
        {
            "id": 1,
            "quantity": 1
        }
    ]
}'
```

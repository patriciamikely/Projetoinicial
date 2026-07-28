# US002 - Consultar Produtos

## Informações Gerais

- ID da US: US002
- Épico: Compra de Produtos
- Jornada: Catálogo
- Prioridade: Alta

---

## História de Usuário

**Como** um cliente autenticado

**Quero** visualizar os produtos disponíveis para compra

**Para** escolher os itens que desejo adicionar ao carrinho.

---

## Objetivo

Permitir que o cliente consulte o catálogo de produtos disponíveis.

---

## Persona

Cliente autenticado.

---

## Pré-condições

- Usuário autenticado.
- Sessão ativa.
- Catálogo disponível.

---

## Fluxo Principal

1. O usuário acessa a página de produtos.
2. O sistema consulta os produtos disponíveis.
3. O sistema exibe a lista de produtos.
4. Cada produto apresenta suas informações.
5. O usuário pode selecionar um produto para visualizar seus detalhes.
6. O usuário pode adicionar um produto ao carrinho.

---

## Fluxos Alternativos

### FA001

Não existem produtos disponíveis.

### FA002

Falha ao carregar o catálogo.

### FA003

Sessão expirada.

---

## Regras de Negócio

### RN001

Somente usuários autenticados poderão visualizar o catálogo.

### RN002

Todo produto deverá possuir:

- Nome
- Descrição
- Preço
- Imagem

### RN003

Os produtos deverão ser apresentados em formato de lista.

### RN004

Cada produto deverá possuir a ação Add to Cart.

---

## Critérios de Aceitação

### CA001

O sistema deverá listar todos os produtos disponíveis.

### CA002

Cada produto deverá apresentar nome, descrição, preço e imagem.

### CA003

Cada produto deverá possuir o botão Add to Cart.

### CA004

Usuários não autenticados não deverão acessar o catálogo.

### CA005

Em caso de falha na consulta dos produtos, o sistema deverá apresentar uma mensagem de erro apropriada.

---

## Dados de Teste

- Usuário: standard_user
- Quantidade esperada de produtos: Conforme retorno da API

---

## Dependências

- US001 - Login

---

## Observações

- A listagem de produtos deve refletir os dados retornados pela API.
- Os preços exibidos devem corresponder aos valores cadastrados.

---

## cURL

### Listar todos os produtos

```bash
curl --location 'https://dummyjson.com/products'
```

### Consultar um produto específico

```bash
curl --location 'https://dummyjson.com/products/1'
```

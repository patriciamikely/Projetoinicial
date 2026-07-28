# CT-US003 — Adicionar Produto ao Carrinho

- Objetivo: Validar que o cliente autenticado consegue adicionar um produto ao carrinho.
- Tipo: Positivo
- Prioridade: Alta
- Pré-condições:
	- Usuário autenticado.
	- Catálogo de produtos carregado.
	- Produto disponível para compra.
- Massa de teste:
	- userId: 1
	- products:
		- id: 1
			quantity: 1

## Endpoint usado
- Método: POST
- URL: https://dummyjson.com/carts/add
- Content-Type: application/json

## Requisição
```json
{
	"userId": 1,
	"products": [
		{
			"id": 1,
			"quantity": 1
		}
	]
}
```

## Casos de teste

### Caso 1 — Positivo: adicionar produto ao carrinho
- Objetivo: Validar adição de produto ao carrinho para cliente autenticado.
- Código HTTP esperado: 200 ou 201, conforme comportamento do endpoint.
- Campos obrigatórios na resposta: id do carrinho, userId, products.
- Campos que não devem ser retornados: senha do usuário.
- Massa de teste:
	- userId: 1
	- products: [{ id: 1, quantity: 1 }]
- Passos:
	1. Enviar requisição POST para o endpoint de carrinho com os dados de teste.
	2. Verificar o status da resposta.
	3. Confirmar que o objeto de carrinho contém `userId` e o produto adicionado.

### Caso 2 — Negativo: usuário não autenticado
- Objetivo: Validar bloqueio de adição ao carrinho sem autenticação.
- Código HTTP esperado: 401 ou outra resposta de erro explícita do endpoint.
- Campos obrigatórios na resposta de erro: mensagem de autenticação ou código de erro.
- Massa de teste:
	- sem token de autenticação
	- userId: 1
	- products: [{ id: 1, quantity: 1 }]
- Passos:
	1. Enviar requisição POST para o endpoint de carrinho sem credenciais de autenticação.
	2. Verificar a resposta de erro.
	3. Confirmar que o carrinho não foi criado e nenhum token de sucesso é retornado.

### Caso 3 — Borda: produto indisponível
- Objetivo: Validar comportamento quando o produto não está disponível para compra.
- Código HTTP esperado: 400 ou outro código de erro claro do endpoint.
- Campos obrigatórios na resposta de erro: mensagem de erro explícita.
- Massa de teste:
	- userId: 1
	- products: [{ id: 9999, quantity: 1 }]
- Passos:
	1. Enviar requisição POST para o endpoint de carrinho com um produto inexistente ou indisponível.
	2. Verificar a resposta de erro.
	3. Confirmar que o produto não é adicionado ao carrinho.

## Resultado esperado geral
- Para adição válida: retorno com carrinho contendo `userId` e o produto adicionado.
- Para usuário não autenticado: mensagem de autenticação de erro e ausência de carrinho criado.
- Para produto indisponível: mensagem de erro de validação e ausência de produto no carrinho.
- Em todos os casos, não deve haver retorno de senha ou dados sensíveis do usuário.

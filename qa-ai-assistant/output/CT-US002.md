# CT-US002 — Consultar Produtos

- Objetivo: Validar que o cliente autenticado consegue consultar o catálogo de produtos disponíveis.
- Tipo: Positivo
- Prioridade: Alta
- Pré-condições:
  - Usuário autenticado.
  - Sessão ativa.
  - Catálogo disponível.
- Massa de teste:
  - token válido de usuário autenticado

## Endpoint usado
- Método: GET
- URL: https://dummyjson.com/products

## Casos de teste

### Caso 1 — Positivo: listar produtos
- Objetivo: Validar a listagem de produtos para cliente autenticado.
- Código HTTP esperado: 200.
- Campos obrigatórios na resposta: products.
- Campos que não devem ser retornados: dados de autenticação ou senha.
- Massa de teste:
  - token válido de usuário autenticado
- Passos:
  1. Enviar requisição GET para o endpoint de produtos.
  2. Verificar o status da resposta.
  3. Confirmar que o campo `products` está presente e é uma lista.

### Caso 2 — Negativo: usuário não autenticado
- Objetivo: Validar bloqueio de acesso para cliente não autenticado.
- Código HTTP esperado: 401 ou outro código de erro explícito do endpoint.
- Campos obrigatórios na resposta de erro: mensagem de autenticação ou código de erro.
- Massa de teste:
  - sem token de autenticação
- Passos:
  1. Enviar requisição GET para o endpoint de produtos sem credenciais.
  2. Verificar a resposta de erro do endpoint.
  3. Confirmar que o campo `products` não está presente.

### Caso 3 — Borda: catálogo vazio
- Objetivo: Validar comportamento quando não existem produtos disponíveis.
- Código HTTP esperado: 200 ou outro código de resposta clara do endpoint.
- Campos obrigatórios na resposta: products.
- Campos que não devem ser retornados: erro de autenticação.
- Massa de teste:
  - token válido de usuário autenticado
  - catálogo vazio
- Passos:
  1. Simular retorno de catálogo vazio no endpoint de produtos.
  2. Verificar a resposta.
  3. Confirmar que `products` está presente como lista vazia.

## Resultado esperado geral
- Para cliente autenticado: retorno HTTP 200 e campo `products` contendo lista de itens.
- Cada produto deve apresentar `id`, `title`, `description`, `price` e, quando aplicável, `thumbnail` ou imagem.
- Para cliente não autenticado: erro de autenticação sem retorno de lista de produtos.
- Para catálogo vazio: lista de produtos vazia com resposta válida do endpoint.

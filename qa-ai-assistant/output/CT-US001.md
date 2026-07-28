# CT-US001 — Autenticação do Usuário

- Objetivo: Validar que o usuário cadastrado é autenticado com credenciais válidas.
- Tipo: Positivo
- Prioridade: Alta
- Pré-condições:
  - Usuário existe e está cadastrado.
  - Endpoint de login disponível.
  - Cliente possui usuário e senha válidos.
- Massa de teste:
  - username: emilys
  - password: emilyspass

## Endpoint usado
- Método: POST
- URL: https://dummyjson.com/auth/login
- Content-Type: application/json

## Requisição
```json
{
  "username": "emilys",
  "password": "emilyspass"
}
```

## Casos de teste

### Caso 1 — Positivo
- Objetivo: Verificar autenticação com credenciais válidas.
- Código HTTP esperado: 200.
- Campos obrigatórios na resposta: accessToken, refreshToken, id, username, email.
- Campos que não devem ser retornados: password.
- Massa de teste:
  - username: emilys
  - password: emilyspass
- Passos:
  1. Enviar a requisição POST para o endpoint de login com usuário e senha válidos.
  2. Verificar a resposta recebida.
  3. Confirmar que a resposta contém tokens e dados do usuário.

### Caso 2 — Negativo: credenciais inválidas
- Objetivo: Validar rejeição de autenticação quando as credenciais são incorretas.
- Código HTTP esperado: 401 ou outra resposta de erro explícita do endpoint.
- Campos obrigatórios na resposta de erro: mensagem de autenticação ou código de erro.
- Massa de teste:
  - username: emilys
  - password: senhaerrada
- Passos:
  1. Enviar a requisição POST para o endpoint de login com senha incorreta.
  2. Verificar a resposta de erro do endpoint.
  3. Confirmar que nenhum token é retornado.

### Caso 3 — Borda: corpo de requisição incompleto
- Objetivo: Validar o comportamento do endpoint quando faltam campos obrigatórios.
- Código HTTP esperado: 400 ou outra resposta de validação explícita do endpoint.
- Campos obrigatórios na resposta de erro: mensagem de validação ou código de erro.
- Massa de teste:
  - username: emilys
  - password: <omisso>
- Passos:
  1. Enviar a requisição POST para o endpoint de login sem o campo password.
  2. Verificar a resposta de validação do endpoint.
  3. Confirmar que nenhum token é retornado e que a mensagem indica campo obrigatório ausente.

## Resultado esperado geral
- Para credenciais válidas: retorno HTTP 200 e resposta com accessToken, refreshToken, id, username e email.
- Para credenciais inválidas: erro de autenticação e ausência de tokens.
- Para corpo incompleto: erro de validação e ausência de tokens.
- Em todos os casos, a senha não deve ser retornada no payload.

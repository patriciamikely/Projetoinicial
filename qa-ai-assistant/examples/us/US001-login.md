# US001 - Autenticação do Usuário

## Informações Gerais

- ID da US: US001
- Épico: Autenticação
- Prioridade: Alta
- Jornada: Login
- API: POST /auth/login

---

## História de Usuário

**Como** um cliente cadastrado

**Quero** realizar autenticação utilizando meu usuário e senha

**Para** acessar as funcionalidades do sistema de forma segura.

---

## Pré-condições

- Usuário previamente cadastrado.
- API disponível.
- Cliente possui usuário e senha válidos.

---

## Fluxo Principal

1. O cliente informa usuário.
2. O cliente informa senha.
3. O sistema valida as credenciais.
4. O sistema autentica o usuário.
5. O sistema retorna um Access Token JWT.
6. O usuário poderá consumir APIs autenticadas.

---

## Fluxos Alternativos

### FA01

Usuário inexistente.

### FA02

Senha incorreta.

### FA03

Usuário bloqueado.

### FA04

Body inválido.

### FA05

Campos obrigatórios não informados.

---

## Regras de Negócio

- RN001: Usuário e senha são obrigatórios.
- RN002: Somente usuários válidos poderão autenticar.
- RN003: Após autenticação deverá ser retornado um Access Token.
- RN004: O Token deverá ser utilizado nas demais APIs protegidas.
- RN005: As credenciais nunca deverão ser retornadas na resposta.

---

## Critérios de Aceitação

- CA001: Quando usuário e senha forem válidos o sistema deverá retornar HTTP 200.
- CA002: O retorno deverá possuir Access Token.
- CA003: Quando usuário ou senha forem inválidos deverá retornar erro de autenticação.
- CA004: Quando o Body for inválido deverá retornar erro apropriado.
- CA005: As credenciais não deverão aparecer na resposta.

---

## Dados de Teste

- username: emilys
- password: emilyspass

---

## cURL

```bash
curl --location 'https://dummyjson.com/auth/login' \
--header 'Content-Type: application/json' \
--data '{
    "username": "emilys",
    "password": "emilyspass"
}'
```

---

## Resposta esperada

```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "id": 1,
    "username": "emilys",
    "email": "emily.johnson@x.dummyjson.com",
    "firstName": "Emily",
    "lastName": "Johnson",
    "gender": "female",
    "image": "https://dummyjson.com/icon/emilys/128"
}
```

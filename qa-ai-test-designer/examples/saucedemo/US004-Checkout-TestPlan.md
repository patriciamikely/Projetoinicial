# US004 - Checkout

## Objetivo

Como cliente autenticado

Quero informar meus dados pessoais

Para concluir a compra.

## Persona

Cliente

## Pré-condições

- Usuário autenticado.
- Existe pelo menos um produto no carrinho.

## Fluxo Principal

1. Abrir a página de checkout.
2. Informar Nome.
3. Informar Sobrenome.
4. Informar CEP.
5. Clicar em Continue.
6. Verificar que o usuário avança para a próxima etapa.

## Fluxos Alternativos

- FA01: Cancelar checkout.
- FA02: Nome vazio.
- FA03: Sobrenome vazio.
- FA04: CEP vazio.
- FA05: CEP inválido.

## Regras de Negócio

- RN01: Nome obrigatório.
- RN02: Sobrenome obrigatório.
- RN03: CEP obrigatório.

## Critérios de Aceitação

- CA01: Todos os campos obrigatórios devem ser preenchidos.
- CA02: Campos inválidos impedem a continuidade e exibem mensagem de erro.
- CA03: Ao clicar em Continue, dados válidos devem ser salvos.
- CA04: Ao cancelar, deve retornar ao carrinho sem perda dos itens.

## Dados necessários

- Nome
- Sobrenome
- CEP

## Riscos conhecidos

- Validação de sobrenome vazio não documentada originalmente.
- Validação de CEP inválido não detalhada.
- Persistência de dados ao clicar em Continue.
- Possível inconsistência ao retornar ao carrinho no cancelamento.

## Casos de Teste Principais

### TC-001 — Checkout válido
- Objetivo: validar o checkout com dados corretos.
- Pré-condições: usuário autenticado e produto no carrinho.
- Passos:
  1. Abrir checkout.
  2. Informar `Nome = Maria`.
  3. Informar `Sobrenome = Silva`.
  4. Informar `CEP = 01001-000`.
  5. Clicar em Continue.
- Resultado esperado:
  - Avançar para a próxima etapa.
  - Dados salvos.
  - Exibir resumo da compra ou confirmação.

### TC-002 — Nome vazio
- Objetivo: validar bloqueio com nome em branco.
- Passos:
  1. Abrir checkout.
  2. Informar `Nome = ""`.
  3. Informar `Sobrenome = Souza`.
  4. Informar `CEP = 01001-000`.
  5. Clicar em Continue.
- Resultado esperado:
  - Mensagem `Nome obrigatório`.
  - Não avançar.
  - Mantém os demais dados.

### TC-003 — Sobrenome vazio
- Objetivo: validar bloqueio com sobrenome em branco.
- Passos:
  1. Abrir checkout.
  2. Informar `Nome = João`.
  3. Informar `Sobrenome = ""`.
  4. Informar `CEP = 01001-000`.
  5. Clicar em Continue.
- Resultado esperado:
  - Mensagem `Sobrenome obrigatório`.
  - Não avançar.
  - Mantém os demais dados.

### TC-004 — CEP vazio
- Objetivo: validar bloqueio com CEP em branco.
- Passos:
  1. Abrir checkout.
  2. Informar `Nome = Ana`.
  3. Informar `Sobrenome = Pereira`.
  4. Informar `CEP = ""`.
  5. Clicar em Continue.
- Resultado esperado:
  - Mensagem `CEP obrigatório`.
  - Não avançar.

### TC-005 — CEP inválido
- Objetivo: validar bloqueio com CEP malformado.
- Passos:
  1. Abrir checkout.
  2. Informar `Nome = Pedro`.
  3. Informar `Sobrenome = Lima`.
  4. Informar `CEP = 123`.
  5. Clicar em Continue.
- Resultado esperado:
  - Mensagem de erro sobre formato inválido de CEP.
  - Não avançar.
  - Permanecer na página de checkout.

### TC-006 — Cancelar checkout
- Objetivo: validar retorno ao carrinho via cancelamento.
- Passos:
  1. Abrir checkout.
  2. Clicar em Cancelar.
- Resultado esperado:
  - Retornar ao carrinho.
  - Manter os itens no carrinho.
  - Dados não salvos não são aplicados.

## Mapeamento de Cobertura

- CA01: coberto por TC-001, TC-002, TC-003, TC-004.
- CA02: coberto por TC-005 (e parcialmente por TC-002/TC-003/TC-004).
- CA03: coberto por TC-001.
- CA04: coberto por TC-006.

## Observações para o testador

- Verificar mensagens específicas de erro para cada campo.
- Confirmar que o cancelamento não remove itens do carrinho.
- Testar tanto campos vazios quanto formato inválido de CEP.
- Garantir que dados válidos são salvos apenas após todos os campos passarem na validação.
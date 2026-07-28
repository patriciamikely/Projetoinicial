# ID

US004

---

# Título

Checkout

---

# Objetivo

Como cliente autenticado

Quero informar meus dados pessoais

Para concluir a compra.

---

# Persona

Cliente

---

# Pré-condições

Usuário autenticado.

Existe pelo menos um produto no carrinho.

---

# Fluxo Principal

1. Abrir a página de checkout.

2. Informar Nome.

3. Informar Sobrenome.

4. Informar CEP.

5. Clicar em Continue.

6. Verificar que o usuário avança para a próxima etapa.

---

# Fluxos Alternativos

FA01

Cancelar checkout.

FA02

Nome vazio.

FA03

Sobrenome vazio.

FA04

CEP vazio.

FA05

CEP inválido.

---

# Regras de Negócio

RN01

Nome obrigatório.

RN02

Sobrenome obrigatório.

RN03

CEP obrigatório.

---

# Critérios de Aceitação

CA01

Todos os campos obrigatórios devem ser preenchidos.

CA02

Campos inválidos impedem a continuidade e exibem mensagem de erro.

CA03

Ao clicar em Continue, dados válidos devem ser salvos.

CA04

Ao cancelar, deve retornar ao carrinho sem perda dos itens.

---

# Dados necessários

Nome

Sobrenome

CEP

---

# Dependências

US003

Carrinho.

---

# Riscos conhecidos

Validação de sobrenome vazio não documentada originalmente.

Validação de CEP inválido não detalhada.

Persistência de dados ao clicar em Continue.

Possível inconsistência ao retornar ao carrinho no cancelamento.
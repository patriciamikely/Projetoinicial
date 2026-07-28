# QA AI Test Designer

Estrutura inicial para organizar histórias de usuário, casos de teste e prompts para geração assistida de cenários de teste.

## Estrutura

- .github/copilot-instructions.md
- templates/
  - historia.template.md
  - caso-teste.template.md
  - checklist-historia.md
- examples/saucedemo/
  - US001-Login.md
  - US002-Catalogo.md
  - US003-Carrinho.md
  - US004-Checkout.md
  - US005-Checkout-Overview.md
- prompts/gerar-casos.prompt.md

## Como usar

1. Preencha uma história no modelo de templates/historia.template.md.
2. Use o prompt em prompts/gerar-casos.prompt.md para gerar casos de teste com ajuda de IA.
3. Consulte os exemplos em examples/saucedemo/ para referência.

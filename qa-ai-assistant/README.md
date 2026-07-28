# QA AI Assistant

Este diretório organiza templates e exemplos para apoiar a criação de histórias de usuário e casos de teste para QA.

## Objetivo do projeto

Criar um assistente para Engenharia de Qualidade capaz de reduzir a manualidade na criação de cenários de teste. O projeto NÃO deve automatizar testes, apenas auxiliar o QA na geração de artefatos.

## Estrutura

- `.github/` - instruções e prompts para Copilot.
- `templates/` - modelos reutilizáveis de histórias e casos de teste.
- `examples/` - exemplos de histórias e requisições API.
  - `us/` - exemplos de histórias de usuário.
  - `api/` - exemplos de requisições HTTP.
- `output/` - artefatos gerados pelo assistente.

## Como usar

1. Utilize os templates em `templates/` para criar novas histórias e casos de teste.
2. Use os exemplos em `examples/us/` e `examples/api/` como referência.
3. Gere arquivos finais em `output/` para compartilhar com o time.

## Prompts

Os prompts em `.github/prompts/` guiam o Copilot nas etapas de análise de histórias, identificação de riscos, validação de critérios, geração de casos de teste, geração de BDD, massa de teste, revisão e cobertura.

## Regras do assistente

- Manter o projeto simples e alinhado ao MVP.
- Reutilizar a estrutura existente.
- Não criar novas pastas sem necessidade.
- Ajudar o QA a gerar artefatos, não executar testes.

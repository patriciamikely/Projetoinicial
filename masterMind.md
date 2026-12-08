# QA AI Assistant

## Objetivo
- Evoluir o projeto para um assistente de Engenharia de Qualidade que ajuda a gerar artefatos de teste.
- Reduzir a manualidade na criação de cenários de teste, sem automatizar a execução de testes.
- Manter o MVP simples, claro e alinhado à estrutura existente.

## Pergunta central
- Como entregar valor ao QA ao gerar histórias de usuário, casos de teste e documentação de forma rápida e reproduzível?

## Escopo
- Reutilizar a estrutura existente em `qa-ai-assistant/`:
  - `.github/`
  - `templates/`
  - `examples/`
  - `README.md`
- Não criar novas pastas desnecessárias.
- Focar na geração de artefatos e no suporte ao fluxo de QA.

## Próximos passos
- Consolidar os exemplos de US em `examples/us/`.
- Mover as rotas HTTP para `examples/api/`.
- Atualizar os templates com formato padrão para história e caso de teste.
- Documentar o uso do assistente no `README.md`.
- Definir prompts de Copilot que guiem o QA na criação dos artefatos.

## Observações
- Priorizar clareza, simplicidade e facilidade de evolução.
- O projeto deve ser um auxiliar de QA, não uma plataforma de execução de testes.

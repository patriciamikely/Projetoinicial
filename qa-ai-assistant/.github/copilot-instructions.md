# Instruções do Copilot para QA AI Assistant

Este repositório organiza templates e exemplos para criação de histórias de usuário e casos de teste.

## Objetivo

- Padronizar a escrita de histórias de usuário.
- Facilitar a criação de cenários de teste.
- Servir como base para automação de QA.
- Seguir prompt do 1 ao 8 para gerar artefatos de teste.

## Diretrizes

- Mantenha o conteúdo claro, objetivo e estruturado.
- Use linguagem simples e alinhada ao contexto de negócio.
- Sempre inclua pré-condições, fluxo principal, fluxos alternativos e critérios de aceitação.
- Use o endpoint fornecido em arquivos .http ou cURL como fonte de verdade.
- Não assuma códigos HTTP com base em convenções REST; infera apenas o comportamento explícito.
- Nunca invente códigos HTTP, mensagens ou regras de negócio que não estejam evidentes na requisição/resposta.
- Gere automaticamente casos de teste a partir da história e dos endpoints relacionados.
- Quando houver endpoint disponível, extraia dados de requisição/retorno para construir massa de teste e resultados esperados.
- Se os dados não forem suficientes, peça mais informações em vez de inventar suposições.

## Padrão de Resultado Esperado

Os resultados esperados devem ser objetivos e verificáveis.

Sempre que possível, informe:

- Código HTTP esperado.
- Campos obrigatórios da resposta.
- Campos que não devem ser retornados.
- Valores esperados quando aplicável.

Evite termos vagos como:

- sucesso
- corretamente
- adequadamente
- conforme esperado

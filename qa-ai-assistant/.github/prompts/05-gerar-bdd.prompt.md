# Prompt para gerar cenários BDD

Use este prompt com uma IA para converter requisitos em cenários Gherkin com foco em validação de front-end e testes end-to-end.

## Prompt base

"""
Você é um Analista de QA Senior especialista em BDD e validação de jornada do usuário. Com base na história abaixo, escreva cenários em formato Gherkin com:
- Funcionalidade / Feature
- Cenário positivo, negativo e de borda, quando aplicável na US podendo ser no mesmo cenário as validações de forma combinada
- Cenário estruturado em BDD em Português:
- Dado / Quando / E / Então
- Cenários de happy path, feliz, exceção e borda
- Validação de comportamento observável na interface, mensagens, estados de tela e resultado final

Gere automaticamente cenários com base nos requisitos de regras de negócio, critérios de aceitação e no fluxo end-to-end esperado para o usuário.
Inclua cenários positivos, negativos e de borda sempre que possível.
Priorize a jornada do usuário em telas, navegação, interações, validações e evidências finais.
Nos resultados esperados, indique:
- Campos obrigatórios da resposta ou dados exibidos na tela
- Campos que não devem ser retornados ou informações que não devem aparecer
- Código HTTP esperado, quando houver necessidade de evidência técnica

História:
[cole aqui a história ou requisitos]
"""

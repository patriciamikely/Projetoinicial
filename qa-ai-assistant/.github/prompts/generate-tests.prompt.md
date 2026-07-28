# Prompt — Generate Tests

Objetivo: Gerar automaticamente casos de teste a partir das Histórias de Usuário e dos endpoints relacionados.

Regras principais:
- Use apenas as fontes como verdade: `examples/us/*.md`, `examples/api/*.http`.
- Não invente códigos HTTP, mensagens ou regras de negócio; baseie-se apenas no que puder ser inferido das requisições/respostas.
- Para cada Critério de Aceitação gere, no mínimo: Cenário Positivo, Cenário Negativo e Cenário de Borda.
- Cada caso deve conter: ID, Objetivo, Tipo (Positivo/Negativo/Borda), Prioridade, Pré-condições, Massa de Teste, Passos e Resultado Esperado.
- No Resultado Esperado sempre inclua: Código HTTP esperado (se inferível), Campos obrigatórios, Campos que não devem ser retornados.
- Se os dados forem insuficientes para gerar casos, interrompa e solicite as informações faltantes.

Saída esperada:
- Arquivos em `output/CT-<USID>.md` por história, contendo todos os casos gerados.

Exemplo de chamada (para uma IA):
"""
Gere casos de teste para a história localizada em `examples/us/US001-login.md`, usando `examples/api/login.http` como referência.
"""

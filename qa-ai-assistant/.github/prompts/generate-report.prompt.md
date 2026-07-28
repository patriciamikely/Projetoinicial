# Prompt — Generate Report

Objetivo: Ler as Histórias (`examples/us/*.md`), os endpoints (`examples/api/*.http`) e os Casos gerados (`output/*.md`) e produzir um relatório executivo HTML autocontido em `report/index.html`.

Regras principais:
- Nunca invente informações; se algo não puder ser calculado escreva: "Não foi possível calcular.".
- Calcule automaticamente: totais de histórias, APIs, casos, critérios; cobertura por história; cobertura geral; pendências.
- Identifique pendências: critérios sem casos, histórias incompletas, APIs sem testes, casos duplicados, casos sem critério.
- Gere um HTML autocontido (CSS e JS embutidos), responsivo, usando layout executivo e gráficos (Chart.js opcional).
- Salve em `report/index.html`. Se a pasta `report` não existir, crie-a.

Saída esperada: `report/index.html` com seções:
- Resumo Executivo
- Cobertura por História (tabela)
- Casos por Categoria (tabela + gráfico)
- Cobertura dos Critérios (tabela detalhada)
- Lista de APIs analisadas
- Indicadores e Score de Qualidade
- Pendências
- Rodapé com data/hora, projeto, versão do relatório e arquivos analisados

Exemplo de chamada (para uma IA):
"""
Gere o relatório `report/index.html` a partir dos arquivos em `examples/us/`, `examples/api/` e `output/`.
"""

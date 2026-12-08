# Prompt — Generate Report

Objetivo: Ler as Histórias (`Padraodeteste.md`) e os Casos gerados (`US226163.md`) e gerar um relatório de cobertura e qualidade do projeto, com foco em validação de front-end e cenários end-to-end.
Regras principais:
- Nunca invente informações; se algo não puder ser calculado escreva: "Não foi possível calcular.".
- Calcule automaticamente: totais de histórias, casos de teste, critérios de aceite, critérios da US, regra de negócio; cobertura por história; cobertura geral; pendências.
- Identifique pendências: critérios sem casos, histórias incompletas, casos duplicados, casos sem critério.
- Considere também a qualidade da cobertura de cenários de front-end e de fluxos end-to-end, incluindo navegação, validações, mensagens, estados de tela e evidências finais.
- Gere um HTML autocontido (CSS e JS embutidos), responsivo, usando layout executivo e gráficos (Chart.js opcional).
- Salve em `report/index.html`. Se a pasta `report` não existir, crie-a.

Saída esperada: `report/index.html` com seções:
- Resumo Executivo
- Cobertura por História (tabela)
- Casos por Categoria (tabela + gráfico)
- Cobertura dos Critérios (tabela detalhada)
- Cobertura de regra de negócio
- Cobertuda de cenários end-to-end de front-end
- Cobertura de critérios de aceite
- Indicadores e Score de Qualidade
- Pendências
- Rodapé com data/hora, projeto, versão do relatório e arquivos analisados

Exemplo de chamada (para uma IA):
"""
Gere o relatório `report/index.html` a partir dos arquivos em `Padraodeteste.md` e `US226163.md`, com atenção especial à cobertura de cenários end-to-end de front-end.
"""

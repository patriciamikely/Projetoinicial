# Padrão de Registro de Conversa

## Objetivo
Salvar o histórico de jornadas e as decisões tomadas durante a construção de cenários de teste em formato Markdown. Este padrão deve ser replicado para outros casos de uso (US) sempre que houver necessidade de documentar o alinhamento, a ordem de cenários e as correções feitas via chat.

## Estrutura sugerida
1. Resumo da solicitação
2. Contexto e objetivo do cenário
3. Regras de ordenação e validação aplicadas
4. Análise de possiveis riscos
5. Análise de possíveis gaps e sugestões de melhorias
6. Mudanças realizadas no artefato de QA
7. Resultados finais e verificação
8. Observações de padrão para futuros cenários

## Exemplo de uso
- Caso: `US226163`
- Arquivo QA: `qa-ai-assistant/output/CT-US226163.md`
- Regras aplicadas:
   - Primeiro os cenários da jornada Móvel e depois os da jornada Fixa em caso de sinergia com as jornadas.
   - Entre os cenários Desktop sendo da jornada móvel, Prospect vem antes de Base.
   - Entre os cenários Desktop sendo da jornada Fixa, existe somente Prospect
   - Todos os cenários APP devem ser escritos por último, independentemente de serem Prospect ou Base.
  - Numerar os casos de teste em sequência crescente (1, 2, 3, ...).

## Registro da conversa
- Ajustei a ordem dos casos no arquivo para manter a sequência correta.
- Corrigi a posição do `Caso de Teste 2` e `Caso de Teste 3` para seguir a regra solicitada de 1, 2, 3...
- Verifiquei que os cinco casos de teste agora aparecem como:
  1. `Móvel Prospect via Desktop`
  2. `Móvel Base via Desktop`
  3. `Fixa Prospect via Desktop`
  4. `Móvel Prospect via APP`
  5. `Fixa Prospect via APP`
- O arquivo foi salvo como referência e padrão para novos cenários.

## Como usar este padrão
1. Criar um arquivo Markdown em `docs/` com o nome do caso ou da US.
2. Incluir o objetivo, regras de ordenação, mudanças e resultados.
3. Referenciar o artefato QA alterado.
4. Manter o histórico de conversa curto, claro e orientado ao que foi validado.
5. Manter a ordem dos cenários. 
6. Manter os cenários end to end step by step.

## Observação
Este arquivo deve ser usado como modelo para registrar futuras conversas de ajuste de artefatos QA no repositório.

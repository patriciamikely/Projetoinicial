# CT — Status da Chamada e Classificação da Tabulação

## Objetivo
Validar em um único cenário a exibição, o estado inicial e a dependência do campo `Status da chamada`, a filtragem dos motivos conforme o status, a aplicação exclusiva ao meio de contato `Telefone` e a preservação do fluxo de tabulação existente.

## Critérios de Aceitação
1. **CA01 — Exibição do campo Status da chamada:** durante uma tabulação com meio de contato `Telefone`, o Solar deve apresentar o campo `Status da chamada` com as opções `Atendida` e `Não Atendida`.
2. **CA02 — Estado inicial:** ao iniciar uma tabulação por telefone, o campo `Status da chamada` deve estar em branco, sem valor previamente selecionado.
3. **CA03 — Motivos para chamada Atendida:** ao selecionar `Atendida`, o campo `Motivo` deve apresentar somente os motivos/submotivos parametrizados para chamadas atendidas, sem opções classificadas como `Não Atendida`.
4. **CA04 — Motivos para chamada Não Atendida:** ao selecionar `Não Atendida`, o campo `Motivo` deve apresentar somente os motivos/submotivos parametrizados para chamadas não atendidas, sem opções classificadas como `Atendida`.
5. **CA05 — Dependência entre Status da chamada e Motivo:** os valores de `Motivo` devem ser filtrados pelo status selecionado, sem permitir a associação de um motivo classificado para o status oposto.
6. **CA06 — Alteração do Status após seleção do Motivo:** ao alterar o status, o Solar deve limpar o motivo anteriormente selecionado e apresentar somente os motivos do novo status, tanto na mudança de `Atendida` para `Não Atendida` quanto na mudança inversa.
7. **CA07 — Aplicação para meio de contato Telefone:** para meios de contato diferentes de `Telefone`, a classificação desta US pelo campo `Status da chamada` não deve ser aplicada.
8. **CA08 — Classificação das tabulações:** os valores de tabulação devem respeitar a classificação de chamadas atendidas e não atendidas definida na parametrização da solução.
9. **CA09 — Preservação do fluxo existente:** a nova classificação deve segregar os motivos sem alterar o fluxo de tabulação já existente.
10. **CA10 — Aplicação exclusiva para meio de contato Telefone:** as regras desta US, incluindo o campo `Status da chamada` e seus motivos, devem ser aplicadas quando o meio de contato selecionado for `Telefone`.
11. **Regra complementar informada:** ao concluir no Nice um atendimento originado de uma discagem manual em andamento, as datas e horas de início e fim devem ser enviadas ao Solar pelo IDMC e salvas no registro do atendimento.

### Opções informadas para chamadas Não Atendidas
Para o motivo `IMPEDIMENTOS DE TELEFONIA`, validar os seguintes submotivos:
- `CAIXA POSTAL - SECRETÁRIA ELETRÔNICA - FAX`
- `TELEFONE - TELEFONE INEXISTENTE - PÚBLICO`
- `TELEFONE NÃO ATENDE`
- `TELEFONE LINHA MUDA - OCUPADO`
- `TELEFONE NAO CORRESPONDE AO TITULAR`
- `LIGAÇÃO NÃO COMPLETA`
- `QUEDA DE LIGAÇÃO`
- `TELEFONE BLOQUEADO LEI NÃO ME PERTURBE`

Também foi informada a opção `Telefone Incorreto`; a associação dela a um motivo deve ser confirmada antes da execução.

## Caso de Teste 1 — Tabulação por telefone com classificação do status

- ID: `CT-Atendimento-Chamada-Manual-01`
- Objetivo: Validar as regras de status e motivos, os fluxos de tabulação por telefone e por outro meio de contato e o registro complementar de datas e horas da chamada manual.
- Tipo: Funcional / Regressão
- Prioridade: Alta
- Pré-condições:
  - Ambiente de teste com acesso ao Solar e ao Nice.
  - Integração Nice–IDMC–Solar disponível para validar a regra complementar.
  - Usuário `AACE PME OPERACIONAL BSIM` com o kit de permissão `OPERACIONAL BSIM`.
  - Uma tabulação disponível para meio de contato `Telefone` e outra para um meio diferente de `Telefone`.
- Massa de Teste:
  - Lista oficial de motivos/submotivos classificados como `Atendida`.
  - Lista oficial de motivos/submotivos classificados como `Não Atendida`, incluindo o motivo-pai de `Telefone Incorreto`.
  - Uma chamada manual que possa ser concluída e cujo registro possa ser consultado no Solar.

### Passos
1. [Ação] Acessar o Solar com o usuário `AACE PME OPERACIONAL BSIM`, utilizando o kit de permissão `OPERACIONAL BSIM`, e iniciar uma tabulação cujo meio de contato seja `Telefone`.
   [Resultado] A tabulação é iniciada e o campo `Status da chamada` é apresentado com as opções `Atendida` e `Não Atendida`, sem valor inicialmente selecionado.
2. [Ação] Selecionar `Atendida` no campo `Status da chamada` e consultar os valores disponíveis no campo `Motivo`.
   [Resultado] São apresentados somente os motivos/submotivos classificados como `Atendida` na parametrização aprovada; nenhuma opção classificada como `Não Atendida` é apresentada.
3. [Ação] Selecionar um motivo classificado como `Atendida` e, em seguida, alterar o status para `Não Atendida`.
   [Resultado] O Solar limpa o motivo selecionado anteriormente e atualiza a lista para apresentar somente motivos/submotivos classificados como `Não Atendida`.
4. [Ação] Validar no campo `Motivo` cada submotivo informado para chamadas não atendidas, incluindo `Telefone Incorreto`, conforme a associação confirmada na parametrização.
   [Resultado] Cada opção está disponível somente para o status ao qual está classificada; não é possível associar um motivo de chamada `Atendida` ao status `Não Atendida`.
5. [Ação] Selecionar um motivo classificado como `Não Atendida` e alterar o status para `Atendida`.
   [Resultado] O Solar limpa o motivo selecionado anteriormente e apresenta somente motivos/submotivos classificados como `Atendida`; não é possível associar um motivo de chamada `Não Atendida` a esse status.
6. [Ação] Salvar a tabulação e consultar os dados registrados.
   [Resultado] O status e o motivo salvos correspondem às opções selecionadas e à classificação definida na parametrização.
7. [Ação] Iniciar uma tabulação com meio de contato diferente de `Telefone` e observar os campos e o fluxo disponíveis.
   [Resultado] As regras desta US para `Status da chamada` não são aplicadas e o fluxo existente de tabulação é mantido.
8. [Ação] No Nice, iniciar uma chamada por discagem manual, concluir o atendimento e consultar no Solar o registro após o envio dos dados pelo IDMC.
   [Resultado] As datas e horas de início e fim enviadas pelo Nice são salvas corretamente no registro do atendimento no Solar.

## Dados necessários para execução
- A matriz oficial de motivos/submotivos para chamadas `Atendidas` e `Não Atendidas`, incluindo a classificação usada para validar CA03, CA04 e CA08.
- A confirmação do motivo-pai de `Telefone Incorreto` e se essa opção é um submotivo de `IMPEDIMENTOS DE TELEFONIA` ou de outro motivo.
- Massa e acesso para criar, salvar e consultar tabulações nos meios `Telefone` e não `Telefone`.
- Para a regra complementar: uma chamada manual de teste e acesso aos dados enviados pelo Nice/IDMC para comparação com o registro no Solar.

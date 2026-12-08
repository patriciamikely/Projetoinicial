# Prompt — Generate Tests

Objetivo: Gerar automaticamente casos de teste a partir das Histórias de Usuário e dos endpoints relacionados, com foco em validação de front-end e cenários end-to-end.

Regras principais:
- Use apenas as fontes como verdade: `Padraodeteste.md`, `US226163.md`.
- Não invente mensagens ou regras de negócio; baseie-se apenas no que puder ser inferido das respostas.
- Para cada Critério de Aceitação gere, no mínimo: Cenário Positivo, Cenário Negativo e Cenário de Borda, quando necessário vamos passar a quantidade de cenários/casos de testes que precisam ter, use esses usuários como padrão na escrita dos cenários: Digital PME Evolutivas Solar, SF_COM_PAP Evolutivas Solar, TOP PME Evolutivas Solar, AACE PME Evolutivas Solar, SF_COM_LOJAS Evolutivas Solar, APP TOP PME Evolutivas Solar, a não ser que eu te fale de forma específica qual usuário será necessário utilizar para testar. 
- Cada caso deve conter: ID, Objetivo, Tipo (Positivo/Negativo/Borda), Prioridade, Pré-condições, Massa de Teste, Passos e Resultado Esperado.
- Sempre que possível, informe no Resultado Esperado: quando houver evidência, campos obrigatórios ou dados esperados na interface, e informações que não devem aparecer.
- Ao gerar teste manual, use o padrão do `Padraodeteste.md` com:
  - Cabeçalho `unique_id	type	name	step_type step_description test_type	product_areas	covered_content	designer	description	estimated_duration	owner	phase	user_tags`
  - `test_manual` para a linha do caso
  - `step` para os passos, com `Validation`
  - `test_type` como `end to end` ai finalizar o cenário, e se for necessário, gerar o próximo cenário, e assim por diante.
  - `step_description` contendo `[Ação] ...` e `[Resultado] ...`
- Estruture os passos como uma jornada end-to-end: acesso, autenticação, navegação, preenchimento de informações, validações, confirmação e verificação final.
- Se os dados forem insuficientes para gerar casos, interrompa e solicite as informações faltantes.

Saída esperada:
- Arquivos em `output/CT-<USID>.md` por história, contendo todos os casos gerados.

Exemplo de chamada (para uma IA):
"""
Gere casos de teste para a história localizada em `Padraodeteste.md`, usando `US226163.md` como referência, com foco em validação end-to-end de front-end.
"""

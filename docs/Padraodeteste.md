unique_id	type	name	step_type	step_description	test_type	product_areas	covered_content	designer	description	estimated_duration	owner	phase	user_tags
1	test_manual	UST_229998_CT01_PME_Móvel_Base_Perfil_AACE PME_Claro Pós Incremento Novo_RPA - TESTE WEB			End to End
2	step		Validation	"1. [Ação] Realizar o login com o usuário Partial, link https://cec-claro--partial.my.salesforce.com.
[Resultado Esperado]   Apresenta a tela do solar"	
3	step		Validation	"2. [Ação] Buscar o usuário AACE PME e validar que está com os KITS DE PERMISSÕES SF_PSG_SOLAR_AACE_PME
PERMISSIONS ATRIBUIDAS:
SF_PME_StartJourneyLandline
SF_PS_JourneyRefactoring
SF_PS_KB_CommunityAlert
Mascaramento_Campos_Originais_Massivo
SF_PS_PF_SALES_OM
SF_PS_PF_SALES_OM_RESIDENTIAL
SF_PS_PME_AssetizerMobile
SF_PS_PME_BiometryUpdateChannelInfo
SF_PS_PME_BiometryUpdateDeliveryInfo
SF_PS_PME_CROSS_PORTABILITY
SF_PS_PME_DigitalBilling
SF_PS_PME_ESIM
SF_PS_PME_GLeadsSalesRep
SF_PS_PME_IntencaoAgendamento
SF_PS_PME_LWC_MobileJourney
SF_PS_PME_LWC_MobileJourneyBase
SF_PS_SALES_BIOMETRY
SOLAR_PME_Btns
SOLAR_PME_Termos
SolarCross_RenewPermission
SolarCross_StartJourneyPME
SolarRGC_OptInOutAtendimento
SolarRGC_OptInOutVendas
Solar_Cross_IncrementAndRenewPermission
Solar_PME_M2M
Solar_PME_UnifiedCatalogs
OmniStudioExecution
KB_View - REALIZE LOGIN COM O USUÁRIO
[Resultado] apresenta a tela de Busca de CNPJ"""	
4	step		Validation	"3. [Ação] Realizar a busca com um CNPJ Base e clique em buscar.
[Resultado Esperado] CNPJ validado, será exibida."	
5	step		Validation	"4. [Ação] Clicar na razão social
[Resultado Esperado]  apresenta a tela V360."	
6	step		Validation	"5. [Ação] Clicar na Jornada PME Movel  Incremento 
[Resultado Esperado]  apresenta a tela inicial."	
7	step		Validation	"6. [Ação] Usuário preenche campos obrigatórios
[Resultado Esperado]  Os campos obrigatórios deveram permutar de vermelho para azul "	
8	step		Validation	"7. [Ação] Analise de credito 
[Resultado Esperado]   analise aprovada com sucesso"	
9	step		Validation	"8. [Ação] Protocolo - Marcar a Forma de envio ""E-mail"" ou ""SMS""
 [Resultado Esperado]  Marcar a opção ""e-mail"" -  Apresenta botão ""Gerar Protocolo"""	
10	step		Validation	"9. [Ação] Clicar no botão ""Gerar Protocolo"" 
[Resultado Esperado]  Apresenta o Protocolo gerado e apresenta o botão ""Enviar"""	
11	step		Validation	10. [Ação] Validação: O Protocolo deve ser gerado automaticamente com uma sequência numérica contendo o ano em sua composição seguindo o padrão da Anatel ex: 2026XXX  - Deve ser obrigatório a definição de um contato para receber o protocolo e de pelo menos uma forma de envio (SMS e/ou E-mail).	
12	step		Validation	"11. [Ação] Clicar no botão ""Enviar""
[Resultado Esperado]  apresenta mensagem - "" Protocolo enviado com sucesso "" e libera em tela o Botão Avançar."	
13	step		Validation	"12.  [Ação] Clicar no botão Avançar
[Resultado Esperado]  deverá avançar na jornada para a tela Carrinho."	
14	step		Validation	"13. [Ação] Na tela Carrinho apresenta Móvel e Aparelhos
[Resultado Esperado] Validar que a tela com as opções seja exibida."	
15	step		Validation	"14. [Ação] Selecionar o ""Móvel""
[Resultado Esperado]  Apresenta os planos Claro Pós, Plano Claro Internet, Plano Claro Total Compartilhado e M2M"	
16	step		Validation	"15. [Ação] Clicar em adicionar no plano Claro Pós.
[Resultado Esperado]  Apresenta o modal tipo de solicitação, novo apresenta selecionado"	
17	step		Validation	"16. [Ação] Faça a seleção de Incremento Novo, Regional SPC, UF SP,  Cidade São Paulo (Se já tiver esse campo) e DDD 11, quantidade de linhas (1)

[Resultado Esperado] apresenta as franquias."	
18	step		Validation	"17. [Ação] Selecione a franquia 25GB
[Resultado Esperado] Clique em avançar"	
19	step		Validation	"18. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Serviços Adicionais"	
20	step		Validation	"19. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Bônus, clique em avançar apresenta tela de SIMCARD, clique em adicionar ""Mensagem de sucesso."	
21	step		Validation	"20. [Ação] Na aba do ""CARRINHO"" deve ser apresentada as informações conforme a contratação realizada, clique em avançar para a tela de benefícios.
[Resultado] Informações validadas "	
22	step		Validation	"21. [Ação] Na tela de Benefícios apresenta a mensagem de sem promoção, na seção do Carrinho apresentam informações para cada grupo e contratação realizada do pedido, valide que está de acordo com a contratação na prateleira! Clique em avançar.
[Resultado] Apresenta a tela de oportunidade"	
23	step		Validation	"22. [Ação] Apresenta Tela de Oportunidade - Garantir que apresente os botões ""Cancelar simulação"" e ""Criar Pedido"",  tenha as informações: Razão Social, CNPJ, Nome do vendedor, Território, Perfil, Tempo médio, Classificação, Data de criação, Fase, Esteira com as etapas da simulação e alçadas, tipo de pedido e histórico das etapas.
[Resultado] Informações validadas"	
24	step		Validation	"23. [Ação] Na aba ""Carrinho"" da tela Oportunidade, valide que as informações estão de acordo com a prateleira.

[Resultado] Franquia e valores validados"	
25	step		Validation	"24. [Ação] Clique em ""Criar Pedido"".
[Resultado Esperado] Será direcionado para a Tela de Dados da Empresa. "	
26	step		Validation	"25. [Ação] Preencher o campo CEP, os demais dados do endereço, CNAE e porte da empresa 
[Resultado] Campos permetuam de vermelho para azul"	
27	step		Validation	"26. [Ação] Peencher os campos Contatos Administrador. CPF, Nome, Sobrenome e e-mail! Flegar o “Representante Legal”, preencher cargo e o responsável pelo pagamento, clique em salvar.
[Resultado] Deve habilitar o botão ""avançar"", clique no botão Avançar"	
28	step		Validation	"27. [Ação] Na tela ""Método de Pagamento"" apresentam os campos a serem preenchidos referente a compra e entrega e os valores que foram contratados de acordo com o carrinho
[Resultado] Clique em avançar"	
29	step		Validation	"28. [Ação] Apresenta Forma de envio da fatura selecione e-mail! Selecione o contato, linhas ban, clique em adicionar, forma de pagamento à vista e dados para entrega > clique em adicionar.
[Resultado]  Clique em avançar para a tela de resumo "	
30	step		Validation	"29. [Ação] Na tela de Resumo do Pedido validar que são apresentadas as informações: Dados iniciais, Dados da Empresa, Dados do representante Legal, Endereço, Endereço de instalação, Produtos, Valores, Bônus, Método de pagamento, forma do envio da fatura. Botões: Voltar e Enviar Pedido. 
[Resultado] A jornada avança para a tela do Pedido com detalhes e o númerdo do pedido criado."	
31	step		Validation	"30. [Ação] Na tela de detalhes do pedido, atualize a página e em ""Detalhes"" realize as validações: valide que as informações dos campos ""status"" e ""sub-status"" representam corretamente a tela da jornada que o pedido se encontra. VALIDAR número do PROTOCOLO e NUMERO DO PEDIDO.
"	
32	step		Validation	"31. [Ação] Adicione 3 documentos obrigatórios em formato PDF e tipifografar com Contrato Social, Documento com foto e CNPJ.
[Resultado Esperado]  Documentos anexado e tipografados com sucesso."	
33	step		Validation	"32. [Ação] Após o vendedor enviar o contrato TCPJ, atualize a página e valide que apresenta o botão ""REENVIAR"" (ele não deve permitir alterar o e-mail do representante legal)
No termo de contratação TCPJ enviado para o e-mail deve apresentar as informações da venda, franquias, bônus e informações da contratação corretamente conforme realizado durante a jornada.
[Resultado Esperado]  Docusign deverá devolver os contratos assinados eletronicamente e direcionar para validação Backoffice"	
34	step		Validation	"33. [Ação] Selecione o botão ""validação Backoffice"" 
[Resultado Esperado]  Ser direcionado para a tela de Validação Backoffice - apresenta o status ""Pré-análise da documentação""."	
35	step		Validation	"34. [Ação]  Validar que o botão ""Aprovar"" está sendo apresentado e clicar em aprovar! 
[Resultado Esperado]  Pedido Aprovado, mensagem ""Sucesso! Documentação aprovada com sucesso."", valide status ""Documentação Aprovada"" e substatus ""Em Análise de crédito""."	
36	step		Validation	"35. [Ação] Na tela ""Pagamento aprovado"" o pedido é submetido para input. PEDIDO DEVERÁ SER ENVIADO AO RPA - IMPORTANTE: No RPA esse teste solicita a validação do Canal, Segmento e login - Ao realizar o teste com o Usuário AACE PME ele deve ser identificado no robô com o perfil RPACPC01

A definição de qual usuário o RPA vai usar para login no CPC deve seguir de acordo com o exemplo abaixo:

PERFIL DO CRIADOR DO PEDIDO: AACE PME   
Parâmetro (getParameter): PME_CORPPME_AACE   
LOGIN ROBÔ: RPACPC01

[Resultado Esperado]  Este caso de teste encerra-se aqui"	
37	test_manual	UST_229998_CT02_PME_Móvel_Base_Perfil_APP_TOP_PME_Claro Pós Incremento_Novo_RPA - TESTE APP			End to End
38	step		Validation	"1. [Ação] Realizar o login com o usuário Partial, link https://cec-claro--partial.my.salesforce.com.
[Resultado Esperado]   Apresenta a tela do solar"	
39	step		Validation	"2. [Ação] Buscar o usuário APP TOP PME TESTE APP e validar que está com os KITS DE PERMISSÕES SF_PSG_SOLAR_TOP_PME
PERMISSIONS ATRIBUIDAS:
Mascaramento_Campos_PME
SF_PME_StartJourneyLandline
SF_PS_JourneyRefactoring
SF_PS_KB_CommunityAlert
Mascaramento_Campos_Originais_Massivo
SF_PS_PF_SALES_OM
SF_PS_PF_SALES_OM_RESIDENTIAL
SF_PS_PME_AssetizerMobile
SF_PS_PME_BiometryUpdateChannelInfo
SF_PS_PME_BiometryUpdateDeliveryInfo
SF_PS_PME_CROSS_PORTABILITY
SF_PS_PME_DigitalBilling
SF_PS_PME_ESIM
SF_PS_PME_GLeadsSalesRep
SF_PS_PME_IntencaoAgendamento
SF_PS_PME_LWC_MobileJourney
SF_PS_PME_LWC_MobileJourneyBase
SF_PS_SALES_BIOMETRY
SOLAR_PME_Btns
SOLAR_PME_Termos
SolarCross_RenewPermission
SolarCross_StartJourneyPME
SolarRGC_OptInOutVendas
Solar_Cross_IncrementAndRenewPermission
Solar_PME_M2M
Solar_PME_UnifiedCatalogs
OmniStudioExecution
KB_View  - REALIZE LOGIN COM O USUÁRIO
[Resultado] apresenta a tela de Busca de CNPJ"""	
40	step		Validation	"3. [Ação] Realizar a busca com um CNPJ Base e clique em buscar.
[Resultado Esperado] CNPJ validado, será exibida."	
41	step		Validation	"4. [Ação] Clicar na razão social
[Resultado Esperado]  apresenta a tela V360."	
42	step		Validation	"5. [Ação] Clicar na Jornada PME Movel  Incremento 
[Resultado Esperado]  apresenta a tela inicial."	
43	step		Validation	"6. [Ação] Usuário preenche campos obrigatórios
[Resultado Esperado]  Os campos obrigatórios deveram permutar de vermelho para azul "	
44	step		Validation	"7. [Ação] Analise de credito 
[Resultado Esperado]   analise aprovada com sucesso"	
45	step		Validation	"8. [Ação] Protocolo - Marcar a Forma de envio ""E-mail"" ou ""SMS""
 [Resultado Esperado]  Marcar a opção ""e-mail"" -  Apresenta botão ""Gerar Protocolo"""	
46	step		Validation	"9. [Ação] Clicar no botão ""Gerar Protocolo"" 
[Resultado Esperado]  Apresenta o Protocolo gerado e apresenta o botão ""Enviar"""	
47	step		Validation	10. [Ação] Validação: O Protocolo deve ser gerado automaticamente com uma sequência numérica contendo o ano em sua composição seguindo o padrão da Anatel ex: 2026XXX  - Deve ser obrigatório a definição de um contato para receber o protocolo e de pelo menos uma forma de envio (SMS e/ou E-mail).	
48	step		Validation	"11. [Ação] Clicar no botão ""Enviar""
[Resultado Esperado]  apresenta mensagem - "" Protocolo enviado com sucesso "" e libera em tela o Botão Avançar."	
49	step		Validation	"12.  [Ação] Clicar no botão Avançar
[Resultado Esperado]  deverá avançar na jornada para a tela Carrinho."	
50	step		Validation	"13. [Ação] Na tela Carrinho apresenta Móvel e Aparelhos
[Resultado Esperado] Validar que a tela com as opções seja exibida."	
51	step		Validation	"14. [Ação] Selecionar o ""Móvel""
[Resultado Esperado]  Apresenta os planos Claro Pós, Plano Claro Internet, Plano Claro Total Compartilhado e M2M"	
52	step		Validation	"15. [Ação] Clicar em adicionar no plano Claro Pós.
[Resultado Esperado]  Apresenta o modal tipo de solicitação, novo apresenta selecionado"	
53	step		Validation	"16. [Ação] Faça a seleção de Incremento Novo, Regional SPC, UF SP,  Cidade São Paulo (Se já tiver esse campo) e DDD 11, quantidade de linhas (1)

[Resultado Esperado] apresenta as franquias."	
54	step		Validation	"17. [Ação] Selecione a franquia 25GB
[Resultado Esperado] Clique em avançar"	
55	step		Validation	"18. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Serviços Adicionais"	
56	step		Validation	"19. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Bônus, clique em avançar apresenta tela de SIMCARD, clique em adicionar ""Mensagem de sucesso."	
57	step		Validation	"20. [Ação] Na aba do ""CARRINHO"" deve ser apresentada as informações conforme a contratação realizada, clique em avançar para a tela de benefícios.
[Resultado] Informações validadas "	
58	step		Validation	"21. [Ação] Na tela de Benefícios apresenta a mensagem de sem promoção, na seção do Carrinho apresentam informações para cada grupo e contratação realizada do pedido, valide que está de acordo com a contratação na prateleira! Clique em avançar.
[Resultado] Apresenta a tela de oportunidade"	
59	step		Validation	"22. [Ação] Apresenta Tela de Oportunidade - Garantir que apresente os botões ""Cancelar simulação"" e ""Criar Pedido"",  tenha as informações: Razão Social, CNPJ, Nome do vendedor, Território, Perfil, Tempo médio, Classificação, Data de criação, Fase, Esteira com as etapas da simulação e alçadas, tipo de pedido e histórico das etapas.
[Resultado] Informações validadas"	
60	step		Validation	"23. [Ação] Na aba ""Carrinho"" da tela Oportunidade, valide que as informações estão de acordo com a prateleira.

[Resultado] Franquia e valores validados"	
61	step		Validation	"24. [Ação] Clique em ""Criar Pedido"".
[Resultado Esperado] Será direcionado para a Tela de Dados da Empresa. "	
62	step		Validation	"25. [Ação] Preencher o campo CEP, os demais dados do endereço, CNAE e porte da empresa 
[Resultado] Campos permetuam de vermelho para azul"	
63	step		Validation	"26. [Ação] Peencher os campos Contatos Administrador. CPF, Nome, Sobrenome e e-mail! Flegar o “Representante Legal”, preencher cargo e o responsável pelo pagamento, clique em salvar.
[Resultado] Deve habilitar o botão ""avançar"", clique no botão Avançar"	
64	step		Validation	"27. [Ação] Na tela ""Método de Pagamento"" apresentam os campos a serem preenchidos referente a compra e entrega e os valores que foram contratados de acordo com o carrinho
[Resultado] Clique em avançar"	
65	step		Validation	"28. [Ação] Apresenta Forma de envio da fatura selecione e-mail! Selecione o contato, linhas ban, clique em adicionar, forma de pagamento à vista e dados para entrega > clique em adicionar.
[Resultado]  Clique em avançar para a tela de resumo "	
66	step		Validation	"29. [Ação] Na tela de Resumo do Pedido validar que são apresentadas as informações: Dados iniciais, Dados da Empresa, Dados do representante Legal, Endereço, Endereço de instalação, Produtos, Valores, Bônus, Método de pagamento, forma do envio da fatura. Botões: Voltar e Enviar Pedido. 
[Resultado] A jornada avança para a tela do Pedido com detalhes e o númerdo do pedido criado."	
67	step		Validation	"30. [Ação] Na tela de detalhes do pedido, atualize a página e em ""Detalhes"" realize as validações: valide que as informações dos campos ""status"" e ""sub-status"" representam corretamente a tela da jornada que o pedido se encontra. VALIDAR número do PROTOCOLO e NUMERO DO PEDIDO.
"	
68	step		Validation	"31. [Ação] Adicione 3 documentos obrigatórios em formato PDF e tipifografar com Contrato Social, Documento com foto e CNPJ.
[Resultado Esperado]  Documentos anexado e tipografados com sucesso."	
69	step		Validation	"32. [Ação] Após o vendedor enviar o contrato TCPJ, atualize a página e valide que apresenta o botão ""REENVIAR"" (ele não deve permitir alterar o e-mail do representante legal)
No termo de contratação TCPJ enviado para o e-mail deve apresentar as informações da venda, franquias, bônus e informações da contratação corretamente conforme realizado durante a jornada.
[Resultado Esperado]  Docusign deverá devolver os contratos assinados eletronicamente e direcionar para validação Backoffice"	
70	step		Validation	"33. [Ação] Selecione o botão ""validação Backoffice"" 
[Resultado Esperado]  Ser direcionado para a tela de Validação Backoffice - apresenta o status ""Pré-análise da documentação""."	
71	step		Validation	"34. [Ação]  Validar que o botão ""Aprovar"" está sendo apresentado e clicar em aprovar! 
[Resultado Esperado]  Pedido Aprovado, mensagem ""Sucesso! Documentação aprovada com sucesso."", valide status ""Documentação Aprovada"" e substatus ""Em Análise de crédito""."	
72	step		Validation	"35. [Ação] Na tela ""Pagamento aprovado"" o pedido é submetido para input. PEDIDO DEVERÁ SER ENVIADO AO RPA - IMPORTANTE: No RPA esse teste solicita a validação do Canal, Segmento e login - Ao realizar o teste com o Usuário APP TOP PME ele deve ser identificado no robô com o perfil RPACPC01

A definição de qual usuário o RPA vai usar para login no CPC deve seguir de acordo com o exemplo abaixo:

PERFIL DO CRIADOR DO PEDIDO: TOP PME   
Parâmetro (getParameter): PME_CORPPME_TOP_PME  
LOGIN ROBÔ: RPACPC01

[Resultado Esperado]  Este caso de teste encerra-se aqui"	
73	test_manual	UST_229998_CT03_PME_Móvel_Prospect_Perfil_TOP PME_Claro Pós Novo - TESTE WEB			End to End
74	step		Validation	"1. [Ação] Realizar o login com o usuário Partial, link https://cec-claro--partial.my.salesforce.com.
[Resultado Esperado]   Apresenta a tela do solar"	
75	step		Validation	"2. [Ação] Buscar o usuário TOP PME e validar que está com os KITS DE PERMISSÕES SF_PSG_SOLAR_TOP_PME
PERMISSIONS ATRIBUIDAS:
Mascaramento_Campos_PME
SF_PME_StartJourneyLandline
SF_PS_JourneyRefactoring
SF_PS_KB_CommunityAlert
Mascaramento_Campos_Originais_Massivo
SF_PS_PF_SALES_OM
SF_PS_PF_SALES_OM_RESIDENTIAL
SF_PS_PME_AssetizerMobile
SF_PS_PME_BiometryUpdateChannelInfo
SF_PS_PME_BiometryUpdateDeliveryInfo
SF_PS_PME_CROSS_PORTABILITY
SF_PS_PME_DigitalBilling
SF_PS_PME_ESIM
SF_PS_PME_GLeadsSalesRep
SF_PS_PME_IntencaoAgendamento
SF_PS_PME_LWC_MobileJourney
SF_PS_PME_LWC_MobileJourneyBase
SF_PS_SALES_BIOMETRY
SOLAR_PME_Btns
SOLAR_PME_Termos
SolarCross_RenewPermission
SolarCross_StartJourneyPME
SolarRGC_OptInOutVendas
Solar_Cross_IncrementAndRenewPermission
Solar_PME_M2M
Solar_PME_UnifiedCatalogs
OmniStudioExecution
KB_View - REALIZE LOGIN COM O USUÁRIO
[Resultado] apresenta a tela de Busca de CNPJ"""	
76	step		Validation	"4. [Ação] Realizar a busca com um CNPJ Prospect e clique em buscar. 
[Resultado Esperado] CNPJ validado, será exibida."	
77	step		Validation	"5. [Ação] Apresenta a jornada Móvel
[Resultado Esperado] Apresenta opções de jornada"	
78	step		Validation	"6. [Ação] Clicar na Jornada PME Movel 
[Resultado Esperado] apresenta a tela inicial."	
79	step		Validation	"7. [Ação] Usuário preenche campos obrigatórios
[Resultado Esperado]  Os campos obrigatórios deveram permutar de vermelho para azul "	
80	step		Validation	"8. [Ação] Analise de credito 
[Resultado Esperado]   analise aprovada com sucesso"	
81	step		Validation	"9. [Ação] Protocolo - Marcar a Forma de envio ""E-mail"" ou ""SMS""
 [Resultado Esperado]  Marcar a opção ""e-mail"" -  Apresenta botão ""Gerar Protocolo"""	
82	step		Validation	"10. [Ação] Clicar no botão ""Gerar Protocolo"" 
[Resultado Esperado]  Apresenta o Protocolo gerado e apresenta o botão ""Enviar"""	
83	step		Validation	11. [Ação] Validação: O Protocolo deve ser gerado automaticamente com uma sequência numérica contendo o ano em sua composição seguindo o padrão da Anatel ex: 2026XXX  - Deve ser obrigatório a definição de um contato para receber o protocolo e de pelo menos uma forma de envio (SMS e/ou E-mail).	
84	step		Validation	"12. [Ação] Clicar no botão ""Enviar""
[Resultado Esperado]  apresenta mensagem - "" Protocolo enviado com sucesso "" e libera em tela o Botão Avançar."	
85	step		Validation	"13.  [Ação] Clicar no botão Avançar
[Resultado Esperado]  deverá avançar na jornada para a tela Carrinho."	
86	step		Validation	"14. [Ação] Na tela Carrinho apresenta Móvel e Aparelhos
[Resultado Esperado] Validar que a tela com as opções seja exibida."	
87	step		Validation	"15. [Ação] Selecionar o ""Móvel""
[Resultado Esperado]  Apresenta os planos Claro Pós, Plano Claro Internet, Plano Claro Total Compartilhado e M2M"	
88	step		Validation	"16. [Ação] Clicar em adicionar no plano Claro Pós.
[Resultado Esperado]  Apresenta o modal tipo de solicitação, novo apresenta selecionado"	
89	step		Validation	"17. [Ação] Faça a seleção de Novo, Regional SPI, UF SP,  Cidade Campinas (Se já tiver esse campo) e DDD 19, quantidade de linhas (1)

[Resultado Esperado] apresenta as franquias."	
90	step		Validation	"18. [Ação] Selecione a franquia 25GB
[Resultado Esperado] Clique em avançar"	
91	step		Validation	"19. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Serviços Adicionais"	
92	step		Validation	"20. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Bônus, clique em avançar apresenta tela de SIMCARD, clique em adicionar ""Mensagem de sucesso."	
93	step		Validation	"21. [Ação] Na aba do ""CARRINHO"" deve ser apresentada as informações conforme a contratação realizada, clique em avançar para a tela de benefícios.
[Resultado] Informações validadas "	
94	step		Validation	"22. [Ação] Na tela de Benefícios apresenta a mensagem de sem promoção, na seção do Carrinho apresentam informações para cada grupo e contratação realizada do pedido, valide que está de acordo com a contratação na prateleira! Clique em avançar.
[Resultado] Apresenta a tela de oportunidade"	
95	step		Validation	"23. [Ação] Apresenta Tela de Oportunidade - Garantir que apresente os botões ""Cancelar simulação"" e ""Criar Pedido"",  tenha as informações: Razão Social, CNPJ, Nome do vendedor, Território, Perfil, Tempo médio, Classificação, Data de criação, Fase, Esteira com as etapas da simulação e alçadas, tipo de pedido e histórico das etapas.
[Resultado] Informações validadas"	
96	step		Validation	"24. [Ação] Na aba ""Carrinho"" da tela Oportunidade, valide que as informações estão de acordo com a prateleira.

[Resultado] Franquia e valores validados"	
97	step		Validation	"25. [Ação] Clique em ""Criar Pedido"".
[Resultado Esperado] Será direcionado para a Tela de Dados da Empresa. "	
98	step		Validation	"26. [Ação] Preencher o campo CEP, os demais dados do endereço, CNAE e porte da empresa 
[Resultado] Campos permetuam de vermelho para azul"	
99	step		Validation	"27. [Ação] Peencher os campos Contatos Administrador. CPF, Nome, Sobrenome e e-mail! Flegar o “Representante Legal”, preencher cargo e o responsável pelo pagamento, clique em salvar.
[Resultado] Deve habilitar o botão ""avançar"", clique no botão Avançar"	
100	step		Validation	"28. [Ação] Na tela ""Método de Pagamento"" apresentam os campos a serem preenchidos referente a compra e entrega e os valores que foram contratados de acordo com o carrinho
[Resultado] Clique em avançar"	
101	step		Validation	"29. [Ação] Apresenta Forma de envio da fatura selecione e-mail! Selecione o contato, linhas ban, clique em adicionar, forma de pagamento à vista e dados para entrega > clique em adicionar.
[Resultado]  Clique em avançar para a tela de resumo "	
102	step		Validation	"30. [Ação] Na tela de Resumo do Pedido validar que são apresentadas as informações: Dados iniciais, Dados da Empresa, Dados do representante Legal, Endereço, Endereço de instalação, Produtos, Valores, Bônus, Método de pagamento, forma do envio da fatura. Botões: Voltar e Enviar Pedido. 
[Resultado] A jornada avança para a tela do Pedido com detalhes e o númerdo do pedido criado."	
103	step		Validation	"31. [Ação] Na tela de detalhes do pedido, atualize a página e em ""Detalhes"" realize as validações: valide que as informações dos campos ""status"" e ""sub-status"" representam corretamente a tela da jornada que o pedido se encontra. VALIDAR número do PROTOCOLO e NUMERO DO PEDIDO.
"	
104	step		Validation	"32. [Ação] Adicione 3 documentos obrigatórios em formato PDF e tipifografar com Contrato Social, Documento com foto e CNPJ.
[Resultado Esperado]  Documentos anexado e tipografados com sucesso."	
105	step		Validation	"33. [Ação] Após o vendedor enviar o contrato TCPJ, atualize a página e valide que apresenta o botão ""REENVIAR"" (ele não deve permitir alterar o e-mail do representante legal)
No termo de contratação TCPJ enviado para o e-mail deve apresentar as informações da venda, franquias, bônus e informações da contratação corretamente conforme realizado durante a jornada.
[Resultado Esperado]  Docusign deverá devolver os contratos assinados eletronicamente e direcionar para validação Backoffice"	
106	step		Validation	"34. [Ação] Selecione o botão ""validação Backoffice"" 
[Resultado Esperado]  Ser direcionado para a tela de Validação Backoffice - apresenta o status ""Pré-análise da documentação""."	
107	step		Validation	"35. [Ação]  Validar que o botão ""Aprovar"" está sendo apresentado e clicar em aprovar! 
[Resultado Esperado]  Pedido Aprovado, mensagem ""Sucesso! Documentação aprovada com sucesso."", valide status ""Documentação Aprovada"" e substatus ""Em Análise de crédito""."	
108	step		Validation	"36. [Ação] Na tela ""Pagamento aprovado"" o pedido é submetido para input. PEDIDO DEVERÁ SER ENVIADO AO RPA - IMPORTANTE: No RPA esse teste solicita a validação do Canal, Segmento e login - Ao realizar o teste com o Usuário TOP PME ele deve ser identificado no robô com o perfil RPACPC01

A definição de qual usuário o RPA vai usar para login no CPC deve seguir de acordo com o exemplo abaixo:

PERFIL DO CRIADOR DO PEDIDO: TOP PME   
Parâmetro (getParameter): PME_CORPPME_TOP_PME   
LOGIN ROBÔ: RPACPC01

[Resultado Esperado]  Este caso de teste encerra-se aqui"	
109	test_manual	UST_229998_CT04_PME_Móvel_Prospect_Perfil_TELEVENDAS PME_Claro Pós Novo - TESTE WEB			End to End
110	step		Validation	"1. [Ação] Realizar o login com o usuário Partial, link https://cec-claro--partial.my.salesforce.com.
[Resultado Esperado]   Apresenta a tela do solar"	
111	step		Validation	"2. [Ação] Buscar o usuário TELEVENDAS PME e validar que está com os KITS DE PERMISSÕES SF_PSG_SOLAR_TELEVENDAS_PME
PERMISSIONS ATRIBUIDAS:
CallCenterAlerts
CEC_Apex_Classes
CommunicationsCloudPlusRuntime
DocGenIndCmeRuntime
Mascaramento_Campos_PME
SF_PS_JourneyRefactoring
SF_PS_KB_CommunityAlert
Mascaramento_Campos_Originais_Massivo
SF_PS_PF_SALES_OM
SF_PS_PF_SALES_OM_RESIDENTIAL
SF_PS_PME_AssetizerMobile
SF_PS_PME_BYPASS_STEP_PATH
SF_PS_PME_CROSS_PORTABILITY
SF_PS_PME_DigitalBilling
SF_PS_PME_ESIM
SF_PS_PME_LWC_MobileJourney
SF_PS_PME_LWC_MobileJourneyBase
SOLAR_PME_Btns
SOLAR_PME_Termos
SolarCross_BypassTerritory
SolarCross_RenewPermission
SolarCross_StartJourneyPME
SolarRGC_OptInOutVendas
Solar_Cross_IncrementAndRenewPermission
Solar_PME_UnifiedCatalogs
OmniStudioExecution
KB_View - REALIZE LOGIN COM O USUÁRIO
[Resultado] apresenta a tela de Busca de CNPJ"""	
112	step		Validation	"4. [Ação] Realizar a busca com um CNPJ Prospect e clique em buscar. 
[Resultado Esperado] CNPJ validado, será exibida."	
113	step		Validation	"5. [Ação] Apresenta a jornada Móvel
[Resultado Esperado] Apresenta opções de jornada"	
114	step		Validation	"6. [Ação] Clicar na Jornada PME Movel 
[Resultado Esperado] apresenta a tela inicial."	
115	step		Validation	"7. [Ação] Usuário preenche campos obrigatórios
[Resultado Esperado]  Os campos obrigatórios deveram permutar de vermelho para azul "	
116	step		Validation	"8. [Ação] Analise de credito 
[Resultado Esperado]   analise aprovada com sucesso"	
117	step		Validation	"9. [Ação] Protocolo - Marcar a Forma de envio ""E-mail"" ou ""SMS""
 [Resultado Esperado]  Marcar a opção ""e-mail"" -  Apresenta botão ""Gerar Protocolo"""	
118	step		Validation	"10. [Ação] Clicar no botão ""Gerar Protocolo"" 
[Resultado Esperado]  Apresenta o Protocolo gerado e apresenta o botão ""Enviar"""	
119	step		Validation	11. [Ação] Validação: O Protocolo deve ser gerado automaticamente com uma sequência numérica contendo o ano em sua composição seguindo o padrão da Anatel ex: 2026XXX  - Deve ser obrigatório a definição de um contato para receber o protocolo e de pelo menos uma forma de envio (SMS e/ou E-mail).	
120	step		Validation	"12. [Ação] Clicar no botão ""Enviar""
[Resultado Esperado]  apresenta mensagem - "" Protocolo enviado com sucesso "" e libera em tela o Botão Avançar."	
121	step		Validation	"13.  [Ação] Clicar no botão Avançar
[Resultado Esperado]  deverá avançar na jornada para a tela Carrinho."	
122	step		Validation	"14. [Ação] Na tela Carrinho apresenta Móvel e Aparelhos
[Resultado Esperado] Validar que a tela com as opções seja exibida."	
123	step		Validation	"15. [Ação] Selecionar o ""Móvel""
[Resultado Esperado]  Apresenta os planos Claro Pós, Plano Claro Internet, Plano Claro Total Compartilhado e M2M"	
124	step		Validation	"16. [Ação] Clicar em adicionar no plano Claro Pós.
[Resultado Esperado]  Apresenta o modal tipo de solicitação, novo apresenta selecionado"	
125	step		Validation	"17. [Ação] Faça a seleção de Novo, Regional SPC, UF SP,  Cidade São Paulo (Se já tiver esse campo) e DDD 11, quantidade de linhas (1)

[Resultado Esperado] apresenta as franquias."	
126	step		Validation	"18. [Ação] Selecione a franquia 25GB
[Resultado Esperado] Clique em avançar"	
127	step		Validation	"19. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Serviços Adicionais"	
128	step		Validation	"20. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Bônus, clique em avançar apresenta tela de SIMCARD, clique em adicionar ""Mensagem de sucesso."	
129	step		Validation	"21. [Ação] Na aba do ""CARRINHO"" deve ser apresentada as informações conforme a contratação realizada, clique em avançar para a tela de benefícios.
[Resultado] Informações validadas "	
130	step		Validation	"22. [Ação] Na tela de Benefícios apresenta a mensagem de sem promoção, na seção do Carrinho apresentam informações para cada grupo e contratação realizada do pedido, valide que está de acordo com a contratação na prateleira! Clique em avançar.
[Resultado] Apresenta a tela de oportunidade"	
131	step		Validation	"23. [Ação] Apresenta Tela de Oportunidade - Garantir que apresente os botões ""Cancelar simulação"" e ""Criar Pedido"",  tenha as informações: Razão Social, CNPJ, Nome do vendedor, Território, Perfil, Tempo médio, Classificação, Data de criação, Fase, Esteira com as etapas da simulação e alçadas, tipo de pedido e histórico das etapas.
[Resultado] Informações validadas"	
132	step		Validation	"24. [Ação] Na aba ""Carrinho"" da tela Oportunidade, valide que as informações estão de acordo com a prateleira.

[Resultado] Franquia e valores validados"	
133	step		Validation	"25. [Ação] Clique em ""Criar Pedido"".
[Resultado Esperado] Será direcionado para a Tela de Dados da Empresa. "	
134	step		Validation	"26. [Ação] Preencher o campo CEP, os demais dados do endereço, CNAE e porte da empresa 
[Resultado] Campos permetuam de vermelho para azul"	
135	step		Validation	"27. [Ação] Peencher os campos Contatos Administrador. CPF, Nome, Sobrenome e e-mail! Flegar o “Representante Legal”, preencher cargo e o responsável pelo pagamento, clique em salvar.
[Resultado] Deve habilitar o botão ""avançar"", clique no botão Avançar"	
136	step		Validation	"28. [Ação] Na tela ""Método de Pagamento"" apresentam os campos a serem preenchidos referente a compra e entrega e os valores que foram contratados de acordo com o carrinho
[Resultado] Clique em avançar"	
137	step		Validation	"29. [Ação] Apresenta Forma de envio da fatura selecione e-mail! Selecione o contato, linhas ban, clique em adicionar, forma de pagamento à vista e dados para entrega > clique em adicionar.
[Resultado]  Clique em avançar para a tela de resumo "	
138	step		Validation	"30. [Ação] Na tela de Resumo do Pedido validar que são apresentadas as informações: Dados iniciais, Dados da Empresa, Dados do representante Legal, Endereço, Endereço de instalação, Produtos, Valores, Bônus, Método de pagamento, forma do envio da fatura. Botões: Voltar e Enviar Pedido. 
[Resultado] A jornada avança para a tela do Pedido com detalhes e o númerdo do pedido criado."	
139	step		Validation	"31. [Ação] Na tela de detalhes do pedido, atualize a página e em ""Detalhes"" realize as validações: valide que as informações dos campos ""status"" e ""sub-status"" representam corretamente a tela da jornada que o pedido se encontra. VALIDAR número do PROTOCOLO e NUMERO DO PEDIDO.
"	
140	step		Validation	"32. [Ação] Adicione 3 documentos obrigatórios em formato PDF e tipifografar com Contrato Social, Documento com foto e CNPJ.
[Resultado Esperado]  Documentos anexado e tipografados com sucesso."	
141	step		Validation	"33. [Ação] Após o vendedor enviar o contrato TCPJ, atualize a página e valide que apresenta o botão ""REENVIAR"" (ele não deve permitir alterar o e-mail do representante legal)
No termo de contratação TCPJ enviado para o e-mail deve apresentar as informações da venda, franquias, bônus e informações da contratação corretamente conforme realizado durante a jornada.
[Resultado Esperado]  Docusign deverá devolver os contratos assinados eletronicamente e direcionar para validação Backoffice"	
142	step		Validation	"34. [Ação] Selecione o botão ""validação Backoffice"" 
[Resultado Esperado]  Ser direcionado para a tela de Validação Backoffice - apresenta o status ""Pré-análise da documentação""."	
143	step		Validation	"35. [Ação]  Validar que o botão ""Aprovar"" está sendo apresentado e clicar em aprovar! 
[Resultado Esperado]  Pedido Aprovado, mensagem ""Sucesso! Documentação aprovada com sucesso."", valide status ""Documentação Aprovada"" e substatus ""Em Análise de crédito""."	
144	step		Validation	"36. [Ação] Na tela ""Pagamento aprovado"" o pedido é submetido para input. PEDIDO DEVERÁ SER ENVIADO AO RPA - IMPORTANTE: No RPA esse teste solicita a validação do Canal, Segmento e login - Ao realizar o teste com o Usuário TELEVENDAS PME ele deve ser identificado no robô com o perfil RPACPC05

A definição de qual usuário o RPA vai usar para login no CPC deve seguir de acordo com o exemplo abaixo:

PERFIL DO CRIADOR DO PEDIDO: TELEVENDAS PME   
Parâmetro (getParameter): PME_NETPME_TELEVENDAS
LOGIN ROBÔ: RPACPC05

[Resultado Esperado]  Este caso de teste encerra-se aqui"	
145	test_manual	UST_229998_CT05_PME_Móvel_Prospect_Perfil_SF_COM_LOJAS_HIBRIDO_Claro Pós Novo - TESTE WEB			End to End
146	step		Validation	"1. [Ação] Realizar o login com o usuário Partial, link https://cec-claro--partial.my.salesforce.com.
[Resultado Esperado]   Apresenta a tela do solar"	
147	step		Validation	"2. [Ação] Buscar o usuário SF_COM_LOJAS HIBRIDO e validar que está com os KITS DE PERMISSÕES SF_PSG_LOJAS_PROPRIAS
PERMISSIONS ATRIBUIDAS:
KB_Automated_Processes
CallCenterAlerts
AttendanceN1
CEC_360_UsuarioPadrao
CEC_Apex_Classes
CEC_ME_Atendimento
CEC_Visualforce_Pages
CLONE_PME_Automated_Process
CLONE_SF_PS_PME_Automated_Process
CommunicationsCloudPlusRuntime
Feedback_Creation_KB
DocGenIndCmeRuntime
Mascaramento_LojasProprias_PAP
SolarTechnicalOperator
SF_CALC_CF_OP
SF_PME_StartJourneyLandline
SF_PS_COMERCIAL_LOJAS_FINANCEIRO
SF_PS_COM_EC_ATENDENTE_RENTAB_ATIVO
SF_PS_COM_EC_ATENDENTE_RENTAB_RECEPTIVO
SF_PS_CROSSSELL_MultiMonetizationJourney
SF_PS_CROSS_AURA_TO_LWC
SF_PS_CROSS_CHANGECONTACTDATA_BIOMETRY
SF_PS_CROSS_JORNADA_ATENDIMENTO
SF_PS_CROSS_JORNADA_ATUALIZACAO_CADASTRAL
SF_PS_CROSS_SALES_PME
SF_PS_CROSS_V360Documents
SF_PS_CTI_SoftphoneWithoutMasking
SF_PS_DAC_CROSS_SERVICE_CROSS_SCREEN
SF_PS_DAC_CROSS_CAP_JOURNEY
SF_PS_DAC_CROSS_ME_JOURNEY
SF_PS_DAC_CROSS_360_CUSTOMER_VIEW
SF_PS_DAC_EC_ATENDENTE_RETENCAO
SF_PS_FINANCEIRO_BSIM
SF_PS_FINANCEIRO_FLUXO_GUIADO
SF_PS_JourneyRefactoring
SF_PS_KB_COM_ATE_GERAL
SF_PS_KB_COM_LP
SF_PS_KB_CommunityAlert
Mascaramento_Campos_Originais_Massivo
SF_PS_ME_AllowOtherCity
SF_PS_ME_HP_AVAILABILITY
SF_PS_ME_PackageChangeActiveFlow
SF_PS_ME_ProductTechnicalViability
SF_PS_ME_SGDActiveFlow
SF_PS_MULTI_ONE_CLICK
SF_PS_PF_LWCJourney
SF_PS_PF_LWCJourneySingleMovel
SF_PS_PF_PaymentMethodPix
SF_PS_PF_SALES_ADM
SF_PS_PF_SALES_OM
SF_PS_PF_SALES_OM_COMBOMULTI
SF_PS_PF_SALES_OM_RESIDENTIAL
SF_PS_PME_AssetizerMobile
SF_PS_PME_BiometryUpdateChannelInfo
SF_PS_PME_BiometryUpdateDeliveryInfo
SF_PS_PME_CROSS_PORTABILITY
SF_PS_PME_Consumption_Channels
SF_PS_PME_ESIM
SF_PS_PME_IMMEDIATE_DELIVERY
SF_PS_PME_IntencaoAgendamento
SF_PS_PME_LWC_MobileJourney
SF_PS_PME_LWC_MobileJourneyBase
SF_PS_PME_LWC_MobileJourneyBiometry
SF_PS_PME_Perfil_Hibrido
SF_PS_REQUEST_BACKOFFICE
SF_PS_SALES_BIOMETRY
SF_PS_SDD_SearchAddress
SF_PS_SOLAR_BASE_ADDSVA
SF_PS_SOLAR_ICHANGE_MV
SF_PS_SOLAR_ICHANGE_MV_ORDER
SF_PS_SOLAR_ICHANGE_RENTAB_MV
SF_PS_TECHNICAL_BYPASS_DEVOLUCAO_EQUIPAMENTO
SF_PS_TECHNICAL_CAP_LOJAS
SF_PS_TECHNICAL_STORES
SF_PS_Token
SF_PS_TokenTempSMS
SOLAR_PME_Btns
SOLAR_PME_Termos
SOLAR_CCP_DocGen
SOLAR_PF_RecoveryJourney
SOLAR_PF_SimplifiedActivation
SOLAR_PF_WaitForAdhesionTermSign
SolarCross_BypassTerritory
SolarCross_FinancialJourney
SolarCross_PS_Reactivation
SolarCross_PS_Suspension
SolarCross_RenewPermission
SolarCross_TechnicalJourney
SolarRGC_OptInOutVendas
Solar_Cross_IncrementAndRenewPermission
Solar_PME_UnifiedCatalogs
OmniStudioExecution - REALIZE LOGIN COM O USUÁRIO
[Resultado] apresenta a tela de Busca de CNPJ"""	
148	step		Validation	"4. [Ação] Realizar a busca com um CNPJ Prospect e clique em buscar. 
[Resultado Esperado] CNPJ validado, será exibida."	
149	step		Validation	"5. [Ação] Apresenta a jornada Móvel
[Resultado Esperado] Apresenta opções de jornada"	
150	step		Validation	"6. [Ação] Clicar na Jornada PME Movel 
[Resultado Esperado] apresenta a tela inicial."	
151	step		Validation	"7. [Ação] Usuário preenche campos obrigatórios
[Resultado Esperado]  Os campos obrigatórios deveram permutar de vermelho para azul "	
152	step		Validation	"8. [Ação] Analise de credito 
[Resultado Esperado]   analise aprovada com sucesso"	
153	step		Validation	"9. [Ação] Protocolo - Marcar a Forma de envio ""E-mail"" ou ""SMS""
 [Resultado Esperado]  Marcar a opção ""e-mail"" -  Apresenta botão ""Gerar Protocolo"""	
154	step		Validation	"10. [Ação] Clicar no botão ""Gerar Protocolo"" 
[Resultado Esperado]  Apresenta o Protocolo gerado e apresenta o botão ""Enviar"""	
155	step		Validation	11. [Ação] Validação: O Protocolo deve ser gerado automaticamente com uma sequência numérica contendo o ano em sua composição seguindo o padrão da Anatel ex: 2026XXX  - Deve ser obrigatório a definição de um contato para receber o protocolo e de pelo menos uma forma de envio (SMS e/ou E-mail).	
156	step		Validation	"12. [Ação] Clicar no botão ""Enviar""
[Resultado Esperado]  apresenta mensagem - "" Protocolo enviado com sucesso "" e libera em tela o Botão Avançar."	
157	step		Validation	"13.  [Ação] Clicar no botão Avançar
[Resultado Esperado]  deverá avançar na jornada para a tela Carrinho."	
158	step		Validation	"14. [Ação] Na tela Carrinho apresenta Móvel e Aparelhos
[Resultado Esperado] Validar que a tela com as opções seja exibida."	
159	step		Validation	"15. [Ação] Selecionar o ""Móvel""
[Resultado Esperado]  Apresenta os planos Claro Pós, Plano Claro Internet, Plano Claro Total Compartilhado e M2M"	
160	step		Validation	"16. [Ação] Clicar em adicionar no plano Claro Pós.
[Resultado Esperado]  Apresenta o modal tipo de solicitação, novo apresenta selecionado"	
161	step		Validation	"17. [Ação] Faça a seleção de Novo, Regional SPI, UF SP,  Cidade Campinas (Se já tiver esse campo) e DDD 19, quantidade de linhas (1)

[Resultado Esperado] apresenta as franquias."	
162	step		Validation	"18. [Ação] Selecione a franquia 25GB
[Resultado Esperado] Clique em avançar"	
163	step		Validation	"19. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Serviços Adicionais"	
164	step		Validation	"20. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Bônus, clique em avançar apresenta tela de SIMCARD, clique em adicionar ""Mensagem de sucesso."	
165	step		Validation	"21. [Ação] Na aba do ""CARRINHO"" deve ser apresentada as informações conforme a contratação realizada, clique em avançar para a tela de benefícios.
[Resultado] Informações validadas "	
166	step		Validation	"22. [Ação] Na tela de Benefícios apresenta a mensagem de sem promoção, na seção do Carrinho apresentam informações para cada grupo e contratação realizada do pedido, valide que está de acordo com a contratação na prateleira! Clique em avançar.
[Resultado] Apresenta a tela de oportunidade"	
167	step		Validation	"23. [Ação] Apresenta Tela de Oportunidade - Garantir que apresente os botões ""Cancelar simulação"" e ""Criar Pedido"",  tenha as informações: Razão Social, CNPJ, Nome do vendedor, Território, Perfil, Tempo médio, Classificação, Data de criação, Fase, Esteira com as etapas da simulação e alçadas, tipo de pedido e histórico das etapas.
[Resultado] Informações validadas"	
168	step		Validation	"24. [Ação] Na aba ""Carrinho"" da tela Oportunidade, valide que as informações estão de acordo com a prateleira.

[Resultado] Franquia e valores validados"	
169	step		Validation	"25. [Ação] Clique em ""Criar Pedido"".
[Resultado Esperado] Será direcionado para a Tela de Dados da Empresa. "	
170	step		Validation	"26. [Ação] Preencher o campo CEP, os demais dados do endereço, CNAE e porte da empresa 
[Resultado] Campos permetuam de vermelho para azul"	
171	step		Validation	"27. [Ação] Peencher os campos Contatos Administrador. CPF, Nome, Sobrenome e e-mail! Flegar o “Representante Legal”, preencher cargo e o responsável pelo pagamento, clique em salvar.
[Resultado] Deve habilitar o botão ""avançar"", clique no botão Avançar"	
172	step		Validation	"28. [Ação] Na tela ""Método de Pagamento"" apresentam os campos a serem preenchidos referente a compra e entrega e os valores que foram contratados de acordo com o carrinho
[Resultado] Clique em avançar"	
173	step		Validation	"29. [Ação] Apresenta Forma de envio da fatura selecione e-mail! Selecione o contato, linhas ban, clique em adicionar, forma de pagamento à vista e dados para entrega > clique em adicionar.
[Resultado]  Clique em avançar para a tela de resumo "	
174	step		Validation	"30. [Ação] Na tela de Resumo do Pedido validar que são apresentadas as informações: Dados iniciais, Dados da Empresa, Dados do representante Legal, Endereço, Endereço de instalação, Produtos, Valores, Bônus, Método de pagamento, forma do envio da fatura. Botões: Voltar e Enviar Pedido. 
[Resultado] A jornada avança para a tela do Pedido com detalhes e o númerdo do pedido criado."	
175	step		Validation	"31. [Ação] Na tela de detalhes do pedido, atualize a página e em ""Detalhes"" realize as validações: valide que as informações dos campos ""status"" e ""sub-status"" representam corretamente a tela da jornada que o pedido se encontra. VALIDAR número do PROTOCOLO e NUMERO DO PEDIDO.
"	
176	step		Validation	"32. [Ação] Adicione 3 documentos obrigatórios em formato PDF e tipifografar com Contrato Social, Documento com foto e CNPJ.
[Resultado Esperado]  Documentos anexado e tipografados com sucesso."	
177	step		Validation	"33. [Ação] Após o vendedor enviar o contrato TCPJ, atualize a página e valide que apresenta o botão ""REENVIAR"" (ele não deve permitir alterar o e-mail do representante legal)
No termo de contratação TCPJ enviado para o e-mail deve apresentar as informações da venda, franquias, bônus e informações da contratação corretamente conforme realizado durante a jornada.
[Resultado Esperado]  Docusign deverá devolver os contratos assinados eletronicamente e direcionar para validação Backoffice"	
178	step		Validation	"34. [Ação] Selecione o botão ""validação Backoffice"" 
[Resultado Esperado]  Ser direcionado para a tela de Validação Backoffice - apresenta o status ""Pré-análise da documentação""."	
179	step		Validation	"35. [Ação]  Validar que o botão ""Aprovar"" está sendo apresentado e clicar em aprovar! 
[Resultado Esperado]  Pedido Aprovado, mensagem ""Sucesso! Documentação aprovada com sucesso."", valide status ""Documentação Aprovada"" e substatus ""Em Análise de crédito""."	
180	step		Validation	"36. [Ação] Na tela ""Pagamento aprovado"" o pedido é submetido para input. PEDIDO DEVERÁ SER ENVIADO AO RPA - IMPORTANTE: No RPA esse teste solicita a validação do Canal, Segmento e login - Ao realizar o teste com o Usuário SF_COM_Lojas ele deve ser identificado no robô com o perfil RPACPC02

A definição de qual usuário o RPA vai usar para login no CPC deve seguir de acordo com o exemplo abaixo:

PERFIL DO CRIADOR DO PEDIDO: SF_COM_Lojas
Parâmetro (getParameter): PME_CORPLP_LOJAPROPRIA
LOGIN ROBÔ: RPACPC02

[Resultado Esperado]  Este caso de teste encerra-se aqui"	
181	test_manual	UST_229998_CT06_PME_Móvel_Prospect_Perfil_SF_COM_PAP_HIBRIDO_Claro Pós Novo - TESTE WEB			End to End
182	step		Validation	"1. [Ação] Realizar o login com o usuário Partial, link https://cec-claro--partial.my.salesforce.com.
[Resultado Esperado]   Apresenta a tela do solar"	
183	step		Validation	"2. [Ação] Buscar o usuário SF_COM_PAP HIBRIDO e validar que está com os KITS DE PERMISSÕES PME_CORPPME_TOP_PME
PERMISSIONS ATRIBUIDAS:
SF_PS_PME_CROSS_PORTABILITY
SF_PS_PME_Consumption_Channels
SF_PS_PME_ESIM
SF_PS_PME_IMMEDIATE_DELIVERY
SF_PS_PME_IntencaoAgendamento
SF_PS_PME_LWC_MobileJourney
SF_PS_PME_LWC_MobileJourneyBase
SF_PS_PME_LWC_MobileJourneyBiometry
SF_PS_PME_Perfil_Hibrido
SF_PS_SALES_BIOMETRY
SF_PS_SDD_SearchAddress
SF_PS_SOLAR_BASE_ADDSVA
SF_PS_SOLAR_ICHANGE_MV
SF_PS_SOLAR_ICHANGE_MV_ORDER
SF_PS_SOLAR_ICHANGE_RENTAB_MV
SF_PS_TECHNICAL_CAP_LOJAS
SOLAR_PME_Btns
SOLAR_PME_Termos
SOLAR_CCP_DocGen
SOLAR_PF_RecoveryJourney
SOLAR_PF_SimplifiedActivation
SOLAR_PF_WaitForAdhesionTermSign
SolarCross_BypassTerritory
SolarCross_RenewPermission
SolarCross_TechnicalJourney
SolarRGC_OptInOutAtendimento
SolarRGC_OptInOutVendas
Solar_Cross_IncrementAndRenewPermission
Solar_PME_UnifiedCatalogs
OmniStudioExecution - REALIZE LOGIN COM O USUÁRIO
[Resultado] apresenta a tela de Busca de CNPJ"""	
184	step		Validation	"4. [Ação] Realizar a busca com um CNPJ Prospect e clique em buscar. 
[Resultado Esperado] CNPJ validado, será exibida."	
185	step		Validation	"5. [Ação] Apresenta a jornada Móvel
[Resultado Esperado] Apresenta opções de jornada"	
186	step		Validation	"6. [Ação] Clicar na Jornada PME Movel 
[Resultado Esperado] apresenta a tela inicial."	
187	step		Validation	"7. [Ação] Usuário preenche campos obrigatórios
[Resultado Esperado]  Os campos obrigatórios deveram permutar de vermelho para azul "	
188	step		Validation	"8. [Ação] Analise de credito 
[Resultado Esperado]   analise aprovada com sucesso"	
189	step		Validation	"9. [Ação] Protocolo - Marcar a Forma de envio ""E-mail"" ou ""SMS""
 [Resultado Esperado]  Marcar a opção ""e-mail"" -  Apresenta botão ""Gerar Protocolo"""	
190	step		Validation	"10. [Ação] Clicar no botão ""Gerar Protocolo"" 
[Resultado Esperado]  Apresenta o Protocolo gerado e apresenta o botão ""Enviar"""	
191	step		Validation	11. [Ação] Validação: O Protocolo deve ser gerado automaticamente com uma sequência numérica contendo o ano em sua composição seguindo o padrão da Anatel ex: 2026XXX  - Deve ser obrigatório a definição de um contato para receber o protocolo e de pelo menos uma forma de envio (SMS e/ou E-mail).	
192	step		Validation	"12. [Ação] Clicar no botão ""Enviar""
[Resultado Esperado]  apresenta mensagem - "" Protocolo enviado com sucesso "" e libera em tela o Botão Avançar."	
193	step		Validation	"13.  [Ação] Clicar no botão Avançar
[Resultado Esperado]  deverá avançar na jornada para a tela Carrinho."	
194	step		Validation	"14. [Ação] Na tela Carrinho apresenta Móvel e Aparelhos
[Resultado Esperado] Validar que a tela com as opções seja exibida."	
195	step		Validation	"15. [Ação] Selecionar o ""Móvel""
[Resultado Esperado]  Apresenta os planos Claro Pós, Plano Claro Internet, Plano Claro Total Compartilhado e M2M"	
196	step		Validation	"16. [Ação] Clicar em adicionar no plano Claro Pós.
[Resultado Esperado]  Apresenta o modal tipo de solicitação, novo apresenta selecionado"	
197	step		Validation	"17. [Ação] Faça a seleção de Novo, Regional SPI, UF SP,  Cidade Campinas (Se já tiver esse campo) e DDD 19, quantidade de linhas (1)

[Resultado Esperado] apresenta as franquias."	
198	step		Validation	"18. [Ação] Selecione a franquia 25GB
[Resultado Esperado] Clique em avançar"	
199	step		Validation	"19. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Serviços Adicionais"	
200	step		Validation	"20. [Ação] Clicar em avançar
[Resultado Esperado] Apresenta tela de Bônus, clique em avançar apresenta tela de SIMCARD, clique em adicionar ""Mensagem de sucesso."	
201	step		Validation	"21. [Ação] Na aba do ""CARRINHO"" deve ser apresentada as informações conforme a contratação realizada, clique em avançar para a tela de benefícios.
[Resultado] Informações validadas "	
202	step		Validation	"22. [Ação] Na tela de Benefícios apresenta a mensagem de sem promoção, na seção do Carrinho apresentam informações para cada grupo e contratação realizada do pedido, valide que está de acordo com a contratação na prateleira! Clique em avançar.
[Resultado] Apresenta a tela de oportunidade"	
203	step		Validation	"23. [Ação] Apresenta Tela de Oportunidade - Garantir que apresente os botões ""Cancelar simulação"" e ""Criar Pedido"",  tenha as informações: Razão Social, CNPJ, Nome do vendedor, Território, Perfil, Tempo médio, Classificação, Data de criação, Fase, Esteira com as etapas da simulação e alçadas, tipo de pedido e histórico das etapas.
[Resultado] Informações validadas"	
204	step		Validation	"24. [Ação] Na aba ""Carrinho"" da tela Oportunidade, valide que as informações estão de acordo com a prateleira.

[Resultado] Franquia e valores validados"	
205	step		Validation	"25. [Ação] Clique em ""Criar Pedido"".
[Resultado Esperado] Será direcionado para a Tela de Dados da Empresa. "	
206	step		Validation	"26. [Ação] Preencher o campo CEP, os demais dados do endereço, CNAE e porte da empresa 
[Resultado] Campos permetuam de vermelho para azul"	
207	step		Validation	"27. [Ação] Peencher os campos Contatos Administrador. CPF, Nome, Sobrenome e e-mail! Flegar o “Representante Legal”, preencher cargo e o responsável pelo pagamento, clique em salvar.
[Resultado] Deve habilitar o botão ""avançar"", clique no botão Avançar"	
208	step		Validation	"28. [Ação] Na tela ""Método de Pagamento"" apresentam os campos a serem preenchidos referente a compra e entrega e os valores que foram contratados de acordo com o carrinho
[Resultado] Clique em avançar"	
209	step		Validation	"29. [Ação] Apresenta Forma de envio da fatura selecione e-mail! Selecione o contato, linhas ban, clique em adicionar, forma de pagamento à vista e dados para entrega > clique em adicionar.
[Resultado]  Clique em avançar para a tela de resumo "	
210	step		Validation	"30. [Ação] Na tela de Resumo do Pedido validar que são apresentadas as informações: Dados iniciais, Dados da Empresa, Dados do representante Legal, Endereço, Endereço de instalação, Produtos, Valores, Bônus, Método de pagamento, forma do envio da fatura. Botões: Voltar e Enviar Pedido. 
[Resultado] A jornada avança para a tela do Pedido com detalhes e o númerdo do pedido criado."	
211	step		Validation	"31. [Ação] Na tela de detalhes do pedido, atualize a página e em ""Detalhes"" realize as validações: valide que as informações dos campos ""status"" e ""sub-status"" representam corretamente a tela da jornada que o pedido se encontra. VALIDAR número do PROTOCOLO e NUMERO DO PEDIDO.
"	
212	step		Validation	"32. [Ação] Adicione 3 documentos obrigatórios em formato PDF e tipifografar com Contrato Social, Documento com foto e CNPJ.
[Resultado Esperado]  Documentos anexado e tipografados com sucesso."	
213	step		Validation	"33. [Ação] Após o vendedor enviar o contrato TCPJ, atualize a página e valide que apresenta o botão ""REENVIAR"" (ele não deve permitir alterar o e-mail do representante legal)
No termo de contratação TCPJ enviado para o e-mail deve apresentar as informações da venda, franquias, bônus e informações da contratação corretamente conforme realizado durante a jornada.
[Resultado Esperado]  Docusign deverá devolver os contratos assinados eletronicamente e direcionar para validação Backoffice"	
214	step		Validation	"34. [Ação] Selecione o botão ""validação Backoffice"" 
[Resultado Esperado]  Ser direcionado para a tela de Validação Backoffice - apresenta o status ""Pré-análise da documentação""."	
215	step		Validation	"35. [Ação]  Validar que o botão ""Aprovar"" está sendo apresentado e clicar em aprovar! 
[Resultado Esperado]  Pedido Aprovado, mensagem ""Sucesso! Documentação aprovada com sucesso."", valide status ""Documentação Aprovada"" e substatus ""Em Análise de crédito""."	
216	step		Validation	"36. [Ação] Na tela ""Pagamento aprovado"" o pedido é submetido para input. PEDIDO DEVERÁ SER ENVIADO AO RPA - IMPORTANTE: No RPA esse teste solicita a validação do Canal, Segmento e login - Ao realizar o teste com o Usuário SF_COM_PAP ele deve ser identificado no robô com o perfil RPACPC01

A definição de qual usuário o RPA vai usar para login no CPC deve seguir de acordo com o exemplo abaixo:

PERFIL DO CRIADOR DO PEDIDO: SF_COM_PAP
Parâmetro (getParameter): PME_CORPPME_TOP_PME
LOGIN ROBÔ: RPACPC01

[Resultado Esperado]  Este caso de teste encerra-se aqui"	

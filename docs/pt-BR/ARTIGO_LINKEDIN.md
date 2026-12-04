# Como transformei dados públicos da WEG em uma DRE gerencial com Simulador What-If no Power BI

Neste projeto independente, usei demonstrações financeiras públicas da WEG para desenvolver uma solução com Visão Executiva, DRE Gerencial e Simulador Financeiro.

O objetivo não foi somente apresentar Receita, Resultado Bruto, EBIT e margens entre 2022 e 2025. A proposta foi permitir análises de sensibilidade sobre Receita, Custos e Despesas Operacionais, preservando rastreabilidade e coerência matemática.

O modelo utiliza uma estrutura dimensional com `DimDate`, `DimAccount` e `FactFinancial`. KPIs complementares são tratados em uma tabela anual desconectada e recebem o contexto de ano por `TREATAS`. Os parâmetros What-If também são desconectados.

Antes de encerrar o simulador, executei 14 testes: cenários-base, testes isolados, cenários combinados, retorno a 0%, validação de 2022 a 2025 e teste não neutro fora de 2025. Todos foram aprovados.

O principal aprendizado foi que um dashboard financeiro confiável precisa ir além do visual: transformação documentada, modelagem clara, DAX rastreável, QA matemático e comunicação responsável fazem parte da entrega.

#PowerBI #BusinessIntelligence #DAX #PowerQuery #FinancialAnalysis #DataAnalytics #Portfolio

# Data Sources - Projeto DRE WEG

## Fonte principal

- **Origem:** arquivos públicos de Demonstrações Financeiras Padronizadas disponibilizados pela Comissão de Valores Mobiliários (CVM).
- **Demonstração utilizada:** DRE consolidada de companhias abertas.
- **Companhia filtrada:** `WEG S.A.`.
- **Período analítico:** 2022 a 2025.
- **Filtro de exercício:** `ORDEM_EXERC = "ÚLTIMO"`.
- **Formato:** CSV separado por ponto e vírgula.
- **Estrutura de leitura:** 15 colunas.
- **Codificação:** Windows-1252.
- **Aspas:** `QuoteStyle.None`.
- **Conversão do valor:** `VL_CONTA` como número usando localidade `en-US`.

## KPIs complementares

A tabela `KPI_WEG_Anual` reúne EBITDA, Margem EBITDA, ROIC, CAPEX, Receita de Mercado Interno, Receita de Mercado Externo e participações por mercado. Os valores foram inseridos manualmente a partir de informações públicas complementares utilizadas durante o projeto.

## Limitações de procedência

- A data exata de download dos arquivos não foi registrada no material disponível.
- O repositório não deve redistribuir arquivos-fonte de terceiros sem revisão das condições aplicáveis.
- O projeto é independente, educacional e não afiliado à WEG ou à CVM.
- Os cenários What-If são análises de sensibilidade, não previsões nem guidance.

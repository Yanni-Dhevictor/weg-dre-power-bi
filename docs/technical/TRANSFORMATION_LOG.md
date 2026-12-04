# Transformation Log - DRE WEG

## Transformar o Arquivo de Exemplo
`Csv.Document` com delimitador `;`, 15 colunas, codificação Windows-1252 e `QuoteStyle.None`. As 15 colunas entram inicialmente como texto.

## FactDRE_Staging
1. Importa arquivos com `Folder.Files`.
2. Exclui arquivos ocultos.
3. Aplica a função de transformação a cada CSV.
4. Preserva o arquivo de origem.
5. Expande as colunas e promove cabeçalhos.
6. Filtra `DENOM_CIA = "WEG S.A."`.
7. Define tipos de texto, data e inteiro.
8. Mantém `ORDEM_EXERC = "ÚLTIMO"`.
9. Converte `VL_CONTA` usando localidade `en-US`.

## DimAccount
Mantém código e descrição, remove duplicidades, padroniza a conta `3.04.01.01`, calcula `NivelConta`, identifica linhas principais e cria `OrdemDRE` de 1 a 11, com `3.99 = 99`.

## DimDate
Calendário dinâmico entre o menor e maior `DT_FIM_EXERC`; cria Ano, Mês, Número do Mês, Trimestre e AnoMês em `pt-BR`.

## FactFinancial
Mantém SourceFile, datas, versão, código CVM, moeda, escala, conta e valor.

## KPI_WEG_Anual
Tabela inserida com EBITDA, Margem EBITDA, ROIC, CAPEX, receitas e participações por mercado. O contexto anual é propagado via `TREATAS`.

## Indicadores_Simulador
Tabela desconectada com Receita, Resultado Bruto e EBIT para o gráfico Real x Simulado.

## Arquitetura
Esquema estrela com `DimDate` e `DimAccount` no lado 1 e `FactFinancial` no lado muitos. KPIs e parâmetros What-If permanecem desconectados.

## Privacidade
O caminho local do OneDrive deve ser anonimizado antes da publicação. Não publicar diretórios pessoais ou organizacionais.

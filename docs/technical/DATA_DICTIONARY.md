# Data Dictionary - Projeto DRE WEG

## FactDRE_Staging
| Campo | Tipo | Descrição |
|---|---|---|
| SourceFile | Texto | Nome do arquivo CSV de origem. |
| CNPJ_CIA | Texto | CNPJ presente no arquivo público. |
| DT_REFER | Data | Data de referência da demonstração. |
| VERSAO | Inteiro | Versão do documento financeiro. |
| DENOM_CIA | Texto | Denominação da companhia; filtrada para `WEG S.A.`. |
| CD_CVM | Texto | Código da companhia na CVM. |
| GRUPO_DFP | Texto | Grupo da demonstração financeira. |
| MOEDA | Texto | Moeda declarada no arquivo. |
| ESCALA_MOEDA | Texto | Escala monetária declarada. |
| ORDEM_EXERC | Texto | Identifica exercício atual ou comparativo; o modelo mantém `ÚLTIMO`. |
| DT_INI_EXERC | Data | Início do exercício. |
| DT_FIM_EXERC | Data | Fim do exercício. |
| CD_CONTA | Texto | Código hierárquico da conta. |
| DS_CONTA | Texto | Descrição da conta. |
| VL_CONTA | Número | Valor financeiro, convertido com localidade `en-US`. |
| ST_CONTA_FIXA | Texto | Indicador de conta fixa na estrutura CVM. |

## DimAccount
| Campo | Tipo | Descrição |
|---|---|---|
| CD_CONTA | Texto | Chave da dimensão de contas. |
| DS_CONTA | Texto | Descrição padronizada da conta. |
| NivelConta | Inteiro | Quantidade de segmentos separados por ponto em `CD_CONTA`. |
| EhLinhaPrincipal | Lógico | Verdadeiro quando `NivelConta = 2`. |
| OrdemDRE | Inteiro | Ordem gerencial das linhas principais; `3.01` a `3.11`, e `3.99 = 99`. |

## DimDate
| Campo | Tipo | Descrição |
|---|---|---|
| Data | Data | Chave da dimensão calendário. |
| Ano | Inteiro | Ano civil. |
| MesNumero | Inteiro | Número do mês de 1 a 12. |
| Mes | Texto | Nome do mês em `pt-BR`. |
| Trimestre | Texto | Trimestre no formato T1 a T4. |
| AnoMes | Texto | Período no formato `yyyy-MM`. |

## FactFinancial
| Campo | Tipo | Descrição |
|---|---|---|
| SourceFile | Texto | Arquivo de origem. |
| DT_REFER | Data | Data de referência. |
| VERSAO | Inteiro | Versão do documento. |
| CD_CVM | Texto | Código CVM. |
| MOEDA | Texto | Moeda do valor. |
| ESCALA_MOEDA | Texto | Escala monetária. |
| DT_INI_EXERC | Data | Início do exercício. |
| DT_FIM_EXERC | Data | Fim do exercício e chave temporal utilizada no modelo. |
| CD_CONTA | Texto | Chave para `DimAccount`. |
| VL_CONTA | Número | Valor contabilizado da conta. |

## KPI_WEG_Anual
| Campo | Tipo | Descrição |
|---|---|---|
| Ano | Inteiro | Ano do KPI; aplicado via `TREATAS`. |
| EBITDA | Inteiro | EBITDA anual complementar. |
| Margem EBITDA | Número | EBITDA dividido pela receita. |
| ROIC | Número | Retorno sobre capital investido. |
| CAPEX | Inteiro | Investimentos de capital. |
| Receita de Mercado Interno | Inteiro | Receita atribuída ao mercado interno. |
| Receita de Mercado Externo | Inteiro | Receita atribuída ao mercado externo. |
| Participação Mercado Interno | Número | Participação percentual do mercado interno. |
| Participação Mercado Externo | Número | Participação percentual do mercado externo. |

## Indicadores_Simulador
| Campo | Tipo | Descrição |
|---|---|---|
| Indicador | Texto | Eixo desconectado com Receita, Resultado Bruto e EBIT. |

## Parâmetros What-If
| Tabela | Campo/medida | Descrição |
|---|---|---|
| Variação Receita | Variação Receita / Valor Variação Receita | Parâmetro desconectado aplicado à Receita. |
| Variação Custos | Variação Custos / Valor Variação Custos | Parâmetro desconectado aplicado aos Custos. |
| Variação Despesas Operacionais | Variação Despesas Operacionais / Valor Variação Despesas Operacionais | Parâmetro desconectado aplicado às Despesas Operacionais. |

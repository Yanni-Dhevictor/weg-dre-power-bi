# WEG | DRE Gerencial e Simulador Financeiro no Power BI

**Análise financeira de 2022 a 2025 | Power BI · Power Query · DAX · Modelagem dimensional · What-If · QA**

> **Projeto independente de portfólio**, desenvolvido a partir de informações financeiras públicas. Não é um produto oficial da WEG, previsão financeira, recomendação de investimento ou guidance da companhia.

## Resumo executivo

Este projeto transforma informações financeiras públicas da **WEG S.A.** em uma experiência analítica integrada, composta por **Visão Executiva**, **DRE Gerencial** e **Simulador Financeiro What-If**. O objetivo é ir além da apresentação estática de indicadores: conectar a evolução dos resultados, a estrutura da demonstração financeira e o impacto de hipóteses operacionais sobre o desempenho.

A solução analisa os exercícios de **2022 a 2025**, com foco em **Receita, Resultado Bruto, EBIT e margens**. O processo inclui ingestão e tratamento de arquivos CSV da CVM com Power Query, organização do modelo em dimensões e tabela fato, medidas DAX, integração de KPIs complementares por `TREATAS`, parâmetros desconectados e validação matemática dos cenários simulados.

**Principais entregas e resultados:**

- **Três páginas integradas** para leitura executiva, análise gerencial e simulação.
- **Receita de R$ 29,90 bi em 2022 para R$ 40,80 bi em 2025**, crescimento acumulado aproximado de **36,5%**.
- **Resultado Bruto de R$ 8,70 bi para R$ 13,68 bi** e **EBIT de R$ 5,05 bi para R$ 8,00 bi** no mesmo período.
- **14 testes de QA aprovados**, abrangendo cenários individuais, combinados, retorno ao estado neutro e filtros anuais de 2022 a 2025.
- **Rastreabilidade técnica** por meio de evidências, consultas M, catálogo DAX, dicionário de dados e histórico de transformações.

A principal contribuição do projeto é demonstrar um **processo completo de Business Intelligence**, da preparação dos dados à interpretação financeira, com testes reproduzíveis e comunicação clara das premissas.

## Navegação

1. [Problema e perguntas de negócio](#problema-e-perguntas-de-negócio)
2. [Visão Executiva](#1-visão-executiva)
3. [DRE Gerencial](#2-dre-gerencial)
4. [Simulador Financeiro What-If](#3-simulador-financeiro-what-if)
5. [Resultados e insights](#resultados-e-insights)
6. [Arquitetura e pipeline](#arquitetura-e-pipeline)
7. [Qualidade e validação](#qualidade-e-validação)
8. [Documentação e reprodução](#documentação-e-reprodução)
9. [Limitações e responsabilidade](#limitações-e-responsabilidade)

## 🌐 Dashboard Interativo

Acesse o relatório interativo da DRE WEG,
desenvolvido no Microsoft Power BI.

🔗 [Visualizar Dashboard no Power BI](https://app.powerbi.com/view?r=eyJrIjoiMGQwYTkyN2YtNmU5ZS00YjNlLTljMWItMmI2MTg0ZjBiNDEzIiwidCI6ImE0OTMxMGQ2LTIxNGUtNGJiNy04OTgzLWEwOWY0NTRlYzc4NSJ9)

## Problema e perguntas de negócio

Demonstrações financeiras públicas são ricas em informação, mas sua estrutura original exige tratamento, padronização e contextualização para facilitar a análise. O projeto busca responder:

- Como Receita, Resultado Bruto e EBIT evoluíram de 2022 a 2025?
- Como as margens se comportaram ao longo do período?
- Qual é a composição e a hierarquia das principais linhas da DRE?
- O que acontece com o EBIT quando Receita, Custos ou Despesas Operacionais variam?
- Como cenários favoráveis e adversos se comparam ao resultado real?

## Páginas do relatório

### 1. Visão Executiva

![Visão Executiva WEG](assets/images/02_visao_executiva_final_weg.png)

Concentra os indicadores financeiros e operacionais de maior interesse executivo, com seleção anual, evolução de resultados e margens, além de KPIs complementares como EBITDA, Margem EBITDA, ROIC, CAPEX e composição de receita por mercado. A página foi desenhada para leitura rápida e contextualizada.

### 2. DRE Gerencial

![DRE Gerencial WEG](assets/images/01_dre_gerencial_final_weg.png)

Organiza as contas da demonstração em uma visão gerencial, preservando a hierarquia e a ordem das linhas. Inclui **Análise Vertical (AV)**, para examinar a participação de cada linha na Receita, e **Análise Horizontal (AH)**, para comparar a evolução em relação ao período anterior. Indicadores e unidades são apresentados de forma explícita.

### 3. Simulador Financeiro What-If

![Simulador Financeiro WEG](assets/images/03_simulador_cenario_base_weg.png)

Permite alterar independentemente três direcionadores:

| Parâmetro | Interpretação |
|---|---|
| Receita | Variação percentual aplicada à Receita Real |
| Custos | Variação percentual aplicada aos Custos Reais |
| Despesas Operacionais | Variação percentual aplicada às Despesas Operacionais Reais |

Os resultados incluem **Receita Simulada, Resultado Bruto Simulado, EBIT Simulado, Margem Bruta, Margem EBIT e Impacto no EBIT**, além do gráfico **Real × Simulado**. Como Custos e Despesas Operacionais são armazenados com sinal negativo, aumentos nesses gastos reduzem os resultados simulados.

**Cenários validados para 2025:**

| Cenário | Receita | Custos | Despesas operacionais | EBIT simulado | Impacto no EBIT |
|---|---:|---:|---:|---:|---:|
| Base | 0% | 0% | 0% | R$ 8,00 bi | R$ 0,00 bi |
| Favorável | +10% | -10% | -10% | R$ 15,36 bi | +R$ 7,36 bi |
| Adverso | -10% | +10% | +10% | R$ 0,64 bi | -R$ 7,36 bi |

**Importante:** os cenários são exercícios de sensibilidade com premissas simplificadas. Não constituem projeções da companhia.

## Resultados e insights

### Indicadores anuais consolidados

| Ano | Receita | Resultado Bruto | EBIT | Margem Bruta | Margem EBIT |
|---:|---:|---:|---:|---:|---:|
| 2022 | R$ 29,90 bi | R$ 8,70 bi | R$ 5,05 bi | 29% | 17% |
| 2023 | R$ 32,50 bi | R$ 10,80 bi | R$ 6,46 bi | 33% | 20% |
| 2024 | R$ 37,99 bi | R$ 12,81 bi | R$ 7,69 bi | 34% | 20% |
| 2025 | R$ 40,80 bi | R$ 13,68 bi | R$ 8,00 bi | 34% | 20% |

*Valores monetários em bilhões de reais, arredondados conforme a apresentação do dashboard. Margens exibidas sem casas decimais.*

**Leituras principais:**

1. **Expansão da escala:** a Receita cresceu aproximadamente **36,5%** entre 2022 e 2025.
2. **Crescimento do resultado:** Resultado Bruto e EBIT avançaram aproximadamente **57,2%** e **58,4%**, respectivamente, acima do crescimento acumulado da Receita.
3. **Evolução das margens:** a Margem Bruta passou de aproximadamente **29% para 34%**; a Margem EBIT, de **17% para cerca de 20%**.
4. **Sensibilidade operacional:** os cenários combinados de 2025 mostram o impacto significativo de alterações simultâneas de Receita, Custos e Despesas no EBIT.

Essas observações descrevem os valores modelados e não estabelecem, isoladamente, causalidade econômica.

## Arquitetura e pipeline

### Modelo de dados

![Modelo de dados completo](assets/images/06_modelo_dados_weg.png)

O núcleo do modelo utiliza uma estrutura dimensional:

- `DimDate`: calendário e filtros de ano.
- `DimAccount`: códigos, descrições, hierarquia e ordem das contas da DRE.
- `FactFinancial`: valores financeiros, datas, contas e informações de origem.
- `KPI_WEG_Anual`: KPIs complementares, desconectados fisicamente e filtrados por ano com `TREATAS`.
- `Variação Receita`, `Variação Custos` e `Variação Despesas Operacionais`: tabelas desconectadas de parâmetros What-If.
- `Indicadores_Simulador`: eixo auxiliar para comparar Receita, Resultado Bruto e EBIT.

### Fluxo de transformação

```text
CSV públicos da CVM (DRE consolidada)
            ↓
Power Query: combinação, filtros, tipagem e padronização
            ↓
FactDRE_Staging
            ↓
DimDate + DimAccount + FactFinancial
            ↓
Medidas DAX + KPIs anuais via TREATAS + parâmetros What-If
            ↓
Visão Executiva | DRE Gerencial | Simulador
            ↓
QA matemático, temporal e documentação
```

**Tratamentos documentados:** leitura de CSV com delimitador `;`, 15 colunas e codificação Windows-1252; filtro da empresa `WEG S.A.`; manutenção do exercício `ÚLTIMO`; conversão de `VL_CONTA` com localidade `en-US`; calendário dinâmico; padronização de descrições de contas.

## Qualidade e validação

O simulador foi submetido a **14 testes**, todos aprovados no processo de QA do projeto:

| Grupo | Cobertura |
|---|---|
| Cenário-base | Igualdade entre valores reais e simulados com parâmetros em 0% |
| Testes individuais | Receita, Custos e Despesas Operacionais com variações positivas e negativas |
| Cenários combinados | Cenário favorável e adverso com três parâmetros simultâneos |
| Reversibilidade | Retorno ao cenário-base sem efeito residual |
| Validação temporal | Cenários-base de 2022, 2023, 2024 e 2025 |
| Teste fora de 2025 | Receita +10% em 2024, com recálculo sobre a base correta |

O QA verificou cálculos, margens, impacto no EBIT, comportamento dos filtros e coerência dos visuais. A linha percentual pode ultrapassar a escala visível do eixo secundário em cenários extremos; essa é uma limitação de apresentação, não uma falha matemática.

**[Consultar índice das evidências QA-01 a QA-14](evidence/qa/INDEX.md)**

## Documentação e reprodução

| Recurso | Conteúdo |
|---|---|
| [Data Dictionary](docs/technical/DATA_DICTIONARY.md) | Campos, tipos e significado das tabelas |
| [Data Sources](docs/technical/DATA_SOURCES.md) | Origem, escopo e limitações das fontes |
| [Transformation Log](docs/technical/TRANSFORMATION_LOG.md) | Etapas do Power Query |
| [Catálogo DAX](docs/technical/DAX_CATALOGO_FINAL.md) | Medidas centrais do simulador |
| [Consultas M](docs/power-query/) | Scripts de ingestão e modelagem |
| [Evidências DAX](evidence/dax/) | Capturas das medidas e validações |
| [Evolução visual](evidence/dashboard-development/) | Etapas de construção das páginas |
| [QA](evidence/qa/) | Evidências funcionais e temporais |

### Como reproduzir a solução

1. Obter os arquivos públicos da DRE consolidada correspondentes ao período analisado.
2. Ajustar **localmente** o caminho de entrada da consulta `FactDRE_Staging` para a pasta dos CSVs.
3. Executar as consultas M e validar os tipos, filtros e relacionamentos do modelo.
4. Configurar as medidas DAX e os parâmetros What-If conforme o catálogo e as evidências.
5. Comparar os resultados anuais com a tabela de referência acima.
6. Executar os cenários de QA antes de considerar a reprodução validada.

**Observação:** os arquivos documentais não substituem automaticamente um PBIX completo. A reprodução depende da configuração do ambiente Power BI e das fontes utilizadas.

## Tecnologias e competências demonstradas

`Power BI` · `Power Query (M)` · `DAX` · `Modelagem dimensional` · `TREATAS` · `What-If` · `Análise financeira` · `Reconciliação matemática` · `QA funcional` · `Documentação técnica` · `Figma`

## Limitações e responsabilidade

- A análise utiliza dados públicos e indicadores complementares organizados para fins educacionais.
- Os valores exibidos são arredondados; diferenças residuais podem surgir quando se recalcula a partir de números apresentados com duas casas.
- O simulador não considera elasticidade da demanda, câmbio, mix de produtos, capacidade produtiva, impostos, efeitos financeiros ou defasagens temporais.
- Os cenários não são forecast, valuation, recomendação de investimento ou guidance.
- A solução é independente e não possui vínculo oficial com a WEG.

## Autor

**Yanni Dhevictor Marinho**  
*Data & BI Analyst | Power BI | Business Systems*

## Licença, fontes e originalidade

O código e a documentação originais estão sob a [licença MIT](LICENSE). A licença não concede direitos sobre a marca, o logotipo ou dados de terceiros. Consulte também [NOTICE.md](NOTICE.md).

Este projeto foi desenvolvido como trabalho autoral de portfólio, com uso de ferramentas de IA como apoio à orientação técnica, revisão, organização documental e comunicação. As decisões de implementação e a validação dos resultados fazem parte do processo de desenvolvimento do projeto.

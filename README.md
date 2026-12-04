# WEG - DRE Gerencial e Simulador Financeiro no Power BI

Projeto independente de BI com dados financeiros públicos da WEG, cobrindo 2022-2025. A solução reúne Visão Executiva, DRE Gerencial e Simulador What-If.

> Material educacional e de portfólio. Não representa forecast, recomendação de investimento ou guidance da WEG.

## Visão Executiva
![Visão Executiva](assets/images/02_visao_executiva_final_weg.png)

## DRE Gerencial
![DRE Gerencial](assets/images/01_dre_gerencial_final_weg.png)

## Simulador Financeiro
![Simulador Financeiro](assets/images/03_simulador_cenario_base_weg.png)

## Modelo de dados
![Modelo de dados](assets/images/06_modelo_dados_weg.png)

## Resultados-base
| Ano | Receita | Resultado Bruto | EBIT | Margem Bruta | Margem EBIT |
|---:|---:|---:|---:|---:|---:|
| 2022 | R$ 29,90 bi | R$ 8,70 bi | R$ 5,05 bi | 29% | 17% |
| 2023 | R$ 32,50 bi | R$ 10,80 bi | R$ 6,46 bi | 33% | 20% |
| 2024 | R$ 37,99 bi | R$ 12,81 bi | R$ 7,69 bi | 34% | 20% |
| 2025 | R$ 40,80 bi | R$ 13,68 bi | R$ 8,00 bi | 34% | 20% |

## QA
14 testes funcionais e temporais aprovados, incluindo cenários-base, testes unitários, cenários combinados, retorno ao neutro e validação 2022-2025.

## Evidências de qualidade
- [Índice das evidências QA](evidence/qa/INDEX.md)
- 14 testes aprovados, cobrindo cenários unitários, combinados, retorno ao neutro e validação temporal.

## Conteúdo técnico
- `docs/power-query/`: sete consultas M separadas e ZIP completo.
- `docs/technical/TRANSFORMATION_LOG.md`: histórico das transformações.
- `docs/technical/DAX_CATALOGO_FINAL.md`: fórmulas centrais do simulador.
- `evidence/dax/`: evidências das medidas.
- `evidence/dashboard-development/`: evolução visual.

## Autor
**Yanni Dhevictor Marinho**  
Data & BI Analyst | Power BI | Business Systems

## Documentação técnica adicional
- [Data Dictionary](docs/technical/DATA_DICTIONARY.md)
- [Data Sources](docs/technical/DATA_SOURCES.md)
- [Transformation Log](docs/technical/TRANSFORMATION_LOG.md)
- [Catálogo DAX](docs/technical/DAX_CATALOGO_FINAL.md)

## Licença e marcas
O código e a documentação originais estão sob a licença MIT. A licença não concede direitos sobre a marca, o logotipo ou os dados de terceiros. Consulte [LICENSE](LICENSE) e [NOTICE.md](NOTICE.md).

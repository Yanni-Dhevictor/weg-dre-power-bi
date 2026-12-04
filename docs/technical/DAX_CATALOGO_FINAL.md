# Catálogo DAX final

```DAX
Receita Simulada = [Receita] * (1 + [Valor Variação Receita])
Custos Simulados = [Custos] * (1 + [Valor Variação Custos])
Resultado Bruto Simulado = [Receita Simulada] + [Custos Simulados]
Despesas Operacionais Simuladas = [Despesas Operacionais] * (1 + [Valor Variação Despesas Operacionais])
EBIT Simulado = [Resultado Bruto Simulado] + [Despesas Operacionais Simuladas]
Impacto no EBIT = [EBIT Simulado] - [EBIT]
Margem Bruta Simulada = DIVIDE([Resultado Bruto Simulado], [Receita Simulada])
Margem EBIT Simulada = DIVIDE([EBIT Simulado], [Receita Simulada])
```

Custos e Despesas Operacionais são armazenados com sinal negativo; por isso, Resultado Bruto e EBIT utilizam adição. As demais medidas e validações estão preservadas em `evidence/dax/`.

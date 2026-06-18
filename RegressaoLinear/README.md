# 📉 Regressão Linear Simples — Modelagem Preditiva do Zero (From Scratch)

## 📌 Visão Geral do Projeto
Este repositório contém a implementação matemática nativa de um modelo de **Regressão Linear Simples** voltado para a previsão de tendências contínuas. Desenvolvido inteiramente em **Python** e **NumPy**, o projeto descarta frameworks automatizados de Machine Learning, focando na codificação manual de equações estatísticas de mínimos quadrados. O classificador foi validado utilizando dois cenários de precificação imobiliária baseados na correlação entre a área útil de um imóvel e o seu valor venal de mercado.

---

## 🎯 Objetivos Acadêmicos
* **Modelagem de Relações Contínuas:** Compreender a dinâmica matemática de causa e efeito entre uma variável preditora independente ($X$) e uma variável alvo dependente ($y$).
* **Análise de Variância Descritiva:** Implementar algoritmos estatísticos manuais para medir o grau de dispersão e o nível de aderência da reta de regressão aos dados reais.
* **Engenharia Analítica:** Estruturar pipelines de computação vetorizada para processamento de bases de dados massivas de mercado (como o dataset *King County*).

---

## 🧠 Formulação Matemática & Mapeamento Estatístico

O modelo estabelece uma função linear que minimiza a soma dos quadrados dos resíduos (erros de previsão) através dos seguintes conceitos centrais:

1. **Equação Fundamental da Reta:** $$y = a + bx$$
   Onde **$b$** representa o coeficiente angular (inclinação da reta, indicando o impacto de $X$ sobre $y$) e **$a$** representa o intercepto (coeficiente linear, ponto onde a reta cruza o eixo vertical).

2. **Coeficiente de Correlação de Pearson ($r$):** Métrica que quantifica a força e a direção da relação linear entre duas variáveis, variando num intervalo de $-1$ a $1$.

3. **Coeficiente de Determinação ($R^2$):** Coeficiente estatístico que mensura a proporção da variância da variável dependente que é explicável pelo modelo linear desenvolvido, servindo como indicador de qualidade do ajuste (*goodness of fit*).

---

## 💻 Estrutura da Implementação & Validação
A arquitetura do código executa as seguintes fases operacionais sequenciais:
* **Ingestão Vetorizada:** Carregamento de arrays matriciais e leitura de arquivos estruturados através de computação científica de baixo nível com o NumPy.
* **Cômputo Estatístico Manual:** Cálculo iterativo e isolado de médias aritméticas, covariâncias e somatórios de desvios para a extração analítica dos coeficientes $a$ e $b$.
* **Pipeline de Inferência:** Geração das estimativas de preços preditos sobre a distribuição amostral.
* **Validação Gráfica:** Construção de gráficos de dispersão (*Scatter Plots*) com a sobreposição da linha de tendência ajustada via Matplotlib.

---

## 📊 Estrutura dos Datasets Aplicados

O framework experimental foi validado sob duas bases de dados distintas:
1. **Dataset Sintético de Teste:** Base simplificada para validação inicial da lógica matemática de cálculo da reta.
2. **Dataset Comercial Real (`kc_house_data`):** Amostra de larga escala do mercado imobiliário do condado de King County (EUA), contendo dados complexos de precificação habitacional.

### Atributos Mapeados no Pipeline:
* **Área Útil / Tamanho ($X$):** Variável preditora independente (m² ou sqft).
* **Preço do Imóvel ($y$):** Variável alvo dependente (Valor de mercado).

### 🔍 Amostra Estruturada da Modelagem:
```markdown
| Dimensão / Área (X) | Preço Estimado (y) |
| :-----------------: | :----------------: |
|        70.5         |     350000.00      |
|        120.2        |     580000.00      |
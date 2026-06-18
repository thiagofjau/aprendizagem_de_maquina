# 📊 Regressão Linear Múltipla — Solução Analítica via Equação Normal (From Scratch)

## 📌 Visão Geral do Projeto
Este repositório contém a implementação analítica nativa de um modelo de **Regressão Linear Múltipla** voltado para a previsão de variáveis contínuas sob cenários de alta dimensionalidade. Desenvolvido inteiramente em **Python**, **NumPy** e **Pandas**, o projeto descarta frameworks de otimização iterativa (como o Gradiente Descendente), utilizando em seu lugar a **Equação Normal** para computar de forma direta e exata os coeficientes globais de mínimos quadrados. O modelo foi validado utilizando a base de dados real de King County (EUA) para estimar o valor venal de imóveis com base em múltiplos preditores estruturais simultâneos.

---

## 🎯 Objetivos Acadêmicos
* **Modelagem Multivariada:** Compreender como expandir a modelagem linear para capturar a influência simultânea de múltiplos atributos preditores (*features*) sobre uma variável alvo.
* **Resolução Analítica Direta:** Dominar o uso da Equação Normal como uma alternativa matemática exata para o cálculo de parâmetros sem a necessidade de loops de treinamento ou ajustes de taxa de aprendizado.
* **Álgebra Linear Computacional:** Implementar pipelines baseados puramente em operações matriciais de alta performance (transposição, inversão e multiplicação de tensores).

---

## 🧠 Formulação Matemática & Álgebra Matricial

Diferente da regressão simples, a variante múltipla projeta um hiperplano multidimensional definido pela equação:

$$y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_n x_n$$

Onde $\beta_0$ representa o intercepto e os demais coeficientes ($\beta_n$) indicam o peso e a inclinação de cada característica em relação ao preço final.

### A Equação Normal:
Para encontrar o vetor de pesos ótimos $\beta$ sem iterar, resolvemos o sistema matricial de mínimos quadrados ordinários por meio da relação:

$$\beta = (X^T X)^{-1} X^T Y$$

* **$X^T$:** Matriz transposta das variáveis preditoras.
* **$(X^T X)^{-1}$:** Matriz inversa do produto escalar das características, exigindo que a matriz resultante seja não singular (determinante diferente de zero).
* **$Y$:** Vetor coluna contendo a variável dependente alvo (Preço).

---

## 💻 Estrutura da Implementação
A arquitetura do pipeline executa as seguintes etapas lineares:
* **Ingestão e Filtragem Estruturada:** Leitura da base com Pandas e NumPy, isolando os atributos preditores de interesse e o vetor alvo.
* **Injeção do Termo de Bias:** Adição manual de uma coluna preenchida com valores `1` à matriz de características $X$, permitindo o cálculo integrado do intercepto ($\beta_0$) na operação matricial.
* **Resolução do Sistema:** Execução da Equação Normal utilizando módulos de álgebra linear do NumPy (`np.linalg`).
* **Inferência & Auditoria:** Submissão de novas instâncias habitacionais ao vetor de pesos calculado e comparação direta entre as estimativas geradas e os preços reais de mercado.

---

## 📊 Estrutura do Dataset (King County)
O modelo processa registros do mercado imobiliário mapeando as seguintes dimensões estruturais:

| Atributo / Feature | Descrição do Preditor | Tipo de Dado |
| :--- | :--- | :--- |
| **Bedrooms** | Quantidade de quartos do imóvel | Inteiro |
| **Bathrooms** | Quantidade de banheiros / lavabos | Decimal / Float |
| **Sqft Living** | Área útil construída (pés quadrados) | Decimal / Float |
| **Sqft Lot** | Área total do terreno | Decimal / Float |
| **Condition** | Índice de conservação estrutural da casa | Inteiro |
| **Sqft Above** | Área útil localizada acima do nível do solo | Decimal / Float |
| **Sqft Living15** | Média da área útil dos 15 vizinhos mais próximos | Decimal / Float |
| **Price (Target)** | Valor final de venda do imóvel | Valor Contínuo |

### 🔍 Amostra Estruturada da Modelagem Tabular:
```markdown
| Quartos | Banheiros | Área Útil (sqft) | Condição | Preço Real (Target) |
| :-----: | :-------: | :--------------: | :------: | :-----------------: |
|    3    |   2.25    |       2570       |    3     |      538000.00      |
|    4    |   3.00       |       1960       |    5     |      604000.00      |
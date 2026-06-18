# 📈 Regressão Logística — Classificação Probabilística Binária do Zero (From Scratch)

## 📌 Visão Geral do Projeto
Este repositório apresenta a implementação matemática nativa de um modelo de **Regressão Logística** voltado para a resolução de problemas de classificação binária. Desenvolvido puramente em **Python** e **NumPy**, o projeto descarta frameworks de prateleira (como Scikit-Learn) para mapear de forma analítica o comportamento e a probabilidade de sobrevivência dos passageiros do desastre do *Titanic*. O pipeline cobre desde a higienização de dados brutos até a otimização de parâmetros via Entropia Cruzada Binária e Gradiente Descendente.

---

## 🎯 Objetivos Acadêmicos
* **Mapeamento Probabilístico:** Compreender a transição conceitual entre previsões numéricas contínuas (Regressão Linear) e estimativas de probabilidade categórica delimitadas.
* **Otimização Supervisionada:** Implementar o cálculo manual da função de perda *Log Loss* e o ajuste iterativo de pesos via derivadas parciais.
* **Tratamento Estatístico de Sinais:** Construir pipelines de imputação por tendência central, normalização e engenharia de atributos de baixo nível.

---

## 🧠 Formulação Matemática & Engenharia de Otimização

O classificador logístico estima a probabilidade de uma instância pertencer à classe positiva ($1$) mapeando a combinação linear de atributos através de uma função de esmagamento (*squashing function*):

1. **A Função Sigmóide ($\sigma$):**
   Transforma qualquer valor real de score ($z$) em um intervalo estrito de probabilidade entre $0$ e $1$:
   $$\sigma(z) = \frac{1}{1 + e^{-z}}$$

2. **Função de Custo — Binary Cross Entropy (Log Loss):**
   Mede a penalidade do modelo comparando a distribuição de probabilidade prevista ($y_{pred}$) com o rótulo binário real ($y_{real}$). Erros em previsões feitas com alta confiança são severamente penalizados:
   $$J(W) = -\frac{1}{m} \sum \left[ y_{real} \log(y_{pred}) + (1 - y_{real}) \log(1 - y_{pred}) \right]$$

3. **Otimização via Gradient Descent:**
   Ajuste iterativo do vetor de coeficientes ($\beta$) na direção oposta ao vetor gradiente da função de custo, minimizando o erro global a cada época de treinamento.

---

## 💻 Estrutura da Implementação
A arquitetura do código executa o pipeline analítico estruturado abaixo:
* **Ingestão Nativa:** Parsing de dados brutos utilizando o módulo `csv.DictReader` para manipulação flexível baseada em mapeamento de chaves.
* **Sanitização de Atributos:** Identificação de registros nulos e preenchimento estatístico pela média aritmética da coluna (*imputation*), seguido por codificação numérica de variáveis textuais.
* **Padronização e Bias:** Escalonamento dos dados para mitigar disparidades de magnitude e injeção manual da coluna de intercepto ($\beta_0$).
* **Loop de Treinamento:** Avaliação da Sigmóide, cálculo da taxa de erro (*Log Loss*) e retropropagação do sinal de correção para atualização dos pesos.
* **Limiar de Decisão (*Decision Threshold*):** Aplicação do ponto de corte estrito a 50%:
  $$\hat{y} = \begin{cases} 1, & \text{se } \sigma(z) \ge 0.5 \\ 0, & \text{se } \sigma(z) < 0.5 \end{cases}$$

---

## 📊 Estrutura do Dataset (Titanic)
O modelo processa o espaço amostral avaliando as seguintes variáveis preditoras:

| Atributo / Feature | Descrição do Campo | Tipo de Dado |
| :--- | :--- | :--- |
| **Pclass** | Classe socioeconômica da passagem (1ª, 2ª ou 3ª) | Inteiro |
| **Sex** | Gênero biológico do passageiro | Categórico / Numérico |
| **Age** | Idade cronológica (Imputada pela média em caso de ausência) | Decimal / Float |
| **SibSp** | Volume de irmãos ou cônjuges a bordo | Inteiro |
| **Parch** | Volume de pais ou filhos a bordo | Inteiro |
| **Fare** | Tarifa monetária paga pelo bilhete | Decimal / Float |
| **Survived (Target)** | Indicador final de sobrevivência | Binário (0 = Não / 1 = Sim) |

### 🔍 Amostra Estruturada da Modelagem:
```markdown
| Classe | Sexo (Codificado) | Idade | Tarifa (Fare) | Survived (Target) |
| :----: | :---------------: | :---: | :-----------: | :---------------: |
|   1    |         0         | 29.0  |    211.33     |         1         |
|   3    |         1         | 22.0  |     7.25      |         0         |
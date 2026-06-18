# 🧬 K-Nearest Neighbors (KNN) — Classificação Supervisionada do Zero (From Scratch)

## 📌 Visão Geral do Projeto
Este repositório contém a implementação nativa do algoritmo **K-Nearest Neighbors (KNN)** para problemas de classificação supervisionada. Desenvolvido de forma puramente analítica em **Python** e **NumPy**, o projeto dispensa frameworks de Machine Learning de caixa-preta (como Scikit-Learn). O modelo foi aplicado no contexto de saúde e bioinformática, analisando características geométricas e morfológicas de tumores para classificá-los de forma preditiva entre benignos e malignos.

---

## 🎯 Objetivos Acadêmicos
* **Mapeamento por Proximidade:** Compreender a mecânica de aprendizado baseado em instâncias (*lazy learning*), onde a inferência é feita sob demanda.
* **Métrica de Similaridade:** Implementar cálculos de distância vetorial para mensurar de forma quantitativa a proximidade entre amostras no espaço de características.
* **Otimização de Hiperparâmetros:** Analisar o impacto do valor de $K$ (número de vizinhos) e o comportamento do critério de votação majoritária no limiar de decisão.

---

## 🧠 Engenharia Algorítmica & Matemática Aplicada

O KNN classifica uma nova instância calculando o seu grau de semelhança com o conjunto histórico por meio dos seguintes passos:

1. **Cálculo de Distância Euclidiana:** Determinação da menor distância em linha reta entre o vetor da nova amostra e todas as amostras de treino no plano bidimensional.
2. **Ordenação e Filtragem:** Indexação crescente das distâncias calculadas e isolamento dos $K$ vetores mais próximos.
3. **Votação Majoritária:** Contagem de frequência das classes dos $K$ vizinhos utilizando a estrutura analítica `Counter`. A classe predominante determina o rótulo do novo elemento.

### Especificações do Caso de Teste:
* **Hiperparâmetro $K$:** 5 vizinhos.
* **Instância de Validação:** Entrada sintética (Tamanho: 5.5 cm, Textura: 6.0) submetida ao classificador para diagnóstico automático.

---

## 💻 Estrutura da Implementação
O fluxo de desenvolvimento do pipeline executa as seguintes etapas lineares:
* **Ingestão e Parsing:** Leitura do arquivo `CSV` e armazenamento matricial dos atributos e vetores de classes via NumPy.
* **Mecanismo de Busca Vetorizado:** Varredura matricial e cálculo simultâneo de distâncias para otimizar o tempo de execução.
* **Pipeline de Decisão:** Algoritmo de ordenação top-$K$ e cômputo do voto majoritário.
* **Renderização Cartesiana:** Geração de gráficos de dispersão (*Scatter Plots*) que destacam as fronteiras de classe, a nova amostra e os 5 vizinhos que definiram a predição.

---

## 📊 Modelagem do Dataset
O conjunto de dados simula uma matriz de biópsia diagnóstica:

| Atributo / Target | Descrição da Característica | Tipo de Dado |
| :--- | :--- | :--- |
| **Tamanho** | Diâmetro estimado do tumor (cm) | Decimal / Float |
| **Textura** | Pontuação de rugosidade e irregularidade da superfície | Decimal / Float |
| **Classe (Target)** | Diagnóstico patológico | Binário (0 = Benigno / 1 = Maligno) |

### 🔍 Amostra Estruturada dos Dados:
```markdown
| Tamanho (cm) | Textura | Classe (Target) |
| :----------: | :-----: | :-------------: |
|     2.5      |   3.1   |        0        |
|     4.0      |   4.5   |        0        |
|     6.5      |   8.5   |        1        |
|     8.2      |   9.5   |        1        |
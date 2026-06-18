# 🌳 Árvore de Decisão — Classificação do Zero (From Scratch)

## 📌 Visão Geral do Projeto
Este repositório contém a implementação completa de um algoritmo de **Árvore de Decisão** voltado para problemas de classificação. Desenvolvido de forma puramente analítica em **Python** e **NumPy**, o projeto dispensa o uso de frameworks ou bibliotecas prontas de Machine Learning (como Scikit-Learn), focando na compreensão profunda das estruturas matemáticas subjacentes e da lógica de divisão recursiva.

O modelo analisa o comportamento de consumidores com base em variáveis socioeconômicas (Idade e Salário) para prever a tomada de decisão final quanto à compra de um produto.

---

## 🎯 Objetivos
* **Mapeamento Lógico:** Compreender o fluxo de decisões binárias e a construção recursiva da estrutura de nós (raiz, internos e folhas).
* **Domínio Matemático:** Implementar os cálculos estatísticos de entropia e ganho de informação para particionamento otimizado de dados.
* **Análise Visual:** Plotar e interpretar graficamente a fronteira de decisão gerada sobre o espaço amostral, avaliando o comportamento do classificador.

---

## 🧠 Fundamentos Conceituais & Matemática Aplicada
A árvore de decisão segmenta o espaço de características dividindo os dados em subconjuntos cada vez mais puros. Os pilares dessa dinâmica são:

1. **Entropia ($H$):** Métrica que mensura o nível de desordem ou impureza de um conjunto de dados.
2. **Ganho de Informação ($IG$):** Diferença de entropia antes e depois de uma divisão baseada em um atributo, servindo como critério de escolha para o melhor ponto de corte.
3. **Critérios de Parada:** Parâmetros definidos para frear o crescimento recursivo (como profundidade máxima e pureza total), evitando o fenómeno de *overfitting*.

---

## 💻 Estrutura da Implementação
A arquitetura do código foi estruturada nas seguintes etapas lineares:
* **Ingestão e Tratamento:** Leitura de bases em formato `CSV`, isolamento de preditores (atributos) e vetorização da variável dependente (alvo).
* **Construção Recursiva:** Algoritmo recursivo que encontra o melhor par (atributo/limiar) por meio do maior ganho de informação e gera os nós filhos.
* **Mecanismo de Predição:** Navegação na árvore gerada partindo do nó raiz até a classificação final nas folhas.
* **Mapeamento Espacial:** Geração de malhas densas de predição para plotagem e identificação gráfica dos limites de classificação.

---

## 📊 Modelagem do Dataset
O conjunto de dados simula uma matriz de conversão de leads comerciais:

| Métrica / Atributo | Descrição do Campo | Tipo de Dado |
| :--- | :--- | :--- |
| **Idade** | Idade biológica do lead | Inteiro |
| **Salário** | Renda mensal estimada do cliente | Decimal / Float |
| **Compra (Target)** | Status de aquisição do produto | Binário (0 = Não / 1 = Sim) |

### 🔍 Amostra Estruturada dos Dados:
```markdown
| Idade | Salário (R$) | Compra (Target) |
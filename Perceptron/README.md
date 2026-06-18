# ➗ Perceptron — Fundamentos de Redes Neurais do Zero (From Scratch)

## 📌 Visão Geral do Projeto
Este repositório contém a implementação nativa e o framework experimental do **Perceptron**, a unidade fundamental das arquiteturas de Redes Neurais Artificiais. Desenvolvido inteiramente em **Python** e **NumPy**, o projeto aborda o algoritmo de aprendizado supervisionado para classificação binária. O escopo foca na análise matemática do ajuste de pesos sinápticos e mapeia empiricamente a capacidade de convergência do modelo sob diferentes hiperparâmetros e restrições de separabilidade geométrica.

---

## 🎯 Objetivos Acadêmicos
* **Compreensão do Neurônio Artificial:** Dominar os conceitos de soma ponderada, viés (*bias*) e funções de ativação do tipo degrau (função sinal).
* **Análise de Separabilidade Linear:** Avaliar o comportamento do classificador frente a espaços amostrais linearmente separáveis e mapear as suas limitações estruturais em cenários não lineares.
* **Tuning de Hiperparâmetros:** Investigar o impacto da taxa de aprendizado (*Learning Rate*) e do volume de épocas na estabilidade e velocidade de convergência dos pesos.

---

## 🧠 Dinâmica Matemática & Fluxo de Aprendizado

O Perceptron atua como um classificador linear que mapeia um vetor de entrada para um rótulo binário ($-1$ ou $1$) através dos seguintes pilares:

1. **Soma Ponderada & Bias:** Multiplicação matricial dos atributos de entrada pelos seus respectivos pesos combinada com o termo de inclinação: 
   $$z = \sum (X_i \cdot W_i) + b$$
2. **Função de Ativação (Sinal):** Aplicação do limiar onde valores $\ge 0$ retornam $1$ e valores $< 0$ retornam $-1$.
3. **Regra de Atualização Hebbiana:** Os pesos só sofrem ajuste em caso de erro de classificação, sendo corrigidos na direção do vetor da amostra ponderado pela taxa de aprendizado ($\eta$):
   $$W = W + \eta \cdot (y_{real} - y_{pred}) \cdot X$$

---

## 💻 Grade de Experimentos Teóricos

O algoritmo foi submetido a três cenários analíticos para avaliar a rigidez do seu hiperplano de decisão:

### 1. Dataset 1 — Espaço Linearmente Separável ($X_1, X_2 \rightarrow \text{Label}$)
* **Comportamento:** Convergência rápida e estabilização completa do vetor de erro. O modelo determina com precisão uma reta ortogonal separando as duas classes no plano cartesiano.

### 2. Dataset 2 — Espaço Não Linearmente Separável ($X_1, X_2 \rightarrow \text{Label}$)
* **Comportamento:** Falha de convergência com oscilação contínua dos pesos. O experimento valida empiricamente a limitação histórica do Perceptron simples em resolver problemas complexos (como o operador lógico XOR).

### 3. Dataset 3 — Avaliação de Sensibilidade de Hiperparâmetros ($X_1 \dots X_{10} \rightarrow \text{Label}$)
Análise multidimensional baseada na variação controlada de 6 cenários estruturais:

| Cenário | Taxa de Aprendizado ($\eta$) | Limite de Épocas | Foco Analítico |
| :---: | :---: | :---: | :--- |
| **1 / 2** | `0.1` | 100 / 200 | Avaliação de convergência agressiva e velocidade de ajuste. |
| **3 / 4** | `0.001` | 100 / 200 | Análise de estabilização conservadora de passos finos. |
| **5 / 6** | `0.0001` | 100 / 200 | Investigação de subajuste (*underfitting*) por passo infinitesimal. |

---

## 📊 Estrutura Geral dos Dados
Os datasets bidimensionais base do projeto operam sob a seguinte convenção:

| Atributo | Descrição da Variável | Tipo de Dado |
| :--- | :--- | :--- |
| **X1** | Coordenada do atributo preditor horizontal | Decimal / Float |
| **X2** | Coordenada do atributo preditor vertical | Decimal / Float |
| **Label (Target)** | Classe binária de saída | Numérico (`1` ou `-1`) |

### 🔍 Amostra Estruturada (Cenários 1 e 2):
```markdown
|   X1    |   X2    | Label (Target) |
| :-----: | :-----: | :------------: |
|  0.45   |  1.23   |       1        |
| -0.12   |  0.89   |      -1        |
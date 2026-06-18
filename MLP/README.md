# 🧠 Multi-Layer Perceptron (MLP) — Classificação Não Linear com PyTorch

## 📌 Visão Geral do Projeto
Este repositório apresenta o desenvolvimento de uma Rede Neural Artificial profunda do tipo **Multi-Layer Perceptron (MLP)** para resolução de problemas de classificação binária em espaços bidimensionais não lineares. Abandonando as abordagens estritamente matriciais manuais, este projeto faz uso do ecossistema **PyTorch** para construir, treinar e validar a arquitetura profunda, mapeando dinamicamente as curvas de aprendizado e as fronteiras de decisão complexas geradas pelas camadas ocultas.

---

## 🎯 Objetivos Acadêmicos
* **Abstração de Deep Learning:** Dominar a construção de grafos de computação e fluxos de tensores utilizando o framework PyTorch.
* **Mapeamento Não Linear:** Compreender como a combinação de múltiplas camadas ocultas e funções de ativação permite segregar dados que não são linearmente separáveis.
* **Regularização e Otimização:** Aplicar técnicas modernas de prevenção ao *overfitting* (como Dropout) e algoritmos avançados de descida de gradiente estocástica.

---

## 📐 Arquitetura Teórica & Parâmetros da Rede

A topologia da rede foi projetada de forma profunda para garantir alta capacidade de representação matemática, distribuindo-se na seguinte estrutura sequencial:

* **Camada de Entrada:** 2 Neurônios (Correspondentes às coordenadas espaciais $x_1$ e $x_2$).
* **Camadas Ocultas (Dense Blocks):**
  * **Oculta 1:** 50 Neurônios + Ativação **ReLU**
  * **Oculta 2:** 128 Neurônios + Ativação **ReLU** + **Dropout (10%)**
  * **Oculta 3:** 64 Neurônios + Ativação **ReLU**
  * **Oculta 4:** 4 Neurônios + Ativação **ReLU**
* **Camada de Saída:** 1 Neurônio (Previsão de probabilidade da classe).

### Hiperparâmetros de Treinamento:
* **Otimizador:** Adam *(Adaptive Moment Estimation)*
* **Taxa de Aprendizado (Learning Rate):** 0.001
* **Mecanismo de Regularização:** Dropout estrutural ($p = 0.1$) e estratégias de *Early Stopping*.

---

## 💻 Estrutura da Implementação
O pipeline de execução contido no ambiente está segmentado nas seguintes fases:
* **Pipeline de Tensores:** Ingestão dos dados via NumPy, conversão e carregamento para estruturas de Tensores nativos do PyTorch (`torch.Tensor`).
* **Modelagem de Grafos:** Definição da arquitetura estendendo a classe base `nn.Module` do PyTorch.
* **Ciclo de Otimização (Training Loop):** * Execução do fluxo de *Forward Propagation*.
  * Cômputo da função de perda (*Loss Function*).
  * Disparo do algoritmo de retropropagação (*Backpropagation*) para cálculo de gradientes.
  * Atualização dos pesos sinápticos via otimizador Adam.
* **Mapeamento de Métricas:** Renderização dos históricos de convergência de erro (*Loss*) e acurácia, culminando na plotagem bidimensional da fronteira de decisão.

---

## 📊 Modelagem do Dataset
O conjunto de dados mapeia coordenadas cartesianas contínuas com rótulos binários:

| Atributo / Coordenada | Descrição da Variável | Tipo de Dado |
| :--- | :--- | :--- |
| **x1** | Eixo de projeção horizontal | Decimal / Float |
| **x2** | Eixo de projeção vertical | Decimal / Float |
| **Classe (Target)** | Rótulo mapeado (Convertido de [-1, 1] para [0, 1]) | Binário (0 ou 1) |

### 🔍 Amostra Estruturada dos Dados:
```markdown
|   x1    |   x2    | Classe (Target) |
| :-----: | :-----: | :-------------: |
|  0.16   |  0.55   |        1        |
|  0.99   | -0.12   |        0        |
| -0.57   |  0.54   |        1        |
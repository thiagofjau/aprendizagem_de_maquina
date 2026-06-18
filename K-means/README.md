# 📈 K-Means Clustering — Segmentação de Dados do Zero (From Scratch)

## 📌 Visão Geral do Projeto
Este repositório apresenta a implementação nativa do algoritmo **K-means** para agrupamento de dados (*Clustering*). Desenvolvido puramente em **Python** e **NumPy**, o projeto aborda o paradigma de **Aprendizado Não Supervisionado**, aplicando-o na segmentação de perfis de consumidores com base em métricas reais de comportamento de compra, sem a necessidade de rótulos (*labels*) previamente definidos.

---

## 🎯 Objetivos Acadêmicos
* **Exploração Não Supervisionada:** Compreender como algoritmos conseguem detetar e agrupar padrões ocultos em estruturas de dados de forma autónoma.
* **Mecanização Algorítmica:** Construir o pipeline iterativo do K-means, controlando as etapas de inicialização, atribuição de proximidade e atualização geométrica.
* **Análise Espacial:** Avaliar a dispersão dos dados e a convergência dos centróides através de representações cartesianas bidimensionais.

---

## 🧠 Lógica e Matemática do Algoritmo

O K-means opera de forma iterativa minimizando a variância interna dos clusters através dos seguintes fundamentos:

1. **Distância Euclidiana:** Métrica geométrica utilizada para calcular a similaridade entre cada amostra e os centros dos agrupamentos.
2. **Atualização por Centroide:** Mapeamento do novo centro de massa de cada grupo através do cálculo da média vetorial dos pontos atribuídos a ele.
3. **Critério de Convergência:** O algoritmo cessa a sua execução recursiva ao atingir a estabilidade geométrica dos centróides ou ao alcançar o limite de iterações parametrizado.

### Configurações de Execução:
* **Hiperparâmetro $K$:** 3 Clusters (Segmentos)
* **Critério de Parada:** Estabilização ou teto de 100 iterações.

---

## 💻 Estrutura da Implementação
A arquitetura do notebook executa o fluxo analítico abaixo:
* **Ingestão Numérica:** Leitura e vetorização do arquivo `CSV` em estruturas matemáticas multidimensionais utilizando o NumPy.
* **Inicialização Estocástica:** Seleção aleatória das coordenadas iniciais para os $K$ centróides.
* **Loop de Otimização:** * Associação de cada cliente ao centróide de menor distância.
  * Recálculo posicional dos centróides com base nas coordenadas médias dos nós filhos.
* **Mapeamento de Resultados:** Plotagem de gráficos de dispersão (*Scatter Plots*) diferenciando os grupos por paletas de cores e destacando as coordenadas finais dos centróides.

---

## 📊 Modelagem do Dataset
A base de dados mapeia indicadores quantitativos de comportamento financeiro de clientes:

| Atributo | Descrição da Métrica | Tipo de Dado |
| :--- | :--- | :--- |
| **Frequência de Compras** | Média de transações realizadas no mês | Decimal / Float |
| **Ticket Médio** | Valor médio gasto por pedido (R$) | Decimal / Float |

### 🔍 Amostra Estruturada dos Dados:
```markdown
| Frequência de Compras | Ticket Médio (R$) |
| :------------------: | :---------------: |
|         2.39         |       78.61       |
|         2.51         |       95.23       |
|         1.81         |       77.65       |
|         3.26         |       87.67       |
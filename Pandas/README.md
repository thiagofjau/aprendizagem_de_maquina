# 🐼 Pandas — Manipulação Avançada & Análise Exploratória de Dados (EDA)

## 📌 Visão Geral do Projeto
Este repositório é dedicado ao domínio prático da biblioteca **Pandas**, a ferramenta padrão de mercado para engenharia, manipulação e análise exploratória de dados (*EDA*) em Python. O projeto aborda desde a estruturação de objetos unidimensionais e tabulares até o processamento analítico do histórico real do *Titanic*, aplicando queries complexas, indexação condicional e extração de propriedades estatísticas descritivas necessárias para pipelines de Machine Learning.

---

## 🎯 Objetivos Acadêmicos
* **Domínio de Estruturas Nativas:** Compreender a representação interna e a diferença operacional entre vetores indexados (*Series*) e matrizes tabulares (*DataFrames*).
* **Ingestão Remota de Dados:** Implementar o consumo automatizado de grandes volumes de dados armazenados localmente ou distribuídos em servidores web via requisições HTTP.
* **Exploração Científica (EDA):** Desenvolver a habilidade de auditar datasets, identificando tipos primitivos de dados, distribuições estatísticas, anomalias e padrões comportamentais entre variáveis.

---

## 💻 Arquitetura dos Conteúdos Técnicos

### 1. Modelagem Estrutural
* **Series:** Construção e indexação de estruturas de dados unidimensionais homogéneas (ex: vetor analítico de notas escolares).
* **DataFrames:** Estruturação de tabelas bidimensionais heterogéneas a partir de dicionários Python, manipulando coleções de atributos (Nome, Idade, Notas, Status de Aprovação).

### 2. Ingestão & Parsing
* **Método `read_csv`:** Consumo de arquivos de texto delimitados carregados diretamente através de URLs dinâmicas e endpoints externos, integrando os dados ao fluxo do Jupyter Notebook.

### 3. Operações de Query & Filtragem Binária
* **Seleção Vetorizada:** Isolamento de fatias (*slices*) de dados por colunas específicas ou blocos de atributos.
* **Máscaras Booleanas:** Filtros condicionais baseados em álgebra booleana e operadores lógicos (ex: isolamento de amostras com critérios como `Idade > 60` ou intersecções complexas como `Gênero == Feminino` $\land$ `Classe == 1` $\land$ `Sobreviveu == 1`).

---

## 📊 Modelagem do Dataset (Titanic)
O ecossistema exploratório utiliza os seguintes atributos estruturais para mapear a demografia do desastre:

| Atributo Analisado | Significado do Campo | Tipo de Dado |
| :--- | :--- | :--- |
| **PassengerId** | Identificador único do passageiro | Inteiro |
| **Name** | Nome completo do tripulante | Texto / String |
| **Sex** | Gênero biológico registrado | Categórico |
| **Age** | Idade cronológica do passageiro | Decimal / Float |
| **Pclass** | Classe de acomodação e nível social (1ª, 2ª, 3ª) | Inteiro |
| **Fare** | Preço pago pela passagem | Decimal / Float |
| **Embarked** | Porto de embarque do passageiro | Categórico |
| **Survived (Target)** | Indicador binário de sobrevivência | Binário (0 ou 1) |

### 🔍 Amostra Estruturada dos Dados:
```markdown
| Nome                          | Sexo   | Idade | Classe | Sobreviveu |
| :---------------------------- | :----: | :---: | :----: | :--------: |
| Allen, Miss. Elisabeth Walton | female |  29   |   1    |     1      |
| Allison, Mr. Hudson Joshua    |  male  |  30   |   1    |     0      |
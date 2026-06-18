# 📊 Matriz de Confusão & Regressão Logística — Avaliação de Classificadores do Zero

## 📌 Visão Geral do Projeto
Este repositório apresenta a implementação nativa de um pipeline de classificação baseado em **Regressão Logística** e um sistema completo de auditoria estatística via **Matriz de Confusão**. Desenvolvido inteiramente em **Python** e **NumPy**, o projeto utiliza o clássico conjunto de dados do *Titanic* para prever a taxa de sobrevivência dos passageiros a partir de variáveis socioeconômicas e demográficas, focando na extração analítica de métricas de desempenho avançadas sem o uso de frameworks prontos.

---

## 🎯 Objetivos Acadêmicos
* **Tratamento de Dados Brutos:** Implementar pipelines de higienização, imputação de valores ausentes e normalização de recursos quantitativos.
* **Modelagem Probabilística:** Compreender o funcionamento do algoritmo de Regressão Logística, aplicando a função Sigmóide e otimização via Gradiente Descendente.
* **Auditoria de Modelos:** Ir além da acurácia global, destrinchando os erros e acertos do classificador através de métricas derivadas da matriz de contingência.

---

## 🧠 Framework de Avaliação Estatística (Matriz de Confusão)

Para mapear o comportamento preditivo do modelo, a distribuição de saídas foi estruturada em quatro quadrantes fundamentais:

* **Verdadeiros Positivos (VP):** Sobreviventes mapeados corretamente.
* **Verdadeiros Negativos (VN):** Vítimas mapeadas corretamente.
* **Falsos Positivos (FP):** Erro do Tipo I — Vítimas classificadas incorretamente como sobreviventes.
* **Falsos Negativos (FN):** Erro do Tipo II — Sobreviventes classificados incorretamente como vítimas.

### Métricas Analíticas Computadas:
1. **Acurácia:** Proporção geral de predições corretas sobre o espaço amostral total.
2. **Precisão:** Assertividade do modelo ao afirmar que um passageiro sobreviveu.
3. **Recall (Sensibilidade):** Capacidade do modelo de capturar todos os sobreviventes reais da base.
4. **Especificidade:** Eficiência na identificação correta dos passageiros que não sobreviveram.
5. **F1-Score:** Média harmônica balanceada entre Precisão e Recall, ideal para avaliar o modelo sob cenários de desbalanceamento de classes.

---

## 💻 Estrutura da Implementação
A arquitetura do código executa o pipeline linear descrito abaixo:
* **Engenharia de Atributos:** Carga do arquivo `CSV`, codificação de variáveis categóricas (ex: gênero), preenchimento de registros nulos, normalização de escala e injeção do vetor de *bias*.
* **Otimização Supervisionada:** Inicialização dos pesos, cálculo iterativo da entropia cruzada (*Loss*) e ajuste dos parâmetros via Gradiente Descendente no conjunto de treino.
* **Inferência Compartimentada:** Predição probabilística em dados não vistos (conjunto de teste) aplicando o limiar de corte de 50%.
* **Auditoria:** Construção matricial e cálculo automatizado de todos os coeficientes de performance.

---

## 📊 Modelagem do Dataset (Titanic)
O dataset consolida informações estruturais sobre os tripulantes e passageiros:

| Atributo / Preditor | Descrição do Recurso | Tipo de Dado |
| :--- | :--- | :--- |
| **Pclass** | Classe socioeconômica do bilhete (1ª, 2ª ou 3ª) | Inteiro |
| **Sexo** | Gênero biológico do passageiro | Categórico / Numérico |
| **Idade** | Faixa etária do indivíduo | Decimal / Float |
| **SibSp / Parch** | Volume de familiares, cônjuges ou filhos a bordo | Inteiro |
| **Fare** | Tarifa paga pela passagem | Decimal / Float |
| **Survived (Target)** | Indicador final de sobrevivência | Binário (0 = Não / 1 = Sim) |

### 🔍 Amostra Estruturada dos Dados:
```markdown
| Classe | Sexo      | Idade | Fare (R$) | Survived (Target) |
| :----: | :-------: | :---: | :-------: | :---------------: |
|   1    | Feminino  |  29   |  211.33   |         1         |
|   1    | Masculino |  30   |  151.55   |         0         |
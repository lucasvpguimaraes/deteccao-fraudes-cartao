

# Detecção de Fraudes em Cartões de Crédito

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio de Machine Learning do Bootcamp da Santander com parceira da DIO 

O objetivo é desenvolver modelos de classificação capazes de identificar possíveis transações fraudulentas em cartões de crédito, utilizando técnicas de análise de dados e aprendizado de máquina.

O conjunto de dados utilizado contém transações financeiras, com uma quantidade muito menor de fraudes em comparação às transações legítimas.

## 1. Problema e desbalanceamento dos dados

O principal desafio do projeto é o desbalanceamento das classes.

A base possui:
- 284.315 transações legítimas.
- 492 transações fraudulentas.

Isso significa que aproximadamente 99,83% das transações são legítimas e apenas 0,17% são fraudes.

Nesse cenário, a acurácia isoladamente não é suficiente para avaliar um modelo. Um algoritmo poderia classificar praticamente todas as transações como legítimas e ainda apresentar uma acurácia elevada, mas falhar justamente na identificação das fraudes.

Por isso, foram priorizadas as métricas:

- **Recall:** proporção de fraudes reais identificadas corretamente.
- **Precisão:** proporção dos alertas de fraude que realmente eram fraudes.
- **F1-score:** equilíbrio entre precisão e recall.

## 2. Preparação dos dados

O conjunto de dados foi carregado diretamente de uma fonte disponibilizada pelo TensorFlow.

As principais etapas de preparação foram:

1. Carregamento dos dados utilizando Pandas.
2. Análise inicial das dimensões e distribuição das classes.
3. Aplicação de `np.log1p` na variável `Amount`, reduzindo a assimetria dos valores.
4. Separação das variáveis explicativas e da variável-alvo `Class`.
5. Divisão entre treino e teste utilizando `train_test_split`, com estratificação para preservar a proporção das classes.
6. Padronização das variáveis numéricas utilizando `StandardScaler`.
7. Utilização de Pipeline para organizar as etapas de transformação e treinamento.

## 3. Modelos e comparação

Foram avaliados três algoritmos:

- Regressão Logística.
- Random Forest.
- XGBoost.

O Random Forest foi configurado com `class_weight='balanced'` para considerar o desbalanceamento das classes.

No XGBoost, foi utilizado `scale_pos_weight` para ajustar o peso da classe minoritária.

### Resultados

| Modelo | Recall | Precisão | F1-score |
|---|---:|---:|---:|
| Regressão Logística | [PREENCHER] | [PREENCHER] | [PREENCHER] |
| Random Forest | [PREENCHER] | [PREENCHER] | [PREENCHER] |
| XGBoost | [PREENCHER] | [PREENCHER] | [PREENCHER] |

As métricas foram calculadas considerando a classe fraudulenta como classe positiva.

Também foram utilizadas curvas ROC e Precision-Recall para complementar a avaliação dos modelos.

## 4. Limiar de decisão e explicabilidade com SHAP

Foi avaliado o impacto da alteração do limiar de decisão da Regressão Logística de 0,5 para 0,3.

A redução do limiar aumentou a quantidade de transações classificadas como suspeitas, mas, nessa avaliação, não identificou novas fraudes e reduziu a precisão.

A análise demonstra que a escolha do limiar depende do equilíbrio desejado entre identificar fraudes e evitar alertas incorretos.

### Importância das variáveis

A análise de importância do Random Forest destacou variáveis como V14, V10, V12, V4 e V17.

### Análise SHAP

O SHAP foi utilizado para interpretar as previsões do Random Forest.

Na análise global, V12, V14, V4, V3 e V10 apareceram entre as variáveis de maior influência.

Também foi analisada individualmente uma transação cuja classificação real era fraude. O modelo atribuiu aproximadamente 95% de probabilidade de fraude a essa transação.

O gráfico SHAP Waterfall mostrou como diferentes variáveis contribuíram para aumentar ou diminuir a previsão do modelo.

As variáveis V1 a V28 passaram por uma transformação PCA no conjunto de dados original. Por isso, não possuem interpretação comercial direta.

## 5. O que foi desenvolvido além da abordagem da Expert

Além da implementação inicial dos modelos, foram realizadas as seguintes etapas:

- Comparação de três algoritmos de classificação.
- Avaliação utilizando Recall, Precisão e F1-score.
- Construção de curvas ROC e Precision-Recall.
- Organização do pré-processamento e treinamento com Pipeline.
- Teste de diferentes limiares de decisão.
- Otimização de hiperparâmetros com GridSearchCV, utilizando Recall como critério.
- Análise de importância das variáveis.
- Aplicação de SHAP para interpretação global e individual das previsões.

## 6. Tecnologias utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP

## 7. Como executar

1. Faça o download do notebook disponível neste repositório.
2. Abra o [Google Colab](https://colab.research.google.com/).
3. Faça o upload do arquivo `.ipynb`.
4. Execute as células em ordem.

O conjunto de dados é carregado diretamente pelo notebook a partir da fonte disponibilizada pelo TensorFlow.

## 8. Conclusão

O projeto demonstrou a importância de considerar o desbalanceamento das classes na construção de modelos de detecção de fraudes.

A comparação entre algoritmos, a avaliação de diferentes limiares e a utilização de SHAP permitiram analisar tanto o desempenho quanto a interpretabilidade das previsões.

Como próximos passos, podem ser exploradas técnicas de balanceamento, novos modelos e estratégias para reduzir o custo operacional de falsos positivos e falsos negativos.

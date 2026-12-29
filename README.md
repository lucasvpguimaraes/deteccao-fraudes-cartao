# 💳 Detecção de Fraudes em Cartões de Crédito

Projeto desenvolvido durante um desafio de Machine Learning do bootcamp Santander com a DIO, com o objetivo de identificar transações fraudulentas utilizando modelos de classificação.

## 🎯 Objetivo

Desenvolver e comparar modelos capazes de identificar fraudes em transações de cartão de crédito.

Um dos principais desafios foi o desbalanceamento dos dados: existem muito mais transações legítimas do que fraudulentas.

## 📊 Sobre os dados

O conjunto de dados possui 284.807 transações:

- Transações legítimas: 284.315 (99,83%)
- Transações fraudulentas: 492 (0,17%)

Devido a esse desbalanceamento, a acurácia não é suficiente para avaliar os modelos. Por isso, dei atenção especial a três métricas:

- **Recall:** capacidade de identificar as fraudes existentes.
- **Precisão:** quantidade de alertas que realmente representam fraudes.
- **F1-score:** equilíbrio entre Recall e Precisão.

## ⚙️ Preparação dos dados

As principais etapas realizadas foram:

- Carregamento dos dados com Pandas.
- Análise da distribuição das classes.
- Transformação da variável `Amount` utilizando `np.log1p`.
- Separação entre variáveis preditoras e variável-alvo.
- Divisão dos dados em treino e teste com estratificação.
- Padronização com `StandardScaler`.
- Utilização de Pipeline para organizar o pré-processamento e o treinamento.

## 🤖 Modelos utilizados

Foram treinados e comparados três modelos:

- Regressão Logística
- Random Forest
- XGBoost

### Resultados da avaliação inicial

| Modelo | Recall | Precisão | F1-score |
|---|---:|---:|---:|
| Regressão Logística | 65,36% | 83% | 73% |
| Random Forest | 74,49% | Não disponível | Não disponível |
| XGBoost | 82,65% | 88% | 85% |

O XGBoost apresentou o melhor Recall entre os três modelos na avaliação inicial.

## 🎚️ Ajuste do limiar e otimização

Também foi testada a redução do limiar de decisão de 0,5 para 0,3.

Essa alteração aumentou a quantidade de alertas de fraude, mas não identificou novas fraudes nessa avaliação, reduzindo a precisão.

Depois, utilizei `GridSearchCV` para otimizar a Regressão Logística, selecionando o Recall como critério.

O melhor parâmetro encontrado foi `C = 0.1`.

Resultados no conjunto de teste após a otimização:

- Recall: 91,84%
- Precisão: aproximadamente 6%
- F1-score: aproximadamente 11%

## 🔎 Importância das variáveis e SHAP

A análise de importância do Random Forest destacou as variáveis V14, V10, V12, V4 e V17.

Com SHAP, foi possível analisar a influência das variáveis nas previsões:

- Análise geral: V12, V14, V4, V3 e V10 tiveram grande influência.
- Análise individual: uma transação realmente fraudulenta recebeu aproximadamente 95% de probabilidade de fraude pelo modelo.

O gráfico Waterfall mostrou quais variáveis contribuíram para aumentar ou diminuir a previsão.

As variáveis V1 a V28 passaram por uma transformação PCA no conjunto original. Por isso, não possuem interpretação comercial direta.

## 🚀 O que foi desenvolvido além da abordagem inicial

Além do treinamento dos modelos, o projeto incluiu:

- Comparação entre três algoritmos.
- Avaliação

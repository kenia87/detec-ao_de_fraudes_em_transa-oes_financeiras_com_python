# Detecção de fraudes em transações financeiras com Python e Machine Learning

Projeto desenvolvido no Bootcamp DIO - Dados com Python e IA

Ao treinar modelos em Python para detectar fraudes em transações de cartão de crédito, apenas 0,17% dos casos foram detectados como fraude e a acurácia foi de 99,83% . Esse resultado apresenta um grande desbalanceamento, o que evidencia a necessidade de realizar mais análises.

Na preparação dos dados foi criada uma nova variável chamada **Amount_log** para reduzir a influência de valores muito altos. Depois as variáveis explicativas(X) foram separadas da variável que vai ser prevista(y) e os dados foram divididos em treinamento e teste com o uso de **stratify = y** para manter a proporção de fraudes nas duas partes.

Na etapa de treinamento, foram utilizados três modelos: **Logistic Regression**, **Random Forest** e **XGBoost**. Para comparar os modelos e verificar qual algoritmo teve melhor desempenho, foi criada uma função(avaliar_modelo). A curva **Precision-Recall** entra nessa fase para a análise das bases desbalanceadas e o **F1-score** busca um equilíbrio entre Precision e Recall.

No ajuste do limiar de decisão, a probabilidade de uma transação ser fraudulenta geralmente fica igual ou acima a 0,5. Nesse projeto, esse valor foi reduzido para 0,3,  um valor que possibilita identificar mais fraudes. Como somente essa medida não bastaria, também se fez necessário equilibrar a identificação de fraudes com a quantidade de falsos positivos.

Diferentemente do utilizado pela Expert, nesse projeto não foi  aplicado o **GridSearchCV** e sim o **RandomSearchCV**, o qual analisou uma amostra de 30% ao invés da totalidade dos dados.  A variável **modelo_final** tem a finalidade de treinar o modelo definitivo com 100% dos dados.

Por fim, através da seleção de uma amostra, o **SHAP** não encontra fraude nos dados selecionados. Lembrando que essa ferramenta analisa as variáveis que aumentam ou diminuem a probabilidade de uma transação ser considerada fraudulenta.

A conclusão que se obtém com essa avaliação de modelos para detecção de fraudes é a relevância do recall, da precisão e do equilíbrio entre identificação de fraudes e geração de falsos positivos.

O projeto busca demonstrar como técnicas de Machine Learning podem ajudar a encontrar fraudes em transações financeiras.







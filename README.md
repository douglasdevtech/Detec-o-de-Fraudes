![Capa do Projeto](blog-image.jfif)

# ⚡ Análise e Previsão do Consumo de Energia Elétrica
Credit Card Fraud Detection | Machine Learning
📌 Sobre o Projeto
Projeto de Ciência de Dados e Machine Learning desenvolvido com o objetivo de identificar possíveis fraudes em transações financeiras realizadas com cartões de crédito.

O trabalho aborda um problema de classificação binária com forte desbalanceamento entre as classes, utilizando diferentes algoritmos de aprendizado supervisionado e não supervisionado para identificar padrões associados a transações fraudulentas.

O principal desafio consiste em desenvolver modelos capazes de identificar fraudes sem gerar um volume excessivo de falsos alertas.

🎯 Objetivos
Investigar a qualidade e a estrutura da base de dados.

Identificar o desbalanceamento entre transações legítimas e fraudulentas.

Preparar os dados para aplicação dos algoritmos.

Implementar diferentes modelos de classificação.

Comparar o desempenho dos algoritmos.

Avaliar falsos positivos e falsos negativos.

Aplicar validação cruzada para investigar a consistência do modelo selecionado.

📊 Base de Dados
A base utilizada contém informações anonimizadas de transações financeiras.

Características:

Registros originais: 284.807.

Variáveis: 30 preditoras e 1 variável-alvo.

Componentes PCA: V1 até V28.

Variáveis adicionais: Time e Amount.

Variável-alvo: Class.

Classificação: 0 = legítima; 1 = fraude.

Após a identificação e remoção de 1.081 registros duplicados, foram mantidas 283.726 observações.

🔎 Preparação e Qualidade dos Dados
Foram realizadas verificações para avaliar a integridade da base:

Identificação de valores ausentes.

Verificação dos tipos de dados.

Identificação de registros duplicados.

Remoção das duplicidades.

Separação das variáveis preditoras e da variável-alvo.

Desbalanceamento das Classes
Após o tratamento, a base apresentou:

283.253 transações legítimas.

473 transações fraudulentas.

Aproximadamente 99,83% das observações correspondem a transações legítimas e 0,17% a fraudes.

Esse desbalanceamento representa um desafio importante para a modelagem, tornando necessário utilizar métricas além da acurácia tradicional.

⚙️ Preparação para Modelagem
Foi realizada a separação dos dados em treinamento e teste utilizando:

80% para treinamento.

20% para teste.

Random State: 42.

Stratify: manutenção da proporção entre as classes.

O conjunto de teste contém 56.746 observações, incluindo 95 transações fraudulentas.

🤖 Modelos de Machine Learning
Foram implementados cinco algoritmos:

Modelo	Estratégia
Logistic Regression	Classificação supervisionada com padronização e ponderação de classes
Random Forest	Ensemble de árvores de decisão com balanced_subsample
XGBoost	Gradient Boosting com scale_pos_weight
CatBoost	Gradient Boosting com balanceamento automático das classes
Isolation Forest	Detecção não supervisionada de anomalias
Configurações dos Modelos
Regressão Logística

StandardScaler.

class_weight = balanced.

max_iter = 2000.

Random Forest

n_estimators = 200.

class_weight = balanced_subsample.

XGBoost

n_estimators = 200.

max_depth = 5.

learning_rate = 0.05.

scale_pos_weight calculado a partir das classes de treinamento.

CatBoost

iterations = 200.

depth = 6.

learning_rate = 0.05.

auto_class_weights = Balanced.

Isolation Forest

n_estimators = 200.

contamination = auto.

Treinamento realizado exclusivamente com transações legítimas.

📈 Métricas de Avaliação
Foram utilizadas as seguintes métricas:

Precision: confiabilidade das classificações positivas.

Recall: capacidade de identificação das fraudes existentes.

F1-Score: equilíbrio entre Precision e Recall.

Accuracy: proporção total de classificações corretas.

Average Precision: avaliação da relação Precision-Recall.

ROC-AUC: capacidade de discriminação entre as classes.

Para esse problema, Precision, Recall e F1-Score possuem papel fundamental na avaliação dos modelos, devido ao forte desbalanceamento da base.

🏆 Resultados Obtidos
Comparação dos resultados da classe positiva (fraude) no conjunto de teste:

Modelo	Precision	Recall	F1-Score
Regressão Logística	5,64%	87,37%	10,59%
Random Forest	97,10%	70,53%	81,71%
XGBoost	61,79%	80,00%	69,72%
CatBoost	62,60%	81,05%	70,64%
Isolation Forest	3,24%	78,95%	6,22%
Destaques dos Resultados
Random Forest

Precision de 97,10%.

Recall de 70,53%.

F1-Score de 81,71%.

Accuracy de 99,95%.

Average Precision de 0,8061.

Apresentou a maior Precision entre os modelos avaliados, demonstrando elevada confiabilidade nos alertas de fraude.

CatBoost

Recall de 81,05%.

Precision de 62,60%.

F1-Score de 70,64%.

Apresentou o maior Recall entre os modelos supervisionados, identificando 77 das 95 fraudes presentes no conjunto de teste.

XGBoost

Recall de 80%.

Precision de 61,79%.

F1-Score de 69,72%.

Também apresentou boa capacidade de identificação de transações fraudulentas.

🔄 Validação Cruzada
Foi aplicada validação cruzada utilizando StratifiedKFold com cinco divisões, mantendo a proporção das classes em cada partição.

O Random Forest foi avaliado utilizando quatro métricas:

Métrica	Média	Desvio-padrão
Precision	94,21%	2,19 p.p.
Recall	75,66%	7,57 p.p.
F1-Score	83,67%	4,60 p.p.
Average Precision	83,88%	3,15 p.p.
Os resultados indicaram desempenho consistente entre as diferentes partições de treinamento, reforçando a escolha do Random Forest como modelo prioritário para a investigação realizada.

💡 Conclusão
O projeto demonstrou a importância de utilizar estratégias específicas para problemas de classificação com classes desbalanceadas.

A comparação entre os cinco algoritmos evidenciou diferentes comportamentos na identificação de fraudes.

O Random Forest apresentou a maior Precision, sendo selecionado como modelo prioritário devido à confiabilidade dos alertas gerados.

Por outro lado, CatBoost e XGBoost demonstraram maior capacidade de recuperação de fraudes, evidenciando a importância de considerar os custos de falsos positivos e falsos negativos na escolha de um modelo para aplicações financeiras.

A aplicação de validação cruzada permitiu investigar a estabilidade do Random Forest em diferentes partições dos dados de treinamento.

🛠️ Tecnologias e Bibliotecas
Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

XGBoost

CatBoost

Jupyter Notebook

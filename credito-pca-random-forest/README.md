# Crédito, PCA e seleção de variáveis

Experimento com 1.000 registros de crédito: reduzir o número de variáveis preserva a previsão de inadimplência? Comparo o modelo completo com PCA e com seleção de variáveis por importância do Random Forest.

## Como rodar

Abro o notebook desta pasta no Jupyter ou no Google Colab e executo as células em ordem. Bibliotecas: pandas, numpy, matplotlib, seaborn e scikit-learn.

## Resultado

O PCA quase não comprime a base: são 12 componentes para 90% da variância. A seleção de 8 variáveis por Random Forest mantém o desempenho perto da versão completa, com menos da metade das variáveis.

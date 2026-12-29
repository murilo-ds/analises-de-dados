# Aprovação de empréstimos

Previsão da aprovação histórica de 614 pedidos de empréstimo a partir das características do solicitante e do pedido. O pipeline trata valores faltantes por imputação, codifica variáveis categóricas com one-hot e compara modelos com validação cruzada.

## Como rodar

Abro o notebook desta pasta no Jupyter ou no Google Colab e executo as células em ordem. Bibliotecas: pandas, numpy, matplotlib, seaborn e scikit-learn.

## Resultado

Random Forest com acurácia de 0,87 no teste reservado. O histórico de crédito domina a decisão. O modelo reproduz a aprovação histórica registrada na base, não prevê inadimplência futura.

# Análises de dados

Reúno aqui três notebooks de análise e modelagem, cada um na sua pasta com os dados que uso.

- `aprovacao-de-emprestimos`: previsão da aprovação histórica de pedidos de empréstimo, 614 pedidos. Random Forest com acurácia de 0,87 no teste reservado. O modelo reproduz a decisão de aprovação, não prevê inadimplência.
- `credito-pca-random-forest`: experimento de redução de dimensionalidade em risco de crédito, 1.000 registros. PCA quase não comprime a base, 12 componentes para 90% da variância. Seleção de 8 variáveis por Random Forest mantém o desempenho perto da versão completa.
- `limpeza-ecommerce`: limpeza e integração de quatro fontes fictícias de e-commerce, dados de exercício sem cliente real, clientes, vendas, produtos e avaliações, numa base de 100 vendas. Receita válida de R$ 249.052,36. O produto de maior receita é o de pior nota média, e a renda do cliente não explica o valor da compra, correlação de 0,006.

Para rodar, abro o notebook da pasta no Jupyter ou no Google Colab e executo as células em ordem. Bibliotecas: pandas, numpy, matplotlib, seaborn e scikit-learn.

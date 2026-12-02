# Desafio 2 — Análise Exploratória de Dados e Teste de Hipótese com Python

Repositório desenvolvido para o Desafio 2 da Trilha de Ciência de Dados. O projeto realiza uma análise exploratória completa sobre o fluxo de vendas de uma loja de varejo, desde a limpeza de dados brutos até a validação estatística por meio de teste de hipótese.

## Autor
* **Carlos Eduardo Costa Mendonça** — Desenvolvimento integral (preparação dos dados, análise exploratória, visualizações e teste de hipótese)

## Estrutura do Repositório
* `dados/vendas_loja.csv`: Base de dados original utilizada na investigação (mantida intacta sem alterações).
* `graficos/`: Visualizações geradas automaticamente pelo notebook (`pedidos_por_dia.png`, `desempenho_categorias.png` e `comparacao_desconto.png`).
* `analise_exploratoria.ipynb`: Notebook Jupyter comentado contendo preparação dos dados, estatística descritiva, gráficos e teste de hipótese.
* `README.md`: Documentação geral do projeto.

## Perguntas Investigadas
1. **Sazonalidade Semanal:** Em quais dias da semana o fluxo de pedidos e o faturamento se concentram?
2. **Desempenho por Categoria:** Quais categorias lideram o volume de vendas e como o ticket médio e a dispersão variam entre elas?
3. **Impacto do Desconto (Teste de Hipótese):** Pedidos realizados com desconto apresentam valor significativamente maior do que pedidos sem desconto?

## Principais Conclusões
* **Picos de Demanda:** Sábado e domingo concentram o maior volume de compras da semana, orientando o planejamento de escala e reposição de suprimentos.
* **Mix de Produtos:** *Alimentos* lidera em frequência de pedidos, garantindo fluxo recorrente, enquanto *Eletrônicos* apresenta o maior ticket médio e maior variabilidade de preços.
* **Validação Estatística:** Com nível de significância $\alpha = 0,05$, o teste de hipótese rejeitou a hipótese nula ($p < 0,05$), comprovando que compras com desconto possuem valor significativamente maior que compras sem desconto.
## Visualização do Teste de Hipótese

![Comparação de Ticket por Desconto](graficos/comparacao_desconto.png)
# Análise Exploratória e Inferência Estatística em Partidas de Xadrez (Lichess)

> **Status do Projeto:** Em desenvolvimento (Análises inferenciais iniciais concluídas; próximas etapas em andamento).

Análise estatística sobre uma base de mais de 20.000 partidas da plataforma Lichess.org, investigando o impacto da vantagem do primeiro lance, da duração da partida, da diferença de rating e do nível técnico dos jogadores nos desfechos (vitória, derrota ou empate).

## Perguntas Investigadas

1. **Vantagem do primeiro lance:** Jogar com as peças brancas aumenta estatisticamente a probabilidade de vitória, mesmo controlando por fatores de confusão?
2. **Duração vs. Empate:** Partidas mais longas (maior número de lances) têm maior probabilidade de terminar em empate?
3. **Nível técnico e empates:** A taxa de empate varia significativamente conforme a faixa de rating dos jogadores?

## Metodologia e Ferramentas

- **Linguagem e Bibliotecas:** Python, Pandas, NumPy, SciPy, Statsmodels, Matplotlib e Seaborn.
- **Técnicas Estatísticas:**
  - Análise exploratória e análise de sensibilidade com tratamento de outliers.
  - Testes de hipótese (Teste Z para proporções/duração e Teste Qui-Quadrado de independência).
  - **Modelagem com Regressão Logística (Simples e Multivariada):** Estimativa da probabilidade de empate pelo número de jogadas e isolamento de variáveis de confusão (diferença de rating e rating médio) para mensurar o efeito real das peças brancas.

## Principais Resultados (Até o Momento)

- **Vantagem Real das Peças Brancas:** As brancas venceram aproximadamente 52,5% das partidas decisivas. A regressão logística multivariada confirmou que essa vantagem se mantém estatisticamente significativa mesmo após controlar pela diferença de rating e pelo nível médio da partida. Além disso, a cada 100 pontos de diferença de rating, as chances (*odds*) de vitória aumentam em cerca de 47%.
- **Duração da Partida vs. Empate:** O teste Z e a regressão logística confirmaram que o aumento no número de jogadas eleva consistentemente a probabilidade de empate, comportamento que se mantém estável mesmo após a remoção de partidas extremamente longas (outliers acima de 200 lances).
- **Nível Técnico (Rating) e Empates:** Ao contrário da intuição comum no xadrez magistral, o Teste Qui-Quadrado indicou que não há diferença estatisticamente significativa na taxa de empate entre as diferentes faixas de rating dentro desta amostra.

## Dados
[Chess Game Dataset (Lichess)](https://www.kaggle.com/datasets/datasnaek/chess/data),  licença CC0 1.0.

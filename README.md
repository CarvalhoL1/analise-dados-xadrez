# Análise Estatística e Machine Learning em Partidas de Xadrez (Lichess)

Estudo completo sobre uma base de partidas da plataforma Lichess.org, dividido em duas frentes: **Inferência Estatística** (para testar hipóteses clássicas do jogo e isolar variáveis de confusão) e **Machine Learning Preditivo** (para prever o desfecho das partidas e estimar o nível técnico dos jogadores).

## Perguntas e Objetivos

1. **Vantagem do primeiro lance:** Jogar com as peças brancas aumenta estatisticamente a probabilidade de vitória, mesmo controlando por fatores de confusão?
2. **Duração vs. Empate:** Partidas mais longas (maior número de lances) têm maior probabilidade de terminar em empate?
3. **Nível técnico e vantagem das brancas:** A proporção de vitórias das peças brancas varia conforme a faixa de rating médio dos jogadores?
4. **Modelagem Preditiva:** É possível prever o vencedor da partida antes do primeiro lance e estimar o rating dos jogadores a partir das características da partida?

## Metodologia e Ferramentas

- **Linguagem e Bibliotecas:** Python, Pandas, NumPy, SciPy, Statsmodels, Scikit-Learn, XGBoost, Matplotlib e Seaborn.
- **Tratamento e Engenharia de Dados:** Deduplicação por identificador de partida (`id`), reduzindo a base original de 20.058 registros para **19.113 partidas únicas** (18.225 decisivas e 888 empates), e prevenção de *data leakage* na separação das variáveis pré-jogo e pós-jogo.

### 1. Inferência Estatística
- Análise exploratória e análise de sensibilidade com remoção de outliers (> 200 lances).
- **Testes de Hipótese:** Teste Binomial unilateral com Intervalo de Confiança de Wilson (95%), Teste Z para diferença de médias e Teste Qui-Quadrado de independência.
- **Regressão Logística (Statsmodels):** Modelos simples e multivariados para estimar a chance de empate por lance e isolar o efeito real das peças brancas controlando por diferença de rating, rating médio e partidas ranqueadas.

### 2. Machine Learning Preditivo
- **Classificação de Resultado (Random Forest):** Treinado com variáveis pré-jogo (ratings, modo ranqueado, controle de tempo e abertura) para prever a vitória das peças brancas, avaliado com validação cruzada (`StratifiedKFold`).
- **Predição de Rating (XGBoost Regressor):** Modelo de regressão para estimar o nível técnico (rating) dos jogadores com base nas características estruturais e duração das partidas.

## Principais Resultados

- **Vantagem Real das Peças Brancas:** As brancas venceram aproximadamente 52,5% das partidas decisivas. A regressão logística multivariada confirmou que essa vantagem se mantém estatisticamente significativa mesmo após controlar pela diferença de rating e pelo nível médio da partida. Além disso, a cada 100 pontos de diferença de rating, as chances (odds) de vitória aumentam em cerca de 47%.
- **Duração da Partida vs. Empate:** O teste Z e a regressão logística confirmaram que o aumento no número de jogadas eleva consistentemente a probabilidade de empate, comportamento que se mantém estável mesmo após a remoção de partidas extremamente longas (outliers acima de 200 lances).
Nível Técnico (Rating) e Empates: Ao contrário da intuição comum, o Teste Qui-Quadrado indicou que não há diferença estatisticamente significativa na taxa de empate entre as diferentes faixas de rating dentro desta amostra.

## Dados

[Chess Game Dataset (Lichess)](https://www.kaggle.com/datasets/datasnaek/chess/data) — disponível sob licença CC0 1.0.
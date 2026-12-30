# Análise da UEFA Champions League 2015-16
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matheusfrazao04tech/analise-champions-league/blob/main/analise_champions_league.ipynb)

Análise exploratória dos resultados e dos gols da Champions League em uma temporada, com Python e Pandas.

## Perguntas

- Qual a proporção de vitórias do Team 1, empates e vitórias do Team 2?
- A média de gols por partida muda entre as fases do torneio?

## Dados

- Fonte: [footballcsv/europe-champions-league](https://github.com/footballcsv/europe-champions-league) (licença CC0)
- Temporada analisada: 2015-16, da qualificação à final
- O placar vem como texto (por exemplo, `2-1`) e foi separado em duas colunas numéricas

## Principais resultados

- **Resultado das partidas:** Team 1 venceu **50,2%**, empates somaram **22,6%** e Team 2 venceu **27,2%**.
- **Gols por fase (total):**
  - Fase qualificatória (`Qualifying`): **92 gols**
  - Fase de grupos (`Group`): **96 gols**
  - Mata-mata (`Knockout`): **26 gols**

![Resultados do Team 1, empates e Team 2](images/champions_resultados.png)
![Média de gols por fase](images/champions_gols_por_fase.png)

## Limitações

- Apenas uma temporada, então as conclusões não se generalizam para a história da competição
- Assumi que o Team 1 é o time mandante, porque a ordem dos times se inverte entre ida e volta. Essa suposição não foi confirmada na documentação do dataset
- Fases com poucos jogos (como a final) têm médias pouco confiáveis
- O agrupamento por ano calendário misturaria fases (a temporada começa em um ano e termina em outro), por isso o agrupamento é feito por fase

## Tecnologias

Python, Pandas, Matplotlib, Seaborn

## Como rodar

Abra o notebook no Google Colab, ou localmente:

```bash
pip install -r requirements.txt
jupyter notebook
```

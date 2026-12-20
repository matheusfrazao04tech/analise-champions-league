# Análise da UEFA Champions League 2015-16

Análise exploratória dos resultados e dos gols da Champions League em uma temporada, com Python e Pandas.

## Perguntas

- Qual a proporção de vitórias do Team 1, empates e vitórias do Team 2?
- A média de gols por partida muda entre as fases do torneio?

## Dados

- Fonte: [footballcsv/europe-champions-league](https://github.com/footballcsv/europe-champions-league) (licença CC0)
- Temporada analisada: 2015-16, da qualificação à final
- O placar vem como texto (por exemplo, `2-1`) e foi separado em duas colunas numéricas

## Principais resultados

- Vitórias do Team 1: 50,2%. Empates: 22,6%. Vitórias do Team 2: 27,2%
- [Group         96
  Knockout      26
  Qualifying    92
  gols feitos por cada fase da Champions league]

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

# Vendas de videogames: o que faz um jogo ter sucesso?

🇬🇧 [Read in English](README.md)

A Ice, uma loja online que vende jogos no mundo todo, quer planejar a campanha de 2017 com dados de jogos lançados até 2016. Este projeto analisa quais plataformas, gêneros e avaliações acompanham vendas maiores e como os principais mercados se diferenciam.

**Ferramentas:** Python, pandas, Matplotlib, SciPy

## Principais resultados

- **O PS4 lidera com 29% das vendas** de 2013 a 2016. Nos 217 jogos lançados nos dois consoles, ele vendeu mais que o Xbox One em 93% dos casos, com diferença mediana de 0,21 milhão de cópias por jogo.
- **As notas da crítica acompanham as vendas, mas as dos usuários praticamente não.** No PS4, jogos com nota da crítica de 80 ou mais venderam cerca de dez vezes mais cópias do que os que ficaram entre 60 e 69.
- **Os jogos de tiro têm o melhor resultado por jogo:** um jogo de tiro típico vende quatro vezes o que vende um jogo de ação típico.
- **O Japão é um mercado diferente,** liderado pelo Nintendo 3DS e pelos jogos de RPG.

## Plataformas

![Vendas por plataforma e ano de lançamento](images/platforms.png)

## Avaliações

![Notas da crítica e dos usuários comparadas com as vendas no PS4](images/scores.png)

## Gêneros

![Vendas totais e mediana de vendas por jogo em cada gênero](images/genres.png)

Ação tem o maior total porque tem, de longe, o maior número de jogos. A mediana mostra quanto vende um jogo típico.

## Regiões

![Principais plataformas e gêneros por região](images/regions.png)

## As notas dos usuários são diferentes?

Comparei as médias das notas dos usuários com o teste t de Welch e nível de significância de 5%:

| Comparação | Médias | Valor-p | Resultado |
|---|---|---|---|
| Xbox One e PC | 6,5 e 6,3 | 0,15 | Sem diferença significativa |
| Ação e esportes | 6,8 e 5,2 | < 0,001 | Jogos de ação têm notas maiores |

## Duas decisões que mudam os resultados

- **As notas ausentes continuam ausentes.** Trocá-las por 0 trataria um jogo sem nota como o pior jogo possível. Na comparação entre ação e esportes, isso esconderia uma diferença de 1,6 ponto.
- **As vendas são contadas uma vez para cada jogo e plataforma.** O GTA V, por exemplo, aparece em cinco plataformas. Repetir o total dele em todas as linhas contaria as mesmas cópias cinco vezes e faria plataformas menores parecerem muito maiores.

## Recomendações para 2017

1. Concentrar a campanha no PS4, com o Xbox One como segunda plataforma, principalmente na América do Norte.
2. Dar prioridade a jogos de tiro e de esportes e escolher os de ação um a um.
3. Usar notas da crítica de 80 ou mais como sinal de potencial.
4. Preparar uma campanha separada para o Japão, com jogos de RPG e Nintendo 3DS.

## Limitações

As vendas estão organizadas por ano de lançamento, então os jogos recentes tiveram menos tempo para vender, e 2016 pode estar incompleto. A base pode não incluir todas as vendas digitais, o que faria o PC parecer menor do que é. As relações encontradas são associações, não prova de causa.

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook video_game_sales.ipynb
```

O notebook está em inglês. A base de dados foi fornecida pelo curso de Análise de Dados da TripleTen e não está incluída aqui. Para executar, crie uma pasta `data/` e coloque nela o arquivo `games.csv`.

## Sobre

Projeto desenvolvido durante o curso de Análise de Dados da TripleTen e depois revisado e ampliado por Davi Djaymes Dalemole.

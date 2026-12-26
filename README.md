# Video game sales: what makes a game succeed?

🇧🇷 [Leia em português](README.pt-BR.md)

Ice, an online store that sells video games around the world, wants to plan its 2017 campaign using data on games released up to 2016. This project looks at which platforms, genres and reviews go together with higher sales, and how the main markets differ.

**Tools:** Python, pandas, Matplotlib, SciPy

## Key results

- **PS4 leads with 29% of the sales** from 2013 to 2016. In the 217 games released on both consoles, it outsold Xbox One in 93% of the cases, with a median difference of 0.21 million copies per game.
- **Critic scores go together with sales, but user scores practically do not.** On PS4, games with a critic score of 80 or more sold about ten times as many copies as games in the 60s.
- **Shooters have the best result per game:** a typical one sells four times as much as a typical action game.
- **Japan is a different market,** led by the Nintendo 3DS and role-playing games.

## Platforms

![Sales by platform and year of release](images/platforms.png)

## Reviews

![Critic and user scores compared with PS4 sales](images/scores.png)

## Genres

![Total sales and median sales per game by genre](images/genres.png)

Action has the highest total because it has by far the most games. The median shows how much a typical game sells.

## Regions

![Top platforms and genres by region](images/regions.png)

## Do user scores differ?

I compared the mean user scores with Welch's t-test and a significance level of 5%:

| Comparison | Mean scores | p-value | Result |
|---|---|---|---|
| Xbox One and PC | 6.5 and 6.3 | 0.15 | No significant difference |
| Action and sports | 6.8 and 5.2 | < 0.001 | Action games are rated higher |

## Two decisions that change the results

- **Missing scores stay missing.** Replacing them with 0 would treat a game without a score as the worst possible game. In the action and sports comparison, it would hide a difference of 1.6 points.
- **Sales are counted once for each game and platform.** GTA V, for example, appears on five platforms. Repeating its total in every row would count the same copies five times and make smaller platforms look much bigger.

## Recommendations for 2017

1. Focus on PS4, with Xbox One as the second platform, especially in North America.
2. Give priority to shooters and sports games, and choose action games one by one.
3. Use critic scores of 80 or more as a sign of potential.
4. Prepare a separate campaign for Japan, with role-playing games and Nintendo 3DS.

## Limitations

Sales are organised by year of release, so recent games had less time to sell, and 2016 may be incomplete. The data may not include all digital sales, which could make PC look smaller than it is. The relations found are associations, not proof of cause.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook video_game_sales.ipynb
```

The dataset was provided by the TripleTen Data Analyst course and is not included here. To run the notebook, create a `data/` folder and place `games.csv` in it.

## About

Project developed during the TripleTen Data Analyst course, later revised and extended by Davi Djaymes Dalemole.

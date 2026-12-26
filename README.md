# Fantasy Again

Replay the 2020/21 Fantasy Premier League season in single-player mode. Pick a squad, make transfers, and decide when to use your chips. The game scores your team using real player performances across all 38 gameweeks.

> This project is no longer maintained. The source code and screenshots are preserved here for reference.

## What if you’d captained Son in Gameweek 2?

### Squad selection

The **Scout Picks** squad uses the full £100m budget on 15 players. With Mohamed Salah as captain, this team goes on to score 83 points in Gameweek 1.

![The full Scout Picks squad with all 15 places filled and £0.0m left in the bank](docs/screenshots/squad-selection.png)

### Transfers

After a two-point opener, Son Heung-min costs £8.9m. Swapping Pierre-Emerick Aubameyang for Son uses one free transfer and leaves £3.1m in the bank. Son takes the armband for Tottenham’s trip to Southampton.

![Transfer confirmation showing Aubameyang out, Son in, and one free transfer used](docs/screenshots/transfers.png)

### Gameweek results

Son scores four goals at Southampton. His 24 points double to **48** as captain, bringing the team’s total to **98 points** for Gameweek 2. With Salah as captain, the same lineup would have scored 77.

![Gameweek 2 results with Son on 48 points, Kane on 21, and Salah on 3](docs/screenshots/gameweek-2.png)

<details>
<summary>How Son earned 24 points</summary>

Son earned 20 points for four goals, two for playing 90 minutes, and two bonus points.

![Son’s player history and scoring breakdown for Tottenham’s 5–2 win at Southampton](docs/screenshots/son-points.png)

</details>

## Code and data

The game runs in the browser using React, Redux, and TypeScript. The [2020/21 season data](src/data/2020_2021) ships with the game, so replays work without a live FPL API.

Thanks to [vaastav](https://github.com/vaastav/Fantasy-Premier-League) for the historical Fantasy Premier League dataset.

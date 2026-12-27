---
layout: default
title: Projects
---

# Projects

[Home](./) | [About Me](about) | [Contact](contact)

---

## My Projects...

## Football Data Analysis


Here is my PL result frequency by goals analysis:

### Crosstabs 1 & 2:
### Probability a home team and an away team win based on the size of their lead
#### Home
|   home_lead |      Draw |      Loss |        Win |
|------------:|----------:|----------:|-----------:|
|          -9 |  0        | 100       |   0        |
|          -8 |  0        | 100       |   0        |
|          -7 |  0        | 100       |   0        |
|          -6 |  0        | 100       |   0        |
|          -5 |  0        | 100       |   0        |
|          -4 |  0        | 100       |   0        |
|          -3 |  0.630252 |  99.1597  |   0.210084 |
|          -2 |  5.42453  |  91.7453  |   2.83019  |
|          -1 | 19.5196   |  66.92    |  13.5604   |
|           0 | 53.2069   |  20       |  26.7931   |
|           1 | 16.5241   |   8.55537 |  74.9206   |
|           2 |  3.76547  |   1.23722 |  94.9973   |
|           3 |  0.655308 |   0       |  99.3447   |
|           4 |  0        |   0       | 100        |
|           5 |  0        |   0       | 100        |
|           6 |  0        |   0       | 100        |
|           7 |  0        |   0       | 100        |
|           8 |  0        |   0       | 100        |
|           9 |  0        |   0       | 100        |

#### Away
|   away_lead |      Draw |       Loss |       Win |
|------------:|----------:|-----------:|----------:|
|          -9 |  0        | 100        |   0       |
|          -8 |  0        | 100        |   0       |
|          -7 |  0        | 100        |   0       |
|          -6 |  0        | 100        |   0       |
|          -5 |  0        | 100        |   0       |
|          -4 |  0        | 100        |   0       |
|          -3 |  0.655308 |  99.3447   |   0       |
|          -2 |  3.76547  |  94.9973   |   1.23722 |
|          -1 | 16.5241   |  74.9206   |   8.55537 |
|           0 | 53.2069   |  26.7931   |  20       |
|           1 | 19.5196   |  13.5604   |  66.92    |
|           2 |  5.42453  |   2.83019  |  91.7453  |
|           3 |  0.630252 |   0.210084 |  99.1597  |
|           4 |  0        |   0        | 100       |
|           5 |  0        |   0        | 100       |
|           6 |  0        |   0        | 100       |
|           7 |  0        |   0        | 100       |
|           8 |  0        |   0        | 100       |
|           9 |  0        |   0        | 100       |

#### Analysis:
For both home and away, a team that had a 2 goal lead won 90% or more of the time. Home teams with a one goal lead won 75% of the time where as away teams with a one goal lead won only 67% of the time. Furthermore, away teams, in this scenario, lost 14% of the time compared to home teams who only lost 9% of the time. This indicates that a 1 goal lead for an away team is less of a secure lead than for a home team.

### Crosstabs 3 & 4
### Probability a home team and an away team win based on the total goals scored

#### Home
|   home_club_goals |     Draw |      Loss |      Win |
|------------------:|---------:|----------:|---------:|
|                 0 | 28.7328  | 71.2672   |   0      |
|                 1 | 33.4726  | 37.1122   |  29.4153 |
|                 2 | 22.9167  | 11.9599   |  65.1235 |
|                 3 |  7.34214 |  2.79001  |  89.8678 |
|                 4 |  1.3986  |  0.699301 |  97.9021 |
|                 5 |  1       |  0        |  99      |
|                 6 |  0       |  0        | 100      |
|                 7 |  0       |  0        | 100      |
|                 8 |  0       |  0        | 100      |
|                 9 |  0       |  0        | 100      | 

#### Away
|   away_club_goals |     Draw |     Loss |      Win |
|------------------:|---------:|---------:|---------:|
|                 0 | 21.4717  | 78.5283  |   0      |
|                 1 | 31.5169  | 47.0225  |  21.4607 |
|                 2 | 26.6129  | 17.1147  |  56.2724 |
|                 3 |  9.68992 |  7.36434 |  82.9457 |
|                 4 |  2.28571 |  1.14286 |  96.5714 |
|                 5 |  1.81818 |  0       |  98.1818 |
|                 6 |  0       |  0       | 100      |
|                 7 |  0       |  0       | 100      |
|                 8 |  0       |  0       | 100      |
|                 9 |  0       |  0       | 100      |

#### Analysis:
For both home and away, a team scoring 2 goals or more was more likely than not to win. The frequency of teams winning increases significantly with each goal scored until 6 goals (where 100% of teams scoring 6 goals or more won). For 1 to 3 goals scored, away teams won 8% less often than home teams.

### Conlcusions
The data shows that:
1. A PL team with a 2 goal lead is very likely to win (>90%)
2. Facing the same scenario, a team playing at home is more likely to win than one playing away
3. Teams that score 2+ goals win more often than not, with each additional goal past 2 significantly increasing the likelihood until 6 goals.


## Full Code
```python
# This is a sample Python script.
import os
from locale import normalize

# Press Shift+F10 to execute it or replace it with your code.
# Press Double Shift to search everywhere for classes, files, tool windows, actions, and settings.

import pandas as pd

def print_hi(name):
    # Use a breakpoint in the code line below to debug your script.
    print(f'Hi, {name}')  # Press Ctrl+F8 to toggle the breakpoint.

fodlerpath = r"C:\Users\cab03\.cache\kagglehub\datasets\davidcariboo\player-scores\versions\679"

def get_data (file):
    path = os.path.join(fodlerpath, file)
    df = pd.read_csv(path)
    return df

def add_score_at_time(df):
    df = df.sort_values(['game_id', 'minute'])

    home_scores = []
    away_scores = []

    for game_id, group in df.groupby('game_id'):

        home_id = group['home_club_id'].iloc[0]
        away_id = group['away_club_id'].iloc[0]

        home_score = 0
        away_score = 0

        for _, row in group.iterrows():

            if row['club_id'] == home_id:
                home_score += 1
            elif row['club_id'] == away_id:
                away_score += 1

            home_scores.append(home_score)
            away_scores.append(away_score)

    df['home_score'] = home_scores
    df['away_score'] = away_scores
    return df

def add_lead_size(df):
    df['home_lead'] = df['home_score'] - df['away_score']
    df['away_lead'] = df['away_score'] - df['home_score']
    return df

def get_result(row, home_team = True):
    home_goals = row['home_club_goals']
    away_goals = row['away_club_goals']

    if not home_team:
        home_goals, away_goals = away_goals, home_goals

    if home_goals > away_goals:
        return 'Win'
    elif home_goals < away_goals:
        return 'Loss'
    else:
        return 'Draw'


def add_result(df):
    df['home_result'] = df.apply(
        lambda  row: get_result(row, home_team = True),
        axis = 1)
    df['away_result'] = df.apply(
        lambda  row: get_result(row, home_team = False),
        axis = 1)
    return df

def create_data():
    pl_games = get_data(r"games.csv")
    pl_games = pl_games[pl_games.competition_id == "GB1"]
    game_events = get_data(r"game_events.csv")
    game_events = game_events[game_events.type == "Goals"]
    combined = pd.merge(pl_games, game_events, on="game_id", how ='left')
    combined = combined[
        ['game_id', 'season', 'round', 'home_club_goals', 'away_club_goals', 'home_club_id', 'away_club_id', 'minute',
         'club_id']]
    combined = add_score_at_time(combined)
    combined = add_lead_size(combined)
    combined = add_result(combined)
    combined.to_csv(r"C:\Users\cab03\Desktop\Learning\Portfolio\Python\PLWinProbability\CombinedData.csv", index=False)
    return combined

def result_frequency_by_lead_size(df):
    h_summary = pd.crosstab(df['home_lead'],
                            df['home_result'],
                            normalize = 'index'
                          ) * 100
    a_summary = pd.crosstab(df['away_lead'],
                            df['away_result'],
                            normalize='index'
                            ) * 100
    print(h_summary, a_summary)

def result_frequency_by_goals_scored(df):
    df = df.drop_duplicates(subset=['game_id'], keep='last')
    h_summary = pd.crosstab(df['home_club_goals'],
                            df['home_result'],
                            normalize = 'index'
                          ) * 100
    a_summary = pd.crosstab(df['away_club_goals'],
                            df['away_result'],
                            normalize='index'
                            ) * 100
    print(h_summary, a_summary)

# Press the green button in the gutter to run the script.
if __name__ == '__main__':
    df = create_data()
    result_frequency_by_lead_size(df)
    result_frequency_by_goals_scored(df)

# See PyCharm help at https://www.jetbrains.com/help/pycharm/
```

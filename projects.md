# Projects

[Home](./) | [About Me](about) | [Contact](contact)

---

## My Projects...

## Football Data Analysis

Here is my PL result frequency by goals analysis:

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

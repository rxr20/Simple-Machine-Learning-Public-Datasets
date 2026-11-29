# Player Season Goal Contributions Dataset

A season-level dataset for experimenting with Machine Learning models that estimate a football player's goals plus assists in a target season from their previous three seasons and known league context.

## Source

Compiled from the public [Football Data from Transfermarkt dataset on Kaggle](https://www.kaggle.com/datasets/davidcariboo/player-scores). The upstream project describes the source data and its tables in the [dataset repository](https://github.com/dcaribou/transfermarkt-datasets).

This is a derived dataset. Please retain attribution to the upstream dataset and follow the license and terms shown on its Kaggle page.

## File

- `player_season_training.csv`: 13,667 rows and 44 columns.
- Each row represents one player and one non-overlapping four-season block.
- S1, S2, and S3 are the three feature seasons. S4 is the following target season.
- The blocks are anchored at each player's first recorded domestic-league season. A season belongs to at most one block per player.
- Rows are included when the player has a recorded appearance in S4. A target of 0 means the player appeared but had no recorded goals or assists.

## What the columns mean

### Player and block identifiers

- `player_id`: upstream player identifier; useful for tracking records, but should not be a model feature.
- `S1_season`, `S2_season`, `S3_season`, `S4_season`: upstream season labels for this block.
- `age_at_S4`: age estimated as of July 1 of the S4 season.
- `position`, `sub_position`, `foot`, `height_in_cm`, `country_of_citizenship`: player profile fields from the upstream players table.

### Season columns

For each of S1, S2, and S3:

- `Sx_league`: competition ID for the domestic league where the player logged the most minutes that season.
- `Sx_league_tier`: tier parsed from the competition's subtype (for example, first tier becomes 1).
- `Sx_appearances`: number of recorded domestic-league appearance rows that season.
- `Sx_starts`: starting-lineup entries recorded for those appearances.
- `Sx_minutes`: total minutes played.
- `Sx_goals`, `Sx_assists`: total goals and assists.
- `Sx_goal_contributions_per_90`: (goals + assists) × 90 / minutes; 0 when minutes are 0.
- `Sx_yellow_cards`, `Sx_red_cards`: recorded card totals.

For S4:

- `S4_league`: competition ID where the player logged the most minutes in S4.
- `S4_league_tier`: that competition's tier.
- `S4_goal_contributions`: target value, calculated as S4 goals + S4 assists across recorded domestic-league appearances.

Season statistics are summed across the player's domestic-league competitions for that season. The league and tier columns identify the competition with the most minutes.

## How it was compiled

The generator script uses these upstream tables:

- `games.csv` maps each game to its season and competition.
- `competitions.csv` selects domestic leagues and supplies tier labels from `sub_type`.
- `appearances.csv` supplies appearances, minutes, goals, assists, and cards. Records are aggregated by player, season, and domestic competition, then combined into seasonal totals.
- `game_lineups.csv` supplies starting-lineup entries.
- `players.csv` supplies profile fields and date of birth.

The generated training examples use non-overlapping four-season blocks for each player: S1–S3 are inputs and S4 is the target.

## Important interpretation notes

- S4 league and tier are included as contextual inputs. In this compiled file they are selected from the player's S4 appearances, using the competition with the most minutes. This is a retrospective label. For a real pre-season prediction, use the league known before the season starts.
- Competition tiers are parsed from the upstream competition subtype. A tier number is a simple label and does not guarantee that leagues in different countries are directly comparable.
- If a player has no recorded domestic-league appearance in one of S1–S3, that season's counts are 0 and its league fields are blank.
- Position, foot, height, and citizenship come from the player profile snapshot, not a historical profile snapshot for every season.
- The source has no player rating/grade, distance-run, or passes-completed fields.


## References

- [Kaggle dataset](https://www.kaggle.com/datasets/davidcariboo/player-scores)
- [Upstream dataset documentation](https://github.com/dcaribou/transfermarkt-datasets)



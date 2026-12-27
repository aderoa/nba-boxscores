# Players the NBA's season game log leaves out (added 27 December 2026)

The archive was built from stats.nba.com `leaguegamelog`, and that log omits some players
altogether: in 706 team-games the players of one team did not add up to the team's score.
The NBA's own box score page for each game (`nba.com/game/<gameId>/box-score`) does carry
them, with a blank name and an older id, which is very likely why the log drops them.

## What was added
700 rows, read from those box score pages, in the archive's own format and filed under the
id and name the same player has elsewhere in the archive:

| Player | Rows | Seasons | Id on the page | Id used |
|---|---|---|---|---|
| Loy Vaught | 474 | 1990-91 to 1995-96 (LAC) | 78412 | 919 |
| Ike Austin | 91 | 1991-92 to 1993-94 (UTH, PHL) | 822134 | 1134 |
| Ed O'Bannon | 64 | 1995-96 (NJN) | 77741 | 709 |
| Robert Werdann | 39 | 1992-93 (DEN), 1995-96 (NJN) | 78493 | 438 |
| Marques Johnson | 12 | 1984-85 (LAC) | 822454 | 77160 |
| John Coker | 4 | 1995-96 (PHX) | 78655 | 715 |
| 12 others | 16 | 1984-85 to 1990-91, one or two games each | | |

`rows_added.ndjson` has every row, with the page's id as `nbaLegacyId`.

Who is who was settled by the points, game by game, against BoxScoreLab's `data_history.bin`,
which has these players: Loy Vaught's 474 rows and Ed O'Bannon's 64 agree exactly.

Rows were inserted in date and game order; no existing row was changed or removed.

## Where the NBA's page itself has holes
A stat the page does not have is stored as null, as everywhere else in the archive, never as 0:
- Ed O'Bannon 1995-96 (64 rows) and Ike Austin 1993-94 (14 rows): the page has offensive
  rebounds only, so `dreb` and `reb` are null.
- Marques Johnson 1984-85 (12 rows) and seven single games of 1985-86 and 1986-87 (Robert Reid
  twice, Ed Pinckney, Jay Vincent, Pete Williams, Hot Rod Williams): the page has the shooting
  and points only, so minutes, rebounds, assists, steals, blocks, turnovers and fouls are null.

## How it was read
For each short team-game: the players on that side of the page with a blank name, taken when
their points equal the shortfall. Then, for each player found in three or more games of a
season, every other game of his team that season was read for games he played without scoring.

## What is still short
- `not_added.csv`: 12 rows whose player could not be identified (ten from 1984-85, one from
  1960-61, one from 1990-91). Not added.
- After this, from 1990-91 to 1995-96 one team-game is still short (it was 586). 1984-85 to
  1986-87 have 14 left. Seasons before 1984-85 were not looked at beyond reading the pages:
  79 team-games there do not add up and have no blank-name player.
- `player_index.json` and `timelines.ndjson` are not rebuilt here.

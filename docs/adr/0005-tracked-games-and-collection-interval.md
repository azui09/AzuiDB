# 0005. Tracked games, collection interval and recent releases

- Status: Accepted
- Date: 2026-11-26

## Context

Steam only gives the player count right now, so AzuiDB must collect it on a schedule to build a history. We need to decide which games are followed, how often they are sampled, and where the "top 10 recent releases" table gets its games from.

A check on 2026-11-26 found:

- `GetGamesByConcurrentPlayers` and `GetMostPlayedGames` return 100 games each. Their union was 116 games (16 only in the weekly chart).
- Among those 116, 7 were released in the last 30 days, ranked between 4th and 90th by players right now.
- 116 `appdetails` calls, one every 1.5 s, were all answered (no rate limiting seen).

## Decision

- **Tracked games** are the union of both chart endpoints, refreshed on every collection. A game that leaves both charts stops being sampled; its history stays.
- **Collection interval** is 30 minutes. Each run stores one player count per tracked game. Counts for games in the concurrent chart come from that chart; games only in the weekly chart need one `GetNumberOfCurrentPlayers` call each.
- **Recent releases** are tracked games whose release date is within the last 30 days and not `coming_soon`, ordered by players right now. No separate release list is used.

## Alternatives considered

- **Every 15 minutes:** a smoother curve, but twice the rows and Steam calls, and trends on this scale show up over hours, not minutes.
- **Every hour:** fewer rows, but a short spike after a patch or a launch can be missed.
- **Only the concurrent chart:** misses games that are climbing in the weekly chart, which is evidence the AI uses.
- **Store `featuredcategories` → `new_releases`:** lists the latest releases by date, regardless of popularity (mostly very small games), so it does not answer "which recent releases are taking off".
- **Store search with `filter=popularnew`:** with `json=1` it ignored the filter and returned old games (Counter-Strike 2, Dota 2).

## Consequences

- About 116 games × 48 runs = ~5,600 player-count rows per day, roughly 2 million per year (an estimate, a few hundred MB with the index). Postgres handles this without special care; an index on game and collection time keeps the queries fast.
- The recent releases table may show fewer than 10 games in a weak month (7 on 2026-11-26). It only shows releases big enough to reach the charts, as stated in the README limitations.
- `appdetails` is called once per new game, not on every run, since names and release dates are stored.

# Boost X Daily — 4 Quotes from @hytamgtzz

[![make.fun · boost-x-daily-20261205-0800](https://make.fun/badge/boost-x-daily-20261205-0800.svg)](https://make.fun/bounty/boost-x-daily-20261205-0800)
[![rank](https://make.fun/badge/boost-x-daily-20261205-0800/durov001/boost-x-daily-20261205-0800/rank.svg)](https://make.fun/bounty/boost-x-daily-20261205-0800)
[![reward](https://make.fun/badge/boost-x-daily-20261205-0800/durov001/boost-x-daily-20261205-0800/reward.svg)](https://make.fun/bounty/boost-x-daily-20261205-0800)

Four quote posts from the public X account [@hytamgtzz](https://x.com/hytamgtzz), each quoting a different @makefunai post in fresh words, carrying @makefunai and the play code `makefun-nomad-iris-hive`, plus a like on each answered post. $100 shared by the top 50, deadline 6 December 2026, 08:00 UTC.

## The four quotes answer

1. **The Jacky Chou story** — picked up Cursor three weeks before launch and built LocalRank, SEO software doing $757K.
2. **The space exploration game bounty** — build the best space exploration game, judged in the open, paid in USDC if it wins.
3. **The Jonny Miller story** — never wrote a line of code, then rebuilt his anxiety app Stateshift with Claude Code and Codex; it now makes around $15K a month.
4. **The Oren story** — the first version of Recipe One, a recipe and meal-planning app, was vibe-coded with Claude; verified revenue is already past $25,000.

The posts are listed in [`POSTS.json`](POSTS.json).

## How it works

`main.ts` (Node 22, standard library only) reads `POSTS.json` from `MAKEFUN_BOT_DIR` (default `/bot`), validates it — an object with a `posts` array of 1 to 4 URLs of the form `https://x.com/<handle>/status/<digits>` — and copies it to `MAKEFUN_OUTPUT_DIR` (default `/output/POSTS.json`). The score comes from the posts themselves: 2 points per repost and per quote, 1 point per like, summed over all four posts.

## License

MIT — see [LICENSE](LICENSE).

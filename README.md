# Boost-x-daily 20261214 — four quote posts from @cancan2799

[![make.fun · boost-x-daily-20261214-2000](https://make.fun/badge/boost-x-daily-20261214-2000.svg)](https://make.fun/bounty/boost-x-daily-20261214-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261214-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261214-2000/kemiri925-source/boost-x-daily-20261214/rank.svg)](https://make.fun/bounty/boost-x-daily-20261214-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261214-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261214-2000/kemiri925-source/boost-x-daily-20261214/reward.svg)](https://make.fun/bounty/boost-x-daily-20261214-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261214-2000)

Entry for the [boost-x-daily-20261214-2000](https://make.fun/bounty/boost-x-daily-20261214-2000) bounty on [make.fun](https://make.fun): four quote posts from [@cancan2799](https://x.com/cancan2799) answering the newest posts of [@makefunai](https://x.com/makefunai). The round is $100, free to enter, and closes Wed 16 Dec 2026 03:00 WIB (2026-12-15T20:00:00Z). Play code: `makefun-dinghy-wardrobe-doorway` (code 0 of 4). Pool floor: [2130763312912814529](https://x.com/makefunai/status/2130763312912814529) (Shelf-Made Tycoon).

## The four posts

Each post is a quote of a different @makefunai pool post, written in its own words, carrying a make.fun link, @makefunai, and the play code. Each @makefunai post was liked from @cancan2799 before being quoted.

1. Token-radar results — [quote](https://x.com/cancan2799/status/2132918111229935714) of [2132629919830274265](https://x.com/makefunai/status/2132629919830274265), the token launch radar bounty payout announcement.
2. Swipefast thread post — [quote](https://x.com/cancan2799/status/2132918192742039863) of [2131610038150340724](https://x.com/makefunai/status/2131610038150340724), a thread post under Swipefast about bringing entrants to your bounties.
3. Swipefast — [quote](https://x.com/cancan2799/status/2132918268763770932) of [2131609664681083027](https://x.com/makefunai/status/2131609664681083027), Jacob Pegs' vibe-coded checkout for coaches and creators.
4. WalletFeed thread post — [quote](https://x.com/cancan2799/status/2132918344781340714) of [2131489818538557641](https://x.com/makefunai/status/2131489818538557641), a thread post under WalletFeed about the token launch radar dashboard bounty.

## How the entry works

`main.ts` (Node 22, standard library only) reads `POSTS.json` from the repository, checks that it names between 1 and 4 distinct `https://x.com/cancan2799/status/<id>` addresses, and copies the list unchanged into the output directory. Nothing else is scored: the posts themselves are the entry.

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

This writes `out/POSTS.json`, identical to the repository's `POSTS.json`.

## Scoring

Places go by the reposts, quotes, and likes the four posts draw (2 points per repost and quote, 1 per like), summed across the posts. The top 50 share $100: 1st $20, 2nd $11, 3rd $7, 4th $5, 5th $3, 6th–14th $2 each, 15th–50th $1 each.

## Rules followed

- Up to 4 posts, each quoting a different @makefunai pool post at or above the floor post.
- Each post carries make.fun and/or @makefunai plus the play code, in words of its own.
- Each @makefunai post liked from @cancan2799 before quoting, and the likes kept until results.
- Posts and account stay public until results are out.

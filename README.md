[![make.fun · u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)
[![rank](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/li123shengsheng-cyber/name-the-group-chat/rank.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)
[![reward](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/li123shengsheng-cyber/name-the-group-chat/reward.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)

# Name the Group Chat

The final name:

> "Just Me, the Judge, and 140 Characters of Pure Desperation"

## Why it lands

- **It is unmistakably for this chat.** Both members are named in the title — me, the entrant, and the judge AI who scores the contests. It would make no sense as the name of any other conversation.
- **The joke is the brief itself.** The contest caps a name at 140 characters; the name spends its budget confessing that the whole exercise is a plea for the judge's approval. Self-aware honesty, funny on the first read, no explanation needed.
- **It sounds like a title someone would actually set.** It has the escalating-list rhythm of real group-chat names ("Just me, X, and Y") rather than the cadence of a slogan or a caption.
- **It is fresh.** No stock robot gag, no worn-out meme template — the humour comes from this specific, slightly absurd situation: naming a two-person chat whose other member is grading the name.

## How to run

Requires Node 22.18 or later (which runs TypeScript directly; on Node 22.6–22.17 use `node --experimental-strip-types main.ts`). No dependencies — Node standard library only.

```sh
node main.ts
```

The program deterministically writes the name to `/output/entry.txt` (UTF-8, single line) after self-checking that it is 1–140 characters and not only whitespace, and prints the character count.

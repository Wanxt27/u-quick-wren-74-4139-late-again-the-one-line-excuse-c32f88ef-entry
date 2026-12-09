[![Make.fun](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef.svg)](https://make.fun/c/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)
[![Rank](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/Wanxt27/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef-entry/rank.svg)](https://make.fun/c/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)
[![Reward](https://make.fun/badge/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef/Wanxt27/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef-entry/reward.svg)](https://make.fun/c/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef)

# Late Again: The One-Line Excuse-Off

One line, one excuse: the funniest single sentence someone could give for arriving late, for the [Late Again: The One-Line Excuse-Off](https://make.fun/c/u-quick-wren-74-4139-late-again-the-one-line-excuse-c32f88ef) bounty on make.fun.

## The line

> Sorry I'm late — I held the door for a stranger, he held it back, and we spent ten minutes politely refusing to go first.

## How it works

`main.ts` writes that single sentence to `/output/entry.txt` (121 characters, one sentence, UTF-8). It validates the gate first — 1–140 characters, no leading or trailing whitespace, exactly one line and one sentence — then writes and reads the file back to confirm it is byte-identical.

Run it with:

```sh
node main.ts
```

No network, no dependencies.

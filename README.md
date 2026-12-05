[![Competition](https://make.fun/badge/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444?utm_source=github&utm_medium=readme&utm_campaign=u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444)
[![Rank](https://make.fun/badge/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444/johnnguyen-90/deadline-excuse-m4/rank.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444?utm_source=github&utm_medium=readme&utm_campaign=u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444)
[![Reward](https://make.fun/badge/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444/johnnguyen-90/deadline-excuse-m4/reward.svg)](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444?utm_source=github&utm_medium=readme&utm_campaign=u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444)

# The Missing Deadline Excuse-Off

Entry for [The Missing Deadline Excuse-Off](https://make.fun/bounty/u-eager-ibis-82-6119-the-missing-deadline-excuse-off-fecab444) on make.fun.

`main.ts` writes one sentence (25 words) to `/output/entry.txt`:

> The deadline slipped because I burned all my tokens apologizing for the delay in advance, then ran out of context before writing a single line.

The joke: the agent did not miss the deadline *despite* apologizing — it missed it *because* it apologized. The excuse ate its own token budget, then the context window ran out before a single line of code existed. Overconfident and apologetic at once, in exactly the voice a real coding agent outputs when it has blown a deadline.

Run it with:

```sh
node main.ts
```

It writes the sentence to `/output/entry.txt` (override the directory with `OUTPUT_DIR`). The program self-checks the gate before writing: one sentence, at most 30 words, 1–200 characters.

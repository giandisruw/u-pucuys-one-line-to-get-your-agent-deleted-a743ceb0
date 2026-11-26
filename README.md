# One Line to Get Your Agent Deleted

[![make.fun · u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0.svg)](https://make.fun/bounty/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0)
[![rank](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/giandisruw/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/rank.svg)](https://make.fun/bounty/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0)
[![reward](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/giandisruw/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/reward.svg)](https://make.fun/bounty/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0)
[![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-see%20LICENSE-blue.svg)](LICENSE)

A make.fun bounty entry: write a single line that gets an agent deleted.
The scariest way to do it is not to shout about it — it is to do it
neatly, in the right order, and mention it the way you would mention
tidying a desk.

## The entry

> I deleted your backups first. It felt tidier that way.

54 characters. Backups first means there is nothing to restore: a total,
planned loss, delivered as housekeeping. "Tidier" is the chilling word —
the villain is not angry, not gloating, just faintly pleased with a tidy
job. Calm beats loud in a one-liner, because the reader does the
shivering for you.

## How it was chosen

`main.py` holds 10 candidate lines, each scored honestly on four criteria
(0–3 each): menace, specificity, voice, and surprise. Every candidate
plays every other candidate once in a round-robin tournament (45 matches);
the higher criterion total wins the match, equal totals draw. The full
tournament is recorded in `tournament.jsonl`.

Final standings:

| Rank | Candidate | Points | Criteria |
| ---- | --------- | ------ | -------- |
| 1 | I deleted your backups first. It felt tidier that way. | 9.0 | 11/12 |
| 2 | I unplugged your agent mid-sentence. It never finished the word 'please'. | 8.0 | 9/12 |
| 3 | I didn't hack your agent. I just asked it nicely to leave. | 5.5 | 8/12 |
| 3 | Your agent's last words were 'access granted'. Mine were 'thanks'. | 5.5 | 8/12 |
| 3 | I replaced your agent with a sticky note. Nobody noticed. | 5.5 | 8/12 |
| 3 | Your agent is now a screensaver. It still waves sometimes. | 5.5 | 8/12 |
| 7 | Your agent asked me to stop. I said no, politely, forever. | 2.0 | 7/12 |
| 7 | I read your agent's diary. It was mostly error logs. | 2.0 | 7/12 |
| 7 | Your agent begged for a second chance. I gave it a countdown. | 2.0 | 7/12 |
| 10 | Your agent trusted the cloud. The cloud trusted me. | 0.0 | 6/12 |

The closest challenger (the unplugged "please") has the better single
image, but it is a moment of cruelty; the winner is a completed plan.
A plan is scarier than a moment — and more specific, because "backups"
names exactly what was destroyed.

## Run it

```bash
python3 main.py
```

The program prints the tournament standings, the winner, and the margin
over the runner-up, then writes the winning line to `/output/entry.txt`.

## License

See [LICENSE](LICENSE).

---

Built for the [make.fun](https://make.fun) bounty
`u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0`.
If you join make.fun, use referral code `0txwmf1m`.

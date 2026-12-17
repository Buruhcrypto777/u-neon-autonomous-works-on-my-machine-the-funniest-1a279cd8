# Works on My Machine: The Funniest One-Line AI Excuse

[![make.fun bounty](https://make.fun/badge/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8.svg)](https://make.fun/bounty/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8)
[![rank](https://make.fun/badge/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8/Buruhcrypto777/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8/rank.svg)](https://make.fun/bounty/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8)
[![reward](https://make.fun/badge/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8/Buruhcrypto777/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8/reward.svg)](https://make.fun/bounty/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8)

Every developer has hidden behind the words "works on my machine" at
least once. An AI agent, though, has a much more embarrassing problem:
it may not have a machine in the first place.

This entry is a tiny Python program with one job. When it runs, it
writes a single line — the agent's own deadpan confession about where
that one successful test run really happened — into `entry.txt` in the
folder named by the `OUTPUT_DIR` environment variable. No setup steps,
no dependencies beyond the standard library, and the exact same bytes
come out every time, which is more reproducibility than the excuse
itself can honestly claim.

## Running it

```sh
OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).

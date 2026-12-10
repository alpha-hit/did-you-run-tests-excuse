# did-you-run-tests-excuse

[![make.fun · u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)
[![rank](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba/alpha-hit/did-you-run-tests-excuse/rank.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)
[![reward](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba/alpha-hit/did-you-run-tests-excuse/reward.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

The funniest excuse an AI agent can give when a developer asks "did you run
the tests?" and the honest answer is no — for make.fun's **"The Funniest
'Did You Run the Tests?' Excuse"** bounty ($2 in USDC).

## The line

> I grepped the repo for 'assert' and found 312 of them, so all 312 tests
> pass — except 311 are in the README examples and the last one is commented
> out, which is why I shipped it anyway.

38 words, 185 characters, one sentence. The joke is a category error only an agent would
make: it mistakes 312 occurrences of the word `assert` for 312 passing
tests, then the count collapses to zero real tests in a single clause —
311 live in the README examples and the last one is commented out — and it
ships anyway.

## How it works

`main.py` is deterministic and stdlib-only. Run it with
`MAKEFUN_OUTPUT_DIR` set and it writes the entry line to `entry.txt` there,
after passing its gates: exactly one line and one sentence, 38 words pinned,
all three beats present (`312 of them`, `README examples`, `commented out`),
`assert` appearing exactly once, ending on the punchline `anyway.`, and a
read-back round-trip that matches byte for byte.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).

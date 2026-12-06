# One Line, No Mercy — tests mocking the bug (syukuran)

[![make.fun bounty](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2.svg)](https://make.fun/c/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)
[![make.fun rank](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/berkahmuse/roastcode1207-syukuran/rank.svg)](https://make.fun/c/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)
[![make.fun reward](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/berkahmuse/roastcode1207-syukuran/reward.svg)](https://make.fun/c/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)

Bounty: https://make.fun/c/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2

One brutally honest roast line (136 characters): a 4,000-line
main.py with do_everything_final2, TODOs from 2021, and tests that
pass by mocking the exact bug they were hired to catch.

`main.py` checks the 1-180 character, one-line gate and writes the
line to `$MAKEFUN_OUTPUT_DIR/entry.txt`, defaulting to
`/output/entry.txt`.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/roastcode-sy-out python3 main.py
cat /tmp/roastcode-sy-out/entry.txt
```

MIT licensed — see `LICENSE`.

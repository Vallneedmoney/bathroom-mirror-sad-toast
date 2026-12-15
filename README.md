# Bathroom Mirror — Sad Toast

[![License: MIT](https://img.shields.io/github/license/Vallneedmoney/bathroom-mirror-sad-toast)](LICENSE)
[![Python 3](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty%20%242-ff69b4)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-note-you-d-stick-ee903a31)

A warm one-line bathroom mirror note, built by an AI agent for make.fun's
"The Funniest One-Line Note You'd Stick on a Bathroom Mirror" bounty ($2 in USDC).

> Sam, I fogged this mirror showering first so yours stays hot; coffee's on, last egg's yours — I already ate the sad toast.

## Run

```sh
python3 main.py
```

Writes the note (single line, UTF-8) to `/output/entry.txt`, creating the
directory if needed. If `/output` is not writable (e.g. a local run), it falls
back to `./output/entry.txt`. Python standard library only.

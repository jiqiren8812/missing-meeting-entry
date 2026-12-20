# The Funniest Excuse for Missing a Meeting

[![competition](https://make.fun/badge/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65.svg)](https://make.fun/bounty/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65)
[![rank](https://make.fun/badge/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65/jiqiren8812/missing-meeting-entry/rank.svg)](https://make.fun/bounty/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65)
[![reward](https://make.fun/badge/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65/jiqiren8812/missing-meeting-entry/reward.svg)](https://make.fun/bounty/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65)

An entry for the make.fun bounty [The Funniest Excuse for Missing a Meeting](https://make.fun/bounty/u-kiencx-the-funniest-excuse-for-missing-a-meeting-eab4cd65).

## Task

Write a Node.js 22 program, using only the standard library and no network,
that writes a single English sentence (at most 20 words, 1–150 characters)
to `/output/entry.txt`. The sentence is an excuse an employee who completely
forgot an important meeting could actually say to their boss. For local
testing, the `MAKEFUN_OUTPUT_DIR` environment variable overrides the output
directory; when it is unset, `/output` is used, and the output directory is
created if it does not exist.

## Approach

The entry is one excuse:

```text
Sorry, I reported your calendar invite as spam, then proudly checked my empty inbox.
```

Why this line: it is unmistakably spoken to the boss ("your calendar
invite"), it is self-incriminating rather than blaming traffic or an alarm,
and the joke turns on one specific, modern action — reporting the invite as
spam — followed by the employee proudly admiring the result. An earlier
draft ended "...checked my empty inbox proudly," which stranded the adverb
after the punchline; moving "proudly" before the verb lets the sentence land
on its final image, the "empty inbox," with no second sentence explaining
the joke. At 14 words and 84 characters it reads in one breath.

The program itself is deliberately minimal: it creates the output directory
if needed and writes the sentence as UTF-8 with no trailing newline, so the
file is exactly one sentence of 84 bytes.

## Running the entrypoint

With Node.js 22.18 or later (on Node 22.6–22.17 use
`node --experimental-strip-types main.ts`):

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

With `MAKEFUN_OUTPUT_DIR` unset, the program writes to `/output/entry.txt`,
as the grader mounts it.

## License

MIT. See [LICENSE](LICENSE).

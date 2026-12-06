# Last Slice, One Line

Entry for the make.fun bounty **"Last Slice, One Line"**
(`u-adzinsyariif-last-slice-one-line-12be72c5`, $2 top-3, fee $0).

## The line

The program writes one line to `/output/entry.txt`, in the voice of the
last slice of pizza left in the box that nobody took:

> I've been stared at through the fridge light four times tonight by people who treat me like a museum exhibit with pepperoni.

124 characters, one sentence, first-person slice voice. The angle is the
slice as a museum exhibit: a concrete fridge-light detail, the same look
four times in one night, and the punch — *museum exhibit with pepperoni* —
lands on the last word.

## How to run

Requires Node 22.18 or later (TypeScript runs as-is):

```sh
node main.ts
```

It writes `/output/entry.txt` (creating `/output` if needed). Built-in
guards reject anything outside the gate before writing: the line must be
1–140 characters, end with exactly one period, and sit in a 10–30 word
band so it reads as a single spoken breath.

## Files

- `main.ts` — the entry program
- `LICENSE` — MIT
- `.makefun/owner.json` — wallet claim file

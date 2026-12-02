# Caveman++

Caveman-style compression for Claude's **thinking**, normal prose for **you**.

[Caveman](https://github.com/JuliusBrussee/caveman) saves tokens by making Claude talk in fragments, but then you have to read those fragments. Caveman++ moves the compression to the part you don't read: Claude's internal reasoning and its short notes between tool calls. Final replies, questions and explanations stay in clear, full sentences.

## Install

```sh
claude plugin marketplace add BalaMithran/caveman-plus-plus
claude plugin install caveman-plus-plus@caveman-plus-plus
```

It activates from the next session. Don't enable it together with Caveman, which would compress your replies again.

## Use

- One session off: say "stop caveman++" or "normal mode".
- Fully off: `claude plugin disable caveman-plus-plus@caveman-plus-plus`

## How it works

A SessionStart hook prints [hooks/instructions.md](hooks/instructions.md) into Claude's context. That's the whole plugin. Edit that file to tune it.

## Caveats

- Claude follows style instructions for its replies reliably, but for its thinking less so. Compare output tokens (`/cost`) with the plugin on and off to see what it saves you.
- It is told to compress words, not reasoning, but very terse thinking can still hurt on hard problems. Disable it for tricky debugging if you see quality drop.

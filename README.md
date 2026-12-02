# Caveman++

Caveman-style compression for Claude's **thinking**, normal prose for **you**.

[Caveman](https://github.com/JuliusBrussee/caveman) saves tokens by making Claude talk in fragments, but then you have to read those fragments. Caveman++ moves the compression to the part you don't read: Claude's internal reasoning and its short notes between tool calls. Final replies, questions and explanations stay in clear, full sentences.

## What it does

- **Short private thinking.** Claude's internal reasoning is written tersely. It shortens the words, not the reasoning.
- **Readable replies.** Anything you read is in normal full sentences.
- **No recaps.** Replies don't repeat what tool output already showed (diffs, test logs, file lists). They're short because they leave things out, not because the wording is squeezed.
- **One-line status updates.** A short sentence per phase of work, neither silence nor running commentary.
- **Hands off your comments.** Existing code comments, docstrings, commit messages and docs are never deleted or shortened unless the task is about them.
- **Small footprint.** About 400 tokens, injected once per session, with no reminder on every turn.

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

## Lessons from Caveman's issue tracker

- Asking for the final answer in clear prose was proposed to Caveman and declined ([#510](https://github.com/JuliusBrussee/caveman/issues/510)). That's the gap Caveman++ fills.
- Banning all notes between tool calls made Claude go silent on long tasks ([#1127](https://github.com/JuliusBrussee/caveman/issues/1127)), so Caveman++ allows one line per phase.
- Caveman led Claude to delete existing code comments ([#278](https://github.com/JuliusBrussee/caveman/issues/278)), so Caveman++ forbids it explicitly.
- Caveman's instructions cost 1,000–1,500 input tokens per turn ([#1631](https://github.com/JuliusBrussee/caveman/issues/1631)). Caveman++ injects its rules once per session.

## Caveats

- Asking Claude to compress its thinking may not work: people who tried it with Caveman found Claude agreed and then kept thinking verbosely ([#348](https://github.com/JuliusBrussee/caveman/issues/348)). It costs nothing to ask, but measure it.
- Any SessionStart hook makes Claude Code skip a small background call that generates the session title ([#1519](https://github.com/JuliusBrussee/caveman/issues/1519)). Compare against a do-nothing hook so that isn't counted as savings.
- Independent benchmarks of Caveman found little or no change in total cost, since cache reads dominate ([#1519](https://github.com/JuliusBrussee/caveman/issues/1519), [#1323](https://github.com/JuliusBrussee/caveman/issues/1323)). Compare output tokens (`/cost`) with the plugin on and off to see what it saves you.
- It is told to compress words, not reasoning, but very terse thinking can still hurt on hard problems. Disable it for tricky debugging if you see quality drop.

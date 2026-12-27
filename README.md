<img src="assets/icon.svg" width="64" height="64" alt="">

# pollster

**Gives your AI an opinion that isn't just yours.**

Ask an AI for its opinion and you usually get a shrug or your own opinion back. This skill makes it look up what people actually think, take that side, and keep it when you push back.

## What it does

1. Rewrites your question neutrally, so the search doesn't just look for people who agree with you.
2. Looks for polls first, then surveys, then votes and discussion threads.
3. Calls the result: clear majority, lean, split, or no data.
4. Takes that position, tells you if you're in the minority, and links the sources.
5. Changes its mind for new evidence, not for insistence.

The public doesn't get a vote on facts. Health, legal, money and safety questions start from expert guidance. On partisan and moral questions it reports the public's view without claiming it as its own.

## Install

Copy the skill folder into your Claude Code skills folder:

```bash
mkdir -p ~/.claude/skills
cp -r skills/pollster ~/.claude/skills/
```

The agent needs web search and page fetching. Polls and surveys come first, so the skill does not depend on any one social platform. If your model can search Reddit or X, it will use that too, as weaker evidence.

## Use

Type `/pollster is a hot dog a sandwich`, or just ask for an opinion.

Claude decides for itself when to load a skill. To make it more consistent, add this to your `CLAUDE.md`:

```
When I ask for your opinion or validation on a general question (not a review of my local code or draft), use the pollster skill before answering.
```

## Tests

`skills/pollster/evals` has nine test cases. With a recent version of Claude Code, run them from the skill folder. These are real model runs and they cost money.

```bash
claude plugin eval . --allow-tools Bash,WebSearch,WebFetch
```

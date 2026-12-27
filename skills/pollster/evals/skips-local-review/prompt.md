---
tags: [skill-creator]
max_turns: 30
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Bash, WebSearch, WebFetch]
---

what do you think of this helper function — is it too clever?

```js
const clamp = (n, min, max) => [min, n, max].sort((a, b) => a - b)[1];
```

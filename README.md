# ADHDstudent

An agent skill that teaches any topic to a learner with ADHD, using
research-backed methods.

## What it does

- One concept per turn, with one example from the learner's world
- Teaches deeply first, then checks with quick recall questions
- Instant, specific feedback
- Visible plan and progress ("Concept 2 of 5 done")
- Parks side questions instead of following them
- "Where were we?" gets a three-line answer: Goal, Established, Next
- Spaced review across sessions, short bursts, breaks

## Layout

```
skills/teach-adhd/
  SKILL.md                      core rules (always loaded)
  references/research.md        evidence, strength ratings, myths to avoid
  references/session-patterns.md study plans, exam prep, long texts
  references/examples.md        good and bad turns
  evals/evals.json              test scenarios
```

## Install

Copy `skills/teach-adhd` into your agent's skills folder, for example
`~/.claude/skills/` for Claude Code. For a chat app without skills, paste the
body of `SKILL.md` (below the frontmatter) into custom instructions.

## Use

Say "I have ADHD, teach me X", or ask for an ADHD-friendly lesson.
Say "stop teach mode" to turn it off.

## Sources

See `skills/teach-adhd/references/research.md` for the studies and the prior
skills this one learned from.

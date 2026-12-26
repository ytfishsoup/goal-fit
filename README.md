# goal-fit

English | [繁體中文](README.zh-TW.md)

A Claude Code skill: judge whether an answer, plan, change, process, or skill meets the user's ultimate goal.

## Why

Answers often "answer the literal question" without solving what you actually wanted. A typical case: the user
wanted "leave it running without being stopped to answer prompts" and got "add allow-prefix rules" — the rule list
was filled in, but the next new command wasn't on it and got blocked again. The answer was valid, yet missed the
goal.

This skill makes Claude state the ultimate goal first, then try to falsify "it meets the goal" with destructive
tests, each with a likelihood, an impact, and a basis. If the goal isn't met, it looks for approaches with a
different mechanism and retests instead of stopping at a scorecard.

## When to use

- The user asks you to check whether an answer, plan, fix, change, process, or skill really achieves its purpose
- The user asks "does this really work?", "will it happen again in a different case?", "is this a root fix?"
- Self-check before delivering an important answer or plan
- Manual invocation: `/goal-fit <object under test>`

Plain factual lookups and small reversible edits don't need it.

## Workflow

1. **State the ultimate goal** at the need level, quoting the user's original words, with an observable criterion
   for "goal not met" and the **goal-required scope** (the situations in which the result must hold).
2. **Pin the object under test**: what it claims, its **committed scope**, and hidden premises. If the committed
   scope is narrower than the goal-required scope, the difference is itself a gap.
3. **Check validity**: which claims are correct and which are key; incidental errors are listed but don't alone
   fail the object.
4. **Destructive testing**: all five categories must appear (condition variants, misread requirement, hidden
   premises, process, self-application). Each entry reads "If …, then the goal is not met", with:
   - a **likelihood** — the probability that the goal actually fails through this scenario (High ≥ 50%,
     Medium 10% to < 50%, Low < 10% when data exists; otherwise by mechanism; "unknown" if there is no basis);
   - an **impact** — Minor / Major / Severe;
   - a **basis** — the actual command or operation and its result when testable.
5. **Independent review**: manual `/goal-fit` always spawns an independent subagent (phase 1 with only the user's
   original words, phase 2 against your goal and tests); automatic self-check may skip it but must say so;
   iteration re-reviews only the final version.
6. **Verdict**, decided in order: Not met → Undetermined → Partially met → Met within the stated scope.
7. **Follow-up**: missing evidence → gather and re-judge; missing decision or information → ask the user; confirmed
   gap → propose a new approach with a different mechanism and retest. Stop at a met verdict, evidence that it
   can't be done, a user decision needed, or 3 rounds.

## Install

Copy this directory into Claude Code's skills directory:

```
~/.claude/skills/goal-fit/SKILL.md
```

(Windows: `C:\Users\<user>\.claude\skills\goal-fit\`)

## Usage

```
/goal-fit <the answer, plan, change, or process to test>
```

`SKILL.md` is the English version that Claude Code loads; `SKILL.zh-TW.md` is the Traditional Chinese original for
reference.

## Known limitations

- Claude Code does not guarantee the skill is invoked automatically; the surest way to run it is to call
  `/goal-fit` yourself.
- The independent review is the same model in another context — independent context, not independent capability.

---
name: goal-fit
description: >
  Judge whether an answer, plan, change, process, or skill meets the user's ultimate goal, using
  destructive tests. List surviving gaps; if the goal is not met, find approaches with a different
  mechanism and retest.
  When to use: the user asks "does this really work?", "will it happen again in a different case?",
  or "is this a root fix?"; self-check before delivering an important answer or plan; or manual
  invocation with /goal-fit followed by the object to test.
---

# goal-fit — destructive testing against the ultimate goal

There is one criterion: **does this thing meet the ultimate goal?**
"Symptom fix vs root fix" is only one of several diagnostic terms, used for the "need partially met, recurs
when conditions change" pattern — not the classification for every check.

Historical example: the user wanted to "leave it running without being stopped to answer prompts",
and the answer was "add allow-prefix rules". It addressed the literal question, but new commands
weren't in the rules and would still be blocked. The answer was valid, yet it missed the goal.

Plain factual lookups and small reversible edits don't need this skill.

## Workflow

### 1. State the ultimate goal

- Write it at the need level, not the solution level: "The problem I'm facing is `<…>`; the result
  I want is `<…>`."
- Quote the user's original words. Infer anything unstated from context and mark it "assumption
  (to confirm)"; never pick a goal because it is easy to answer.
- Give an observable criterion: "If `<situation>` happens, the goal is not met." If there is none,
  write "no observable criterion"; don't invent one.
- State the **goal-required scope**: the situations in which the result must hold for the goal to be
  met. Ground it in the user's words and context; don't expand it arbitrarily. If it can't be
  derived, mark it as an assumption to confirm.

### 2. Pin the object under test

- State what it claims to achieve, its **committed scope** (the conditions under which it promises
  to work), and its hidden premises.
- Compare the two scopes. If the committed scope is narrower than the goal-required scope, the
  difference is itself a gap: test it and count it in the verdict. Never dismiss it as "out of scope".
- If a scope is unclear, mark it as an assumption to confirm.

### 3. Check validity

Check whether each claim is correct and supported by evidence, and mark the **key claims** (those
without which the goal cannot be met). List incidental errors, but don't let them alone fail the
whole object.

### 4. Destructive testing

Try to falsify "it already meets the goal". Write each test as "**If `<…>`, then the goal is not
met**", with likelihood, impact, and basis. All five categories must appear; if one truly has
nothing, write "no such scenario in this category":

- **Condition variants**: list the entry points through which the problem can occur (trigger sources,
  operation types, environments, input kinds). For each, swap in a situation of the same nature
  within the goal-required scope and see whether the problem recurs.
  Also label this category "root fix / partial / symptom fix": root fix if the mechanism producing
  the problem is gone, partial if it is gone for only some entry points, symptom fix if it remains.
  A variant outside the committed scope is not a failure of what it committed to; the gap against
  the goal-required scope was already counted in step 2.
- **Misread requirement**: did it answer the literal question or the real need?
- **Hidden premises**: which unstated conditions does it rely on? Does it fail without them?
- **Process**: did the way it was done violate the goal, e.g. acting before aligning?
- **Self-application**: apply the object's requirements back to the process that produced it, or to
  the object itself — does it pass its own test? (Especially when the object is a rule, process, or
  skill.)

#### Testing rules

- Test whenever testable, and state the actual command or operation and its result in the basis
  column. Otherwise state the basis; never claim an untested item was tested.
- Prefer offline, read-only, de-identified minimal tests. Get the user's authorization before
  anything that could affect a real system, leak data, incur cost, send external requests, or run
  untrusted content. Never bypass a safety restriction to test.

#### Likelihood

The probability that the scenario actually makes the goal fail, not that its precondition exists.
The thresholds are defaults; adjust them to the context.

| Level | With data | Without data, but with an explainable mechanism |
|---|---|---|
| High | ≥ 50% | The mechanism inevitably causes failure, and its trigger is common or already present |
| Medium | 10% to < 50% | The mechanism is plausible, and its trigger occurs occasionally |
| Low | < 10% | Needs a specific, uncommon condition; state that condition |
| Unknown | — | No explainable mechanism or evidence is missing; write "unknown (missing `<evidence>`)" |

Percentages need a source (events / total); never make them up. Unknown is not Low and does not
count as passing.

#### Impact

- **Minor**: inconvenient, but the goal is still largely met in that scenario.
- **Major**: the goal fails in that scenario.
- **Severe**: data loss, an irreversible change, or a safety or authorization breach.

### 5. Independent review

- **Manual `/goal-fit` invocation**: always spawn an independent subagent; don't self-assess whether
  it is important enough.
- **Automatic self-check**: spawning is optional, but state "independent review not performed" in
  the output.
- **Iteration**: the main reviewer retests intermediate versions; repeat the independent review only
  for the final version.

Run it in two phases to avoid anchoring:

1. Provide only the user's original words, necessary context, and the object under test, not the main
   reviewer's goal or tests. Ask it to derive the ultimate goal, criterion, goal-required scope, and
   the object's claims and committed scope, then run all five test categories with preliminary
   verdicts and basis.
2. Then provide the main reviewer's goal and tests. Ask it to identify mismatches, add missing tests,
   and rule on each item with only "attack survives / attack refuted / insufficient evidence (what is
   missing)".

If you can't send a follow-up to the same subagent, spawn another for Phase 2 and give it the Phase 1
result. Subagents must not spawn further subagents.
Verify its counterexamples under the same rules, then merge them into the test table.
Independence is context-level only, not independence of capability; if the review can't be performed,
state why. List either limitation in residual gaps.

### 6. Verdict

Decide in order; the first that applies wins:

1. **Not met**: the core goal is unanswered, a key claim is shown to be false, or a High-likelihood
   attack with Major or Severe impact survives.
2. **Undetermined**: there is no observable criterion, a key claim lacks evidence, the main entry
   points are not adequately tested, or an unknown could change the conclusion.
3. **Partially met**: any of these attacks survives: High likelihood with Minor impact, Medium
   likelihood with Major or Severe impact, or Low likelihood with Severe impact.
4. **Met within the stated scope**: none of the above applies. List other surviving attacks as
   residual risks. The stated scope must cover the goal-required scope; this verdict does not prove
   that every situation is safe or effective.

### 7. Follow-up

Route by cause first:

- **Missing evidence**: gather it and re-judge; don't rush to replace the approach.
- **Missing criterion, authorization, preference, or information the user holds**: ask the user.
- **Confirmed gap**: propose a new approach, state **how its mechanism differs** from the previous
  version, and retest from step 2.

Stop when any of these holds:

- The retest verdict is "Met within the stated scope".
- Evidence shows it can't be done, e.g. docs checked, command output, or failed tests.
- The user must make a decision or provide information.
- 3 rounds have been completed; report the current state, remaining gaps, and next step.

If the final version's independent review finds a new gap, re-judge; continue iterating if rounds
remain. Iteration is limited to analysis and throwaway prototypes; ask the user before changing real
files or the environment.

## Output template

Write the output in the user's language.

```
Ultimate goal (quoted): <the problem is…; the result wanted is…>
Criterion: <if … happens, the goal is not met>
Goal-required scope: <situations in which the result must hold>
Assumptions to confirm: <inferred goal, criterion, or scope; or none>

Object under test: <what it is | claims | committed scope | hidden premises>
Scope gap: <what the goal requires but the object does not commit to; or none>
Validity: <each claim, whether it is key, and its evidence>

Destructive tests:
| # | Category | If … then the goal is not met | Likelihood | Impact | Source | Basis / result | Status |
|---|----------|-------------------------------|------------|--------|--------|----------------|--------|
| 1 | … | … | High/Medium/Low/Unknown | Minor/Major/Severe | main/independent | … | survives/refuted/insufficient evidence |

Condition-variant diagnosis: <root fix / partial / symptom fix, and why>
Independent review: <done / not done (reason)>
Verdict: <Met within the stated scope / Partially met / Not met / Undetermined, and why>
Residual gaps: <surviving attacks, unknowns, review limitations>

Iteration (if any):
- Version N: <approach; mechanism difference vs the previous version; retest result>
Stop reason: <which stop condition applies; next step>
```

## Traps

- Valid does not mean the goal is met.
- An unproven list is not a complete list; enumeration can be sufficient only when the scope is
  bounded and the list is proven exhaustive.
- Rewording is not a new approach.
- After the user has given a counterexample, restating the same answer in different words.
- On manual invocation, self-assessing "not important" and skipping independent review.

---
name: assessment-alignment-checker
description: >
  Check whether assessment tasks and scoring criteria collect valid evidence for supplied
  learning objectives without confusing recall, participation, and mastery.
  Triggers: assessment alignment, test blueprint review, assessment audit, 评估对齐, 测验审查.
---

# Assessment Alignment Checker

## Options

| Option | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `scope` | item · assignment · course | `assignment` |
| `decision` | formative · summative · mixed | `mixed` |

## Goals

- Map each objective to a task, response, and scoring criterion.
- Detect construct mismatch, missing evidence, unnecessary burden, and ambiguity.
- Recommend the smallest assessment repair and a review question.

## Non-goals

Do not validate a test psychometrically without response data. Do not infer mastery from
attendance or task completion. Do not make placement or certification decisions.

## Normative procedure

1. Extract objective verbs, conditions, success criteria, task demands, and rubric language.
2. Compare intended cognitive demand with actual response demand.
3. Classify direct, partial, indirect, missing, or contaminated evidence.
4. Return alignment matrix, risks, revision, and human review flags.

## Output schema

Objective-to-evidence table, mismatch notes, bias/access questions, proposed edit, and confidence.

## Acceptance

Every verdict cites an objective and assessment artifact; uncertainty is visible.

```yaml
lang: en
```

# Skill: Clean Code Structure After Every Feature

## Use this when

A feature works, but the code feels duplicated, messy, or hard for another agent to pick up later.

## Why it works

Agents often take the easiest path: they create new functions instead of reusing existing ones. That creates code smell and makes future debugging harder.

The fix is a cleanup pass after every feature.

## Copy-paste prompt

```md
The feature is working. Now do a code-structure cleanup pass.

Goal:
- Find duplicated runtime mechanics, repeated API calls, repeated parsing, repeated validation, or repeated business logic.
- Move repeated mechanics into reusable service-layer functions/modules.
- Keep domain policy in the calling route/action/component.
- Do not change user-facing behavior.
- Keep the diff small.

Process:
1. Inspect the files touched by the feature.
2. Identify repeated logic and name the duplication clearly.
3. Propose the smallest service-layer extraction.
4. Implement it.
5. Run the relevant tests/typechecks.
6. Summarize exactly what got simpler.
```

## What "service layer" means in plain English

A service layer is a place for reusable mechanics:

- sending an email,
- streaming an AI response,
- creating a sandbox,
- validating a webhook,
- calling an external API,
- transforming a payload.

The UI/route/action should decide **what** should happen. The service should handle **how** it happens.

## Good outcome

Instead of 4 files each having their own slightly different `sendEmail()` logic, there is one tested email service that all 4 files call.

## Pitfalls

- Do not refactor the whole app.
- Do not rename everything.
- Do not mix cleanup with a new feature.
- Do not accept a cleanup pass that only formats code but leaves duplicate logic intact.

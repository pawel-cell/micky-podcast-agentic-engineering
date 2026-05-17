# Skill: Give the Agent Source Code as Context

## Use this when

You are building with a framework, package, API, SDK, or open-source tool and the agent keeps guessing from incomplete docs.

## Why it works

The transcript's key point: **code is the best source of truth**. Human-written docs can be outdated or incomplete. The actual repo shows the agent the real functions, types, examples, and edge cases.

## Steps

1. Identify the package/repo you are using.
2. Add the repo/source into a clearly named folder in your project, for example:
   - `reference/repos/github.com/company/project`
   - `open-source/repos/github.com/company/project`
3. Add a short note in `AGENTS.md` or `CLAUDE.md`:

```md
When working with <library/tool>, reference the local source under:
`reference/repos/github.com/company/project`.
Do not guess API names. Search the source first, then implement.
```

4. In the feature prompt, explicitly point to it:

```md
Build <feature>. We use <library/tool>.
Before coding, search `reference/repos/github.com/company/project` for the correct API and patterns.
Keep the change small and explain which source files you referenced.
```

## Good prompt

```md
We need to integrate Daytona sandboxes into this app.
Reference the local Daytona source under `reference/repos/github.com/daytonaio/daytona`.
Find the current SDK pattern for creating a sandbox and running a command.
Then implement only the minimal service function and one calling route.
```

## Pitfalls

- Do not dump the entire repo into the chat. Put it on disk and tell the agent where to search.
- Do not rely on old blog posts if the package changes fast.
- Do not let the agent install random packages just because it cannot find an API.

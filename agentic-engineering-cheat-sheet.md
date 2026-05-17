# Agentic Engineering Cheat Sheet

Based on David Ondrej's interview with Michael (Mickey) about building with AI in 2026.

## The core idea

Do not treat AI coding like "vibes". Treat it like managing a very fast junior engineering team:

- you stay in charge,
- you give tight context,
- you keep tasks small,
- you test and review,
- you launch before perfection.

## The workflow

1. **Use a serious harness.**
   The model alone cannot do anything. The harness is the wrapper around the model: tools, file access, browser access, terminal access, system prompt, AGENTS.md/CLAUDE.md files, and review loops.

2. **Use the best model you can justify.**
   Cheap/free models are fine for learning, but serious building is usually a paid-model game. Use the best model for the job, especially on large codebases.

3. **Give source code, not just docs.**
   If your app uses a package, framework, or API, put the real source/repo where the agent can search it. Code is often the best source of truth.

4. **Keep the context window clean.**
   Do not stuff everything into the agent. Give it the exact files, folder, repo, or function it needs. Start a new chat/thread when context gets too bloated.

5. **Build small features.**
   Ask the agent to make the plan smaller before it codes. A small PR is easier for humans and agents to review.

6. **Restructure after every feature.**
   Agents often duplicate logic. After a feature works, run a cleanup pass: identify repeated mechanics and move them into reusable service-layer functions/modules.

7. **Run a review loop.**
   Use tests, code review tools, and AI feedback loops. Fix the feedback, push again, review again. Stop when the outcome is clear: tests pass, review is clean, app is usable.

8. **Launch early.**
   A semi-functional MVP with users beats a perfect private project. Ship the first useful version, get feedback, and improve.

9. **Security basics are not optional.**
   Use a password manager, authenticator-app 2FA, avoid sketchy new packages, and tell the agent not to install packages younger than ~14 days unless you explicitly approve.

## One sentence summary

Agentic engineering = human judgment + precise context + small PRs + cleanup + review loops.

# Repository Audit: micky-podcast-agentic-engineering

## Executive Summary

This repository is a **documentation-only bundle** of `SKILL.md` files describing an agentic engineering workflow drawn from a podcast interview. There is no executable code, no dependencies, no CI/CD, and no build pipeline. Consequently, the traditional security attack surface is minimal — but because the content itself **prescribes security practices to other developers**, the audit focuses on the correctness, completeness, and safety of the *guidance* it gives, plus repository hygiene.

The most material issues are:
1. Security guidance in `agentic-engineering-workflow/SKILL.md` is incomplete and contains a questionable heuristic ("14-day package age").
2. The `source-code-context` skill encourages cloning third-party repos into the project without addressing license, supply-chain, or sync-drift risks.
3. Repository-level hygiene is missing (no LICENSE file, no SECURITY.md, no CODEOWNERS, no contribution guide), despite skills declaring `license: MIT` in frontmatter.

No critical runtime vulnerabilities were identified because there is no runtime.

---

## Findings (by severity)

### 🟠 High — Security guardrails section is shallow and partially misleading
**File:** `skills/agentic-engineering-workflow/SKILL.md` (Security Guardrails section)

Issues:
- **"Never install a package less than 14 days old"** is a folk heuristic, not a defense. Recent supply-chain attacks (e.g., `xz-utils`, `event-stream`, `ua-parser-js`) shipped through long-established packages or stayed undetected for months. The rule gives false reassurance.
- No mention of **lockfile pinning**, **integrity hashes (SRI / `package-lock.json` integrity)**, **SBOM generation**, **`npm audit` / `pip-audit` / `osv-scanner`**, or **Dependabot/Renovate**.
- No mention of **prompt-injection risk** when an agent reads third-party source (a direct risk created by the `source-code-context` skill).
- No mention of **secret scanning** (gitleaks, trufflehog) despite warning against pasting secrets into prompts.
- "2FA via authenticator app, not SMS" is good but omits **hardware keys (WebAuthn/FIDO2)**, which are the current best practice for maintainers.

**Recommendation:** Replace the heuristic-based list with a layered model (identity → dependencies → secrets → agent inputs → runtime). Add concrete tooling references.

---

### 🟠 High — `source-code-context` skill ignores supply-chain and license risk
**File:** `skills/source-code-context/SKILL.md`

The skill instructs users to clone third-party repos into `reference/repos/github.com/<org>/<project>`. Risks not addressed:
- **License contamination** — vendoring GPL/AGPL source into a project (even as "reference") can create legal ambiguity. No guidance to check licenses or use `git submodule` / read-only clones.
- **Prompt injection via referenced code** — malicious comments or README content in the referenced repo could steer the agent (well-documented attack vector for coding agents).
- **Drift** — no guidance to pin to a commit SHA, leading to silent behavior changes if the folder is later updated.
- **Accidental commit** — no `.gitignore` guidance; large reference trees can leak into the project repo and may include secrets from the upstream.

**Recommendation:** Add a "Safety" subsection covering: pin to commit SHA, prefer submodules or shallow clones, verify license, gitignore by default, treat referenced code as untrusted input to the agent.

---

### 🟡 Medium — Missing LICENSE file despite `license: MIT` frontmatter
**Files:** All four `SKILL.md` files declare `license: MIT`; repo root has no `LICENSE`.

Without a top-level `LICENSE` file, the MIT claim in frontmatter is not legally effective for the repository as a whole. Downstream users cannot confidently reuse content.

**Recommendation:** Add `LICENSE` (MIT) at the repo root, naming the copyright holder.

---

### 🟡 Medium — No `SECURITY.md` / vulnerability disclosure path
A repository whose explicit focus is teaching security-aware AI engineering should model the practice. There is no `SECURITY.md` explaining how to report issues (e.g., a misleading or harmful skill instruction).

**Recommendation:** Add `SECURITY.md` with a contact channel and disclosure policy.

---

### 🟡 Medium — Copy-paste prompts encourage agents to run tests/commits without scoping
**Files:** `agentic-engineering-workflow/SKILL.md`, `grep-loop-review-workflow/SKILL.md`

The "Review-Fix Prompt" includes `Commit/push the fix if this workflow is allowed to push.` This is a reasonable conditional, but the surrounding skill never tells the user **how** to gate that permission (branch protections, required reviews, restricted PATs, sandboxed runners). For non-technical readers — explicitly a target audience per `agentic-engineering-workflow.md` — this is risky.

**Recommendation:** Add a short "Agent permissions baseline" section: protected `main`, no force-push, PAT scoped to one repo, agent runs in an ephemeral environment.

---

### 🟢 Low — No verification that skill frontmatter is well-formed
There is no schema/CI validating the YAML frontmatter (`name`, `version`, `metadata.hermes.tags`, etc.). A malformed skill could silently fail in a harness.

**Recommendation:** Add a tiny `scripts/validate-skills.(sh|py)` plus a GitHub Action running on PRs to lint frontmatter and check that `related_skills` references resolve.

---

### 🟢 Low — No `CODEOWNERS`, no PR template, no `.editorconfig`
Standard hygiene for a content repository intended to be forked/contributed to.

---

### 🟢 Low — Inconsistent terminology / naming
- README links the skill as `grep-loop-review-workflow` but the content describes a generic AI review loop, not `grep` specifically. The name will confuse search.
- "Greptile-style" is mentioned without a link.

**Recommendation:** Rename to `review-fix-loop` or clarify that "grep" is shorthand for the podcast term.

---

## Concrete Recommendations Summary

| # | Action | File / Location |
|---|---|---|
| 1 | Rewrite Security Guardrails with layered model + tooling | `skills/agentic-engineering-workflow/SKILL.md` |
| 2 | Add Safety subsection on vendored repos | `skills/source-code-context/SKILL.md` |
| 3 | Add root `LICENSE` (MIT) | `/LICENSE` |
| 4 | Add `SECURITY.md` with disclosure policy | `/SECURITY.md` |
| 5 | Add agent-permission baseline guidance | `skills/grep-loop-review-workflow/SKILL.md` |
| 6 | Add frontmatter validation CI | `.github/workflows/validate.yml`, `scripts/` |
| 7 | Add `CODEOWNERS`, PR template, `CONTRIBUTING.md` | `.github/` |
| 8 | Clarify or rename `grep-loop-review-workflow` | README + folder |

---

## Next-Steps Checklist

- [ ] Add `LICENSE` (MIT) and confirm copyright holder.
- [ ] Add `SECURITY.md` with a reporting email or GitHub security advisory link.
- [ ] Replace the "14-day package age" rule with concrete tooling (Dependabot, `osv-scanner`, lockfile pinning, hardware-key 2FA, secret scanning).
- [ ] Add a "Treat referenced source as untrusted input" warning to `source-code-context/SKILL.md`; recommend commit-SHA pinning and license check.
- [ ] Add a short "Agent permissions baseline" block (branch protections, scoped tokens, ephemeral runners).
- [ ] Add a GitHub Action that lints SKILL frontmatter and validates `related_skills` cross-references.
- [ ] Add `CODEOWNERS`, `CONTRIBUTING.md`, and a PR template.
- [ ] Decide whether to rename `grep-loop-review-workflow` for clarity; update README links if changed.
- [ ] Add an explicit note that these skills are **content/guidance**, not executable code, to set reader expectations.
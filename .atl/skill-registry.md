# Skill Registry

**Delegator use only.** Any agent that launches sub-agents reads this registry to resolve compact rules, then injects them directly into sub-agent prompts.

## User Skills

| Trigger | Skill | Path |
|---------|-------|------|
| When creating a pull request, opening a PR, or preparing changes for review. | branch-pr | `C:\Users\agusa\.cursor\skills\branch-pr\SKILL.md` |
| When creating a GitHub issue, reporting a bug, or requesting a feature. | issue-creation | `C:\Users\agusa\.cursor\skills\issue-creation\SKILL.md` |
| When writing Go tests, using teatest, or adding test coverage. | go-testing | `C:\Users\agusa\.cursor\skills\go-testing\SKILL.md` |
| When user says "judgment day", "judgment-day", "review adversarial", "dual review", "doble review", "juzgar", "que lo juzguen". | judgment-day | `C:\Users\agusa\.cursor\skills\judgment-day\SKILL.md` |
| When user asks to create a new skill, add agent instructions, or document patterns for AI. | skill-creator | `C:\Users\agusa\.cursor\skills\skill-creator\SKILL.md` |
| Create Cursor rules, coding standards, or AGENTS guidance. | create-rule | `C:\Users\agusa\.cursor\skills-cursor\create-rule\SKILL.md` |
| Create Cursor hooks and automate agent events. | create-hook | `C:\Users\agusa\.cursor\skills-cursor\create-hook\SKILL.md` |
| Create/author a new Cursor skill or SKILL.md. | create-skill | `C:\Users\agusa\.cursor\skills-cursor\create-skill\SKILL.md` |
| Modify Cursor/VSCode settings.json preferences. | update-cursor-settings | `C:\Users\agusa\.cursor\skills-cursor\update-cursor-settings\SKILL.md` |
| Split current work into small reviewable PRs. | split-to-prs | `C:\Users\agusa\.cursor\skills-cursor\split-to-prs\SKILL.md` |
| Configure CLI status line and prompt footer context. | statusline | `C:\Users\agusa\.cursor\skills-cursor\statusline\SKILL.md` |
| Keep a PR merge-ready by triaging comments and CI. | babysit | `C:\Users\agusa\.cursor\skills-cursor\babysit\SKILL.md` |

## Compact Rules

### branch-pr
- Link every PR to one approved issue.
- Use exactly one `type:*` label per PR.
- Ensure required checks pass before merge.
- Prefer conventional commits and small, reviewable diffs.
- Run script checks (for example shellcheck) on changed scripts.

### issue-creation
- Use issue templates; blank issues are not allowed.
- Confirm duplicates before opening a new issue.
- New issues start in `status:needs-review`.
- PR work starts only after `status:approved`.
- Route questions to discussions, not issues.

### go-testing
- Prefer table-driven tests with explicit case names.
- Keep unit tests deterministic and isolated.
- Use Bubbletea/teatest patterns for TUI behavior.
- Add integration tests when behavior crosses boundaries.
- Use golden files only where output stability is required.

### judgment-day
- Launch two independent blind reviewers in parallel.
- Inject the same project standards into both reviewers.
- Synthesize findings, apply fixes, and re-judge.
- Stop after 2 failed judge rounds and escalate.
- Warn when no skill registry is available.

### skill-creator
- Create skills only for recurring, non-trivial patterns.
- Keep `SKILL.md` actionable with clear triggers and constraints.
- Preserve any user-provided wording verbatim when requested.
- Include examples only where they reduce ambiguity.
- Avoid creating skills for one-off or obvious tasks.

### create-rule
- Place rules under `.cursor/rules/` with clear scope.
- Ask for file pattern scope when it is missing.
- Split distinct concerns into separate rule files.
- Make rules concrete, testable, and persistent.
- Infer requirements from context before asking extra questions.

### create-hook
- Decide project vs user hook scope first.
- Choose the narrowest event trigger that satisfies intent.
- Define fail-open vs fail-closed behavior explicitly.
- Add matchers to avoid over-triggering hooks.
- Implement hook files directly, not only documentation.

### create-skill
- Capture purpose, location, triggers, and constraints first.
- Author complete `SKILL.md` structure with frontmatter.
- Keep instructions explicit, executable, and concise.
- Prefer reusable patterns over verbose background text.
- Ask only for missing requirements.

### update-cursor-settings
- Read existing `settings.json` before modifying.
- Preserve unrelated existing settings.
- Change only requested keys and keep valid JSON.
- Use OS-appropriate settings path on Windows.
- Avoid destructive rewrites of user preferences.

### split-to-prs
- Propose split plan and wait for explicit approval.
- Create a recoverable snapshot before moving changes.
- Stage files/hunks explicitly; never use broad add commands.
- Avoid destructive git operations without approval.
- Prefer independent PRs unless dependencies are real.

### statusline
- Configure `statusLine` in `~/.cursor/cli-config.json`.
- Use command-based renderer with safe timeout.
- Parse stdin JSON payload; print concise status output.
- Keep update interval reasonable (>=300ms).
- Prefer stable scripts over fragile inline commands.

### babysit
- Triage all PR comments before making changes.
- Resolve only clear merge conflicts; ask when intent is ambiguous.
- Fix CI with minimal, scoped patches.
- Re-run and monitor CI until green and mergeable.
- Document disagreements or uncertainty clearly.

## Project Conventions

| File | Path | Notes |
|------|------|-------|
| — | — | No convention index files detected in project root |


# Claude Skills

This directory has been reorganized to follow the category structure used by `../awesome-claude-skills/README.md`.

Repositories now live under:

`<category>/<owner>/<repo>`

For example:

- `development-code-tools/testdino-hq/playwright-skill`
- `collections/obra/superpowers`
- `security-web-testing/BehiSecc/VibeSec-Skill`

Empty categories from the reference README were omitted.

## Layout

| Directory | Repos |
|---|---:|
| `collaboration-project-management/` | 8 |
| `collections/` | 12 |
| `data-analysis/` | 7 |
| `development-code-tools/` | 17 |
| `document-skills/` | 2 |
| `health-life-sciences/` | 2 |
| `media-content/` | 8 |
| `scientific-research-tools/` | 3 |
| `security-web-testing/` | 6 |
| `utility-automation/` | 5 |
| `writing-research/` | 2 |

## Best skills for your workflow

Target workflow:

- fullstack Rust
- specification-driven development
- Playwright-based regression or E2E testing
- PostgreSQL backend
- a Ralph-loop that must obey `../modelithe/AGENTS.md`
- GitHub Copilot compatibility is important

Compatibility labels used below:

- `Direct`: explicitly useful with Copilot or tool-agnostic enough to use as-is
- `Mostly direct`: strong fit, but examples or layout assume Claude-style skills
- `Needs adaptation`: valuable ideas, but more tied to Claude plugins, task systems, or repo-specific conventions

## Recommended first

| Priority | Skill | Local path | Why it is a strong fit | Copilot |
|---|---|---|---|---|
| 1 | `agnix` | `development-code-tools/avifenesh/agnix` | Best meta-tool here for a Copilot-centered setup. It explicitly validates Copilot, AGENTS.md, and agent config files, so it helps keep your Ralph-loop and instruction files compatible instead of silently drifting. | Direct |
| 2 | `test-driven-development` | `collections/obra/superpowers/skills/test-driven-development/SKILL.md` | Strongest match for specification-driven implementation. Use it to turn requirements into failing tests before writing Rust code. | Mostly direct |
| 3 | `verification-before-completion` | `collections/obra/superpowers/skills/verification-before-completion/SKILL.md` | Pairs extremely well with `../modelithe/AGENTS.md`, which already requires successful checks before claiming completion or running Playwright regression. | Mostly direct |
| 4 | `Playwright Skill` | `development-code-tools/testdino-hq/playwright-skill` | Best local Playwright reference set. Covers selectors, fixtures, auth, network mocking, debugging, visual testing, API testing, and CI patterns. | Mostly direct |
| 5 | `postgres` | `collections/sanjay3290/ai-skills/skills/postgres` | Useful for safe, read-only inspection of backend state, schemas, and query results while debugging Rust services or validating test outcomes. | Mostly direct |
| 6 | `systematic-debugging` | `collections/obra/superpowers/skills/systematic-debugging/SKILL.md` | Excellent for the "something failed in the loop" phase. Forces root-cause analysis before changing code or tests. | Mostly direct |
| 7 | `pypict-claude-skill` | `development-code-tools/omkamal/pypict-claude-skill` | Great for deriving compact but high-value test matrices from specs, especially for forms, workflows, and API/state combinations that would otherwise explode combinatorially. | Mostly direct |
| 8 | `VibeSec-Skill` | `security-web-testing/BehiSecc/VibeSec-Skill` | Strong secure-coding overlay for web apps, auth flows, and API behavior. This repo explicitly documents GitHub Copilot installation paths. | Direct |
| 9 | `property-based-testing` | `security-web-testing/trailofbits/skills/plugins/property-based-testing/skills/property-based-testing/SKILL.md` | Particularly valuable for Rust backend code, parsers, serializers, validators, and invariants. A strong complement to example-based spec tests. | Needs adaptation |
| 10 | `spec-to-code-compliance` | `security-web-testing/trailofbits/skills/plugins/spec-to-code-compliance/skills/spec-to-code-compliance/SKILL.md` | Very useful when you want to check whether implementation still matches requirements, which is exactly the failure mode spec-driven teams worry about. | Needs adaptation |

## Strong supporting skills

These are also worth using, but I would treat them as secondary to the list above.

| Skill | Local path | Why it helps | Copilot |
|---|---|---|---|
| `review-implementing` | `collaboration-project-management/mhattingpete/claude-skills-marketplace/engineering-workflow-plugin/skills/review-implementing/SKILL.md` | Good for turning review comments or spec deltas into concrete implementation steps. | Needs adaptation |
| `test-fixing` | `collaboration-project-management/mhattingpete/claude-skills-marketplace/engineering-workflow-plugin/skills/test-fixing/SKILL.md` | Good workflow for grouping failing tests and fixing them systematically after a Rust or Playwright run breaks. | Needs adaptation |
| `webapp-testing` | `collections/anthropics/skills/skills/webapp-testing/SKILL.md` | Useful local-webapp Playwright guidance, but secondary to `testdino-hq/playwright-skill` and you should follow `AGENTS.md` startup rules instead of its generic server helper flow. | Needs adaptation |
| `claude-code-owasp` | `security-web-testing/agamm/claude-code-owasp` | Broad security review reference for web and API code. Useful when hardening auth, session, and input handling in Rust services. | Mostly direct |
| `zeroize-audit` | `security-web-testing/trailofbits/skills/plugins/zeroize-audit/skills/zeroize-audit/SKILL.md` | High-value if your Rust backend handles secrets, session material, tokens, keys, or sensitive memory. | Needs adaptation |

## How I would use these in your Ralph-loop

1. Validate the instruction layer with `agnix`.
2. Convert requirements into concrete test cases with `pypict-claude-skill` and, for invariants, `property-based-testing`.
3. Implement with `test-driven-development`.
4. Use `postgres` to inspect backend state safely while developing or debugging.
5. Use `Playwright Skill` for browser-side regression and end-to-end coverage.
6. When something fails, switch to `systematic-debugging`.
7. Before claiming success, follow `verification-before-completion`.
8. Run a secure-coding pass with `VibeSec-Skill`, and use Trail of Bits security skills when the Rust backend or auth model gets more sensitive.

## Important `AGENTS.md` override notes

For work inside `../modelithe`, treat `../modelithe/AGENTS.md` as higher priority than any skill in this directory.

The most important consequences are:

- use `~/work/modelithe` paths, not `/home/...` style paths
- do not treat generic Playwright/server startup guidance as authoritative there
- run `./run.sh --check && ./run.sh --build` before claiming success
- only start backend or frontend with the `./run.sh` flows allowed by `AGENTS.md`
- before Modelithe regression testing, prefer the local Modelithe-specific skill mentioned by `AGENTS.md` over generic Playwright advice

## Lower-priority for this workflow

These repos may still be useful, but they are not the best first picks for your stated setup:

- broad marketplaces and bundles such as `collections/agentbay-ai/agentbay-skills`, `collections/daxaur/openpaw`, and `collections/pjt222/agent-almanac`
- domain-specific repos unrelated to Rust web apps, Postgres, or Playwright
- Claude-only plugin ecosystems when the same outcome can be achieved with a simpler Copilot-friendly Markdown skill or tool

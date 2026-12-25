# Coding Skills — Claude Plugins Marketplace

A Claude Code plugin marketplace skeleton modeled after [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official), pre-configured with catalog entries for top publicly available open-source coding skill repositories.

## Repository Structure

```text
coding-skills/
├── .claude-plugin/
│   └── marketplace.json            # Central marketplace catalog manifest
├── plugins/                        # Reserved for first-party plugins maintained in this repo
│   └── README.md
├── external_plugins/               # Reserved for wrapped/vendored third-party plugins
│   └── README.md
└── README.md
```

## Quick Start

### 1. Add this marketplace in Claude Code

```bash
# From GitHub
/plugin marketplace add mempengy/coding-skills

# Or locally from this checkout
/plugin marketplace add /path/to/coding-skills
```

### 2. Install any public skill bundle listed in this marketplace

```bash
/plugin install frontend-and-mcp-skills@coding-skills
/plugin install superpowers@coding-skills
/plugin install addyosmani-agent-skills@coding-skills
/plugin install vercel-agent-skills@coding-skills
/plugin install supabase-agent-skills@coding-skills
/plugin install trailofbits-security-skills@coding-skills
/plugin install cloudflare-skills@coding-skills
```

### 3. Validate locally

```bash
claude plugin validate .
```

## Curated Public Coding Skills Catalog

All repositories below are publicly available on GitHub and follow the open `SKILL.md` Agent Skills format:

| Plugin Name in Marketplace | Source Repository | Focus & Highlights |
| :--- | :--- | :--- |
| `frontend-and-mcp-skills` | [`anthropics/skills`](https://github.com/anthropics/skills) | Official Anthropic technical skills: `frontend-design`, `webapp-testing`, `mcp-builder`, `claude-api`. |
| `superpowers` | [`obra/superpowers`](https://github.com/obra/superpowers) | Disciplined engineering workflow: `brainstorming`, `test-driven-development`, `systematic-debugging`, `subagent-driven-development`, `using-git-worktrees`, `requesting-code-review`. |
| `addyosmani-agent-skills` | [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) | Full SDLC engineering skills: `spec-driven-development`, `planning-and-task-breakdown`, `incremental-implementation`, `test-driven-development`, `debugging-and-error-recovery`, `code-review-and-quality`, `ship`. |
| `vercel-agent-skills` | [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) | Framework-optimized React/Next.js performance, bundle optimization, web design guidelines, and Vercel deployment skills. |
| `supabase-agent-skills` | [`supabase/agent-skills`](https://github.com/supabase/agent-skills) | Official Supabase & Postgres schema design, RLS policies, auth patterns, and query optimization skills. |
| `trailofbits-security-skills` | [`trailofbits/skills`](https://github.com/trailofbits/skills) | Security auditing, vulnerability detection, differential code review, and static analysis (CodeQL/Semgrep) workflows. |
| `cloudflare-skills` | [`cloudflare/skills`](https://github.com/cloudflare/skills) | Cloudflare Developer Platform guidance for Workers, Durable Objects, Vectorize, and edge architectures. |

### Other Notable Public Repositories

- [`mattpocock/skills`](https://github.com/mattpocock/skills) — Practical engineering workflows (`grill-me`, `to-spec`, `tdd`, `code-review`, `diagnosing-bugs`, `handoff`, `git-guardrails-claude-code`). Installable via `npx skills add mattpocock/skills`.
- [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) — Anthropic's official Claude Code plugin directory (LSPs, GitHub, commit commands, and reference plugins).

> **Security Note:** Always review `SKILL.md` files and any bundled scripts in third-party repositories before installing or enabling them in your workspace.

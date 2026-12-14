# parbe-skills

Claude Code skills for working in the **Parbe** codebase: a Rust (Axum, SQLx) API and Next.js admin and public
apps in one pnpm workspace, with mise tasks, SQL migrations, integration tests, design tokens and a Conventional
Commits workflow. The codebase is the [Parbe template](https://github.com/divineniiquaye/parbe).

## Skills

| Skill | Use it for |
|---|---|
| `parbe-codebase-map` | Finding where code, rules and CI live, and the read order |
| `parbe-rust-feature` | Routes, services, repos, DTOs and errors in `backend/crates/parbe/src/features` |
| `parbe-rust-migration` | Adding a numbered, append-only SQL migration |
| `parbe-rust-tests` | Integration tests, including the negative authorization cases every write needs |
| `parbe-frontend-feature` | Pages, server actions and server-only data in `frontend/apps` |
| `parbe-design-system` | The parbe design reference (`DESIGN.md`), tokens, accessibility and the narrow and wide layout checks |
| `parbe-verify` | Running the mise checks in order and reading the output |
| `parbe-git-workflow` | Commit messages, lanes, pull requests and review |
| `parbe-security-review` | Authorization, organization isolation, secrets and data exposure |

## Install

As a Claude Code plugin marketplace:

```text
/plugin marketplace add divineniiquaye/parbe-skills
/plugin install parbe-skills@parbe-skills
```

Or copy the skill folders into a project:

```bash
mkdir -p .claude/skills && cp -r skills/* .claude/skills/
```

## Scope

The skills describe the Parbe layout. If you rename crates, packages or folders, update the paths the skills
cite. The repository's own rules win over these skills: `AGENTS.md`, `CONTRIBUTING.md`, `docs/architecture.md`
and `docs/operations.md` in the Parbe codebase.

## License

MIT License. See [LICENSE](LICENSE).

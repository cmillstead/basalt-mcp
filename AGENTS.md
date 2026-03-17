# Basalt MCP — Agent Navigation

Security-hardened MCP server with Obsidian vault tools and git tools. The AI is treated as the attacker.

## Quick Reference

- **Full details**: See `CLAUDE.md` for architecture, security rules, testing, and conventions
- **Threat model**: See `SECURITY.md`

## 1. Environment — Check Before Starting

- **Repository state**: `git status`, `git stash list`, `git branch`
- **CI/PR state**: `gh run list --limit 5`, `gh pr list`, `gh pr view`
- **Recent history**: `git log --oneline -20`
- **Escalation**: If CI is already failing on an unrelated issue, note it and proceed

## 2. Memory — Check Prior Knowledge

- **Git memory**: `git log --oneline -- <file>`, `git blame -L <start>,<end> <file>`
- **QMD vault**: Use QMD `search` and `vector_search` tools. QMD indexes `~/src/**/*.md`
- **ContextKeep**: `list_all_memories`, `retrieve_memory` (when configured, skip if unavailable)
- **Escalation**: If Memory reveals a prior decision that contradicts the current task, surface to user

## 3. Task — Assemble Context for the Work

- **Find code** via codesight-mcp: `search_symbols`, `get_symbol`, `get_callers`, `get_file_outline`
- Read specific functions, not whole files
- Read the adversarial test file (`tests/security/adversarial*.test.ts`) for the tool you're modifying — it documents the attack surface
- Read `SECURITY.md` before touching any validation or path handling
- Check prior analysis: scan reports in `docs/`
- Don't pre-load — load incrementally

## Structure

| Area | Location | Purpose |
|------|----------|---------|
| Core | `src/core/` | Validation, vault/repo path, error sanitization |
| Obsidian | `src/tools/obsidian/` | 7 vault tools (read, write, search, list, todos) |
| Git | `src/tools/git/` | 4 read-only git tools (status, log, diff, blame) |
| Entry | `src/index.ts` | Server, flag parsing, conditional tool registration |

## Commands

```bash
npm run build                     # Compile TypeScript
npm test                          # Run all tests (vitest) — 341 tests
npm run lint                      # Type-check
npm audit --omit=dev              # Security audit
```

## Critical Security Rules

All detailed in `CLAUDE.md`. Non-negotiable highlights:
- 9-step validation chain on every write
- Extension allowlist (`.md .canvas` only)
- 3-layer symlink defense
- `execFileSync` only for git (never shell execution)
- Untrusted content boundary-wrapped
- Error messages never leak system details

## 4. Validation — Before Claiming Done

- **Self-review**: `git diff --stat`, `git diff`, re-read task/issue for acceptance criteria
- **Local verification**: `npm run lint && npm run build && npm test`
- **After pushing**: `gh run list --limit 1`, `gh run view <id>`, fix CI failures immediately
- **Common CI failures**: `re2` native module install, `npm audit`
- **Don't claim done until**: local tests pass, CI green, diff is intentional only


## Boundaries

### Always Do
- Run tests and linting before committing — NEVER commit without verification
- Follow the architectural layer structure defined above
- Use real implementations in tests — NEVER use mocks, patches, or stubs
- Use existing utilities before creating new ones — search before writing
- Write tests alongside new code — NEVER ship untested business logic
- Read the spec/plan before implementing — understand "done" before starting

### Ask First
- Adding a new external dependency
- Modifying database schema or migrations
- Changing public API contracts or interfaces
- Deleting or moving files in shared directories
- Any change affecting more than 3 modules

### Never Do
- NEVER commit secrets, tokens, API keys, or credentials
- NEVER modify deployed migration files
- NEVER skip or disable tests to make CI pass
- NEVER force push to main or release branches
- NEVER commit .env files or sensitive configuration
- NEVER introduce a new framework or library without explicit approval
- NEVER claim work is done without running verification
- NEVER retry the same failed approach more than 3 times — escalate instead
- NEVER expand task scope without asking — park new ideas separately

## Golden Principles
Read docs/golden-principles.md when: making architectural decisions, resolving ambiguity, or unsure which approach to take.

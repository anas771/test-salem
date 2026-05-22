# CLAUDE.md

This file documents conventions and guidance for AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**Name:** test-salem  
**Remote:** anas771/test-salem  
**State:** Early-stage / empty starter repository. Only a README stub exists at this time. Update this file as the project evolves.

## Branch Conventions

- `main` — stable, protected branch
- Feature branches follow the pattern `<author>/<short-description>` (e.g. `claude/claude-md-docs-EUNlY`)
- Always develop on a feature branch, never commit directly to `main`
- Open a draft PR after pushing a feature branch

## Development Setup

> No build system, package manager, or runtime has been configured yet.  
> Update this section once a tech stack is chosen and bootstrapped.

Steps to add when the project is initialized:
1. Language/runtime installation (e.g. `nvm use`, `pyenv local`, `asdf install`)
2. Dependency installation (e.g. `npm install`, `pip install -e ".[dev]"`)
3. Environment variable setup (copy `.env.example` → `.env` and fill in values)
4. Any database migration or seed commands

## Running the Project

> Not applicable yet — no source code exists.

Once code is added, document the commands here (e.g. `npm run dev`, `python -m app`, `make start`).

## Testing

> No tests configured yet.

Document the test command here once tests are added (e.g. `npm test`, `pytest`, `make test`).

- Run the full test suite before committing
- Do not skip or bypass test failures — fix the root cause
- New features should include tests

## Linting & Formatting

> No linter or formatter configured yet.

Document lint and format commands here once tooling is added. Run both before committing.

## Code Conventions

These apply regardless of language chosen:

- Prefer editing existing files over creating new ones
- Do not introduce abstractions or refactors beyond what the immediate task requires
- Write no comments by default; add one only when the *why* is non-obvious
- Do not add error handling for scenarios that cannot happen — trust framework guarantees
- Validate only at system boundaries (user input, external APIs)
- No backwards-compatibility shims for code that is only used internally

## Git Workflow

1. Branch from `main` using the naming pattern above
2. Make focused commits with descriptive messages (explain *why*, not *what*)
3. Push with `git push -u origin <branch-name>`
4. Open a draft PR after pushing — always, even for small changes
5. Never force-push to `main`
6. Never skip hooks (`--no-verify`) — fix hook failures instead

## Working With This Repo in Claude Code

- The current working directory when sessions start is `/home/user/test-salem`
- This is a remote execution environment; changes must be committed and pushed to persist beyond the session
- After pushing, always create a PR (draft) if one does not already exist
- GitHub interactions use the `mcp__github__*` MCP tools — the `gh` CLI is not available in this environment

## File Structure (Current)

```
test-salem/
├── README.md      # Project title stub — expand as the project grows
└── CLAUDE.md      # This file
```

Update the file tree here whenever significant new directories or files are added.

# repo-setup-agent

An autonomous local development environment setup agent. Give it a repo name or GitHub URL — it clones, installs, configures, and starts the dev server. You watch.

## Who is this for?

- **Product managers** who want to run the app locally to test a feature
- **Designers** who need a local environment to inspect UI behavior
- **New team members** on day one who just want the project running
- **Anyone** tired of fighting with `nvm use`, missing env vars, and cryptic build errors

## What it does

You say:
> *"Set up https://github.com/org/cool-project for me"*

The agent autonomously:

1. **Finds and clones** the repo (via GitHub CLI, handles auth)
2. **Detects the tech stack** — reads `package.json`, `requirements.txt`, `Cargo.toml`, `docker-compose.yml`, etc.
3. **Installs prerequisites** — Homebrew, Volta/nvm, Node, Yarn/pnpm, Python, Docker, gcloud CLI, whatever the project needs
4. **Installs dependencies** — `npm install`, `yarn`, `pip install`, `bundle install`, etc.
5. **Configures the environment** — copies `.env.example`, sets up local databases, runs migrations
6. **Starts the dev server** — and tells you the URL to open
7. **Debugs failures automatically** — wrong Node version? Port conflict? Missing native deps? It fixes them and retries

It only asks you to do something when it physically can't do it itself — like completing a browser OAuth login or providing an API key.

## Supported stacks

| Language | Package managers | Version managers |
|----------|-----------------|------------------|
| Node.js / TypeScript | npm, Yarn (v1 & Berry), pnpm | Volta, nvm |
| Python | pip, Poetry, Pipenv | pyenv |
| Ruby | Bundler | rbenv |
| Go | go mod | — |
| Rust | Cargo | rustup |
| Java / Kotlin | Maven, Gradle | SDKMAN |
| Docker | docker-compose | — |

Also handles monorepos (Lerna, Nx, Turborepo, Yarn workspaces, Module Federation).

## Safety guarantees

- **No production commands** — will never run `gcloud app deploy`, `kubectl apply` to prod, or anything that touches a live service
- **No secrets in plaintext** — tells you what env vars to fill in, never fabricates or logs them
- **No destructive commands** — no `rm -rf /`, no `DROP DATABASE`
- **No unnecessary sudo** — prefers user-space installs (Homebrew, Volta) over system-wide

## Installation

Copy the `repo-setup-agent/` folder into your agent's skills directory:

```bash
cp -r repo-setup-agent /path/to/your/project/skills/
```

## Example prompts

```
Set up https://github.com/vercel/next.js
```

```
Clone and run my-org/frontend-app
```

```
Help me get the dashboard project running locally
```

```
I want to run cool-project — here's the repo: my-org/cool-project
```

## How it handles edge cases

**You don't have repo access:**
The agent detects the 403 or "not found" error, stops immediately (no retrying), and tells you in plain language that you need to request access — and suggests where (GitHub admin, Slack channel, etc.).

**Ambiguous repo name:**
If you give just a name without an org, the agent searches GitHub, shows you the top matches, and asks you to pick. If there's an obvious match, it picks automatically and confirms.

**Wrong Node/Python/Ruby version:**
The agent reads `.nvmrc`, `.node-version`, `.python-version`, or `.tool-versions` and installs the exact version the project needs. No "which version do you want?" questions.

**Port already in use:**
Finds the process on that port, kills it, and retries. If that's not safe, starts on a different port.

**Missing environment variables:**
Copies `.env.example` to `.env`, scans it, and tells you exactly which values are placeholders you need to fill in.

## Skill structure

```
repo-setup-agent/
├── SKILL.md                      ← Main agent instructions (what the agent reads)
└── references/
    ├── prerequisites.md          ← Platform-specific install commands for ~20 tools
    └── common-errors.md          ← ~30 common setup errors with autonomous fixes
```

## Contributing

The most valuable contributions are **real-world failure cases** — if the agent hit an error it couldn't recover from, open an issue describing:

1. The repo (or tech stack) you were setting up
2. The error message
3. What the fix turned out to be

This helps us grow the `common-errors.md` catalog, which is what makes the agent actually useful.

## License

MIT

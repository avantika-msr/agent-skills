# Agent Skills

A collection of open-source skills for AI agents that automate real workflows — not tutorials, not checklists, but agents that do the work.

## What are Skills?

Skills are instruction sets that teach an agent how to perform specific tasks autonomously. Instead of you copying commands from a README and pasting them into a terminal, a skill lets the agent execute the entire workflow itself — only asking you when it genuinely can't proceed (like browser-based login flows).

Each skill is a self-contained folder with a `SKILL.md` file and optional reference docs. Drop it into your skills directory, and the agent picks it up automatically.

## Available Skills

| Skill | What it does | Who it's for |
|-------|-------------|--------------|
| [repo-setup-agent](./repo-setup-agent/) | Clones a repo, detects the stack, installs everything, starts the dev server | PMs, designers, new joiners, anyone who wants a project running locally without fighting the terminal |

## Installation

Copy the skill folder into your agent's skills directory:

```bash
cp -r repo-setup-agent /path/to/your/project/skills/
```

## Usage

Once installed, just talk to the agent naturally:

- *"Set up https://github.com/org/repo-name for me"*
- *"Clone and run org/repo-name"*
- *"Help me get this project running locally"*

The agent will read the skill and handle the rest — cloning, installing dependencies, configuring env files, starting the dev server, and debugging any issues along the way.

## Philosophy

These skills follow a few principles:

- **Do, don't instruct.** Skills run commands, not print them. The user shouldn't need to touch a terminal.
- **Only ask when stuck.** Every question is friction. Exhaust autonomous options first.
- **Never touch production.** Local dev only. No deployments, no production database commands, no exceptions.
- **Recover from errors.** When things break (and they will), diagnose and fix automatically. Surface problems to the user only after trying 2–3 fixes.

## Contributing

Want to add a skill or improve an existing one? Contributions are welcome.

### Adding a new skill

1. Create a folder with your skill name: `your-skill-name/`
2. Add a `SKILL.md` with YAML frontmatter (`name` and `description` are required)
3. Add any reference files in a `references/` subfolder
4. Add a `README.md` explaining what the skill does and how to use it
5. Keep each skill fully self-contained — no shared code between skills
6. Open a PR

### Improving an existing skill

Found a setup error the agent doesn't handle? A prerequisite it doesn't know how to install? Open an issue or PR — real-world failure cases are the most valuable contributions.

## Structure

```
agent-skills/
├── README.md              ← You are here
├── LICENSE
├── repo-setup-agent/      ← Each skill is self-contained
│   ├── README.md
│   ├── SKILL.md
│   └── references/
│       ├── prerequisites.md
│       └── common-errors.md
└── future-skill/
    ├── README.md
    ├── SKILL.md
    └── ...
```

## License

MIT — see [LICENSE](./LICENSE) for details.

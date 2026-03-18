# Miren Skills for Claude Code

A Claude Code plugin that provides miren CLI skills and agents for managing your miren infrastructure.

## Installation

Add the marketplace in Claude Code:

```
/plugin marketplace add mirendev/miren-skills
```

Then install the plugin:

```
/plugin install miren@miren
```

### Local development

```bash
claude --plugin-dir /path/to/skills
```

## What's included

### Skills

#### `use-miren`

The core skill for operating miren. Automatically invoked when you mention miren or ask about miren workflows. It:

- Discovers commands via `miren help`
- Supports `-C <cluster>` targeting (e.g., "how's the garden cluster doing")
- Prefers `--json` output for reliable parsing

### Agents

#### `cluster-health`

Surveys all apps and services across a miren cluster and produces a structured health report. Invoke by asking things like:

- "How's the cluster looking?"
- "Give me a health check on garden" (uses `-C garden`)
- "What's the status of all my apps?"

Reports include: cluster overview, app-by-app breakdown, sandbox status, diagnostics summary, and prioritized recommendations.

#### `app-setup`

Analyzes application source code to discover requirements and walks you through setting up the app on Miren. It detects your stack, environment variables, databases, and external services, then interactively guides you through `miren init`, `.miren/app.toml` generation, and env var configuration. Invoke by asking:

- "Help me set up this app on miren"
- "What does this app need to run?"
- "I want to onboard this project to miren"

Covers: stack detection, env var discovery, database setup (using `/miren/data/local`), service definitions, build config, and post-import commands.

#### `app-health`

Deep inspection of a single miren app. Defaults to the app miren resolves from your current directory. Invoke by asking:

- "How's this app doing?"
- "Check the health of myapp"
- "What's wrong with myapp on garden?"

Reports include: app status, service states, deployment history, log analysis, diagnostics, and recommendations.

## Commands reference

The plugin teaches Claude to use `miren help` for self-discovery:

```bash
miren help --commands             # list all commands
miren help app.list               # help for a command (use . for spaces)
miren help "app list"             # alternative: quote the command
miren help app.list sandbox.list  # multiple commands at once
```

## License

MIT

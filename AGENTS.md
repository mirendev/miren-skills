# Miren

This project provides skills for interacting with the Miren platform.

## Available Skills

- **use-miren**: Core skill for operating miren. Automatically invoked when you mention miren or ask about miren workflows. Discovers commands via `miren help`, supports cluster targeting with `-C`.
- **app-setup**: Analyzes application source code to discover requirements (env vars, databases, services) and walks you through setting up the app on Miren.
- **app-health**: Deep inspection of a single miren app — status, logs, deployment history, and diagnostics.
- **cluster-health**: Surveys all apps and services across a miren cluster and produces a structured health report.

## Miren CLI

Use `miren help --commands` to discover available commands. Use `miren help <command>` for detailed help on any command (use `.` for spaces, e.g., `miren help app.list`).

Most commands accept `-C <cluster>` to target a specific cluster.

Prefer `--json` or `--format json` output where available for reliable parsing.

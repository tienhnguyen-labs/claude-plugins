# Claude Code Plugins

One command installs a personal setup for everyday work in Claude Code.

## You need

- Install [Claude Code](https://code.claude.com/docs/en/setup), then open it once

## 1. Install

In your project folder, run:

```
claude plugin install tienhnguyen --marketplace tienhnguyen-labs/claude-plugins --scope local
```

> The plugins it depends on are installed with it

They all run only for you, in this folder. To use them in every project, leave out `--scope local`.

## 2. Start

In the same folder, run `claude --agent team-leader` each time you start work

> It hands your task to the right agent

## 3. Feedback

Questions or problems? [Open an issue](https://github.com/tienhnguyen-labs/claude-plugins/issues)

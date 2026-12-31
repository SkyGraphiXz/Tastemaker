# The design skill

`siteshot-craft` teaches your coding agent to plan, build and check an interface like a designer. It works as a skill and as an MCP server.

## How a build goes

1. **Choose a reference.** The agent picks one or two of the 14 references that fit the task.
2. **Write the contract.** Palette, fonts, layout and section order go in writing. `audit_design_contract` has to pass before the agent writes any interface code.
3. **Build.** The code uses the colours and sizes from the contract.
4. **Check.** The linter and the five-pass gate run. The work is not done until they pass.

## Install

Run this in the `siteshot-craft` folder. It finds the apps you have:

```bash
node bin/siteshot-craft.mjs install --client auto
```

To choose one app, replace `auto` with `codex`, `cursor`, `vscode`, `antigravity` or `kiro`.

**Claude Code:**

```bash
claude plugin marketplace add /path/to/siteshot-craft
claude plugin install siteshot-craft@aisiteshot4agent
```

**Gemini CLI:**

```bash
gemini extensions link /path/to/siteshot-craft
```

## The eight tools

| Tool | What it does |
|---|---|
| `list_references` | Lists the design references |
| `search_references` | Finds a reference by words, such as "dark telemetry" |
| `get_reference` | Returns one full reference |
| `get_skill_playbook` | Opens a playbook with the rules for one subject, such as motion or 3D |
| `audit_design_contract` | Checks the plan before anything is built |
| `list_skills` | Lists the skill library |
| `get_skill` | Opens one skill |
| `request_human_review` | Stops and asks you when the agent is stuck or a choice is yours |

## Try it

> Build a pricing page for my command-line tool. Choose a reference, write the design contract first, and show it to me before you build.

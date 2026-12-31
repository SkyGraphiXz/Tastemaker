<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-3d-dark.webp">
  <img src="assets/logo-3d-light.webp" width="260" alt="The Tastemaker logo: a glossy blue knot turning inside two metal rings">
</picture>

# Tastemaker

**Give your coding agent taste. Ship designed, not generated.**

A design skill, a library of 374 skills and a live Builder for the front ends your coding agent makes.

[What it does](#what-it-does) · [The Builder](#the-builder) · [Get started](#get-started) · [Connect your agent](docs/connect-your-agent.md) · [Questions](#questions)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/landing-dark.webp">
  <img src="assets/landing-light.webp" alt="The Tastemaker landing page, with a board of design runs">
</picture>

</div>

> [!NOTE]
> This repository holds the documentation. The source code of Tastemaker is private.

## What it does

AI agents write working front ends, but many of them look the same. Tastemaker gives your agent the habits of a design studio:

| Part | What your agent gets |
|---|---|
| **Design references** | 14 references with palette, fonts, layout and what to avoid |
| **Design contract** | A written plan for colour, type and section order. It must pass a check before any interface is built |
| **Linter** | Finds the patterns that make a page look generated |
| **Five-pass gate** | The last checks before a page counts as done |
| **Skill library** | 374 skills, from front end and SEO to security. Each one loads only when a task needs it |
| **Builder** | A design editor in the browser, where you and your agent work on the same canvas |

<table>
<tr>
<td align="center"><img src="assets/flow-grammar.webp" width="250" alt="3D model of a page layout"><br><b>1. Choose a reference</b></td>
<td align="center"><img src="assets/flow-contract.webp" width="250" alt="3D model of a clipboard and a stamp"><br><b>2. Pass the contract</b></td>
<td align="center"><img src="assets/flow-gate.webp" width="250" alt="3D model of five gates with a check mark"><br><b>3. Clear the gate</b></td>
</tr>
</table>

More about the skill and its eight tools: [docs/design-skill.md](docs/design-skill.md)

## The Builder

A full interface design editor in your browser. Your agent works on the same canvas as you, one layer at a time, and you can undo each step.

<img src="assets/builder.webp" alt="Open the Builder and watch your agent design: a 3D picture of the canvas with an agent's arrow on it">

- **Design:** pages, frames, auto layout, components, variables and styles
- **Prototype:** links, animation and a Present mode
- **Watch your agent:** it moves over the canvas as an arrow with a name, and you can stop it at any time
- **Keep your work:** designs are saved in your browser by themselves, and you can export the whole project to a folder or a ZIP
- **Get a website:** every design has its own web page on your computer, made again after each change

How to use it: [docs/builder.md](docs/builder.md)

## 3D you can touch

The 3D objects on the Tastemaker website are real models, and they react to you.

**A lamp that follows your pointer.** Drag the line to compare a generic page with a designed one.

<img src="assets/lamp-3d.webp" alt="One lamp page shown twice: a plain version on the left, and a 3D blue desk lamp lighting a dark scene on the right">

**The skill library as a small city.** One block is one skill. Drag to turn it, and click a tower to open it.

<img src="assets/library-3d.webp" alt="A 3D city of pale blue blocks with an icon on each tower, next to a list of skill groups">

**How a build flows.** References and rules go in on the left, and checked code comes out on the right.

<img src="assets/registry-3d.webp" alt="A diagram with 3D pipes: six inputs run through visual grammar, design contract and five-pass gate to six outputs">

## The whole website

All sections of the Tastemaker website, with its colours and 3D models:

<img src="assets/website-sections.webp" alt="All sections of the Tastemaker website side by side, with its 3D models and colours">

<img src="assets/brand.webp" alt="The Tastemaker brand: the glossy blue knot logo on a blue background">

## Works with

Claude Code · Codex · Cursor · VS Code · Antigravity · Kiro · Gemini CLI · Claude Desktop · OpenCode

Any other app that can start a local MCP server works too.

## Get started

You need a copy of Tastemaker, [Node.js](https://nodejs.org) 20 or newer, and [pnpm](https://pnpm.io).

1. In the Tastemaker folder, install and start it:

   ```bash
   pnpm install
   pnpm dev
   ```

2. Open `http://localhost:5173/builder.html` and keep the tab open.
3. Click an empty part of the canvas, then **Set up agents** in the right panel, and choose your app.
4. Ask your agent: *"Look at my Tastemaker canvas and tell me what is on it."*

Steps for each app: [docs/connect-your-agent.md](docs/connect-your-agent.md)

## Questions

**Where are my designs saved?**
In your own browser. Export a project to keep a copy somewhere else.

**Can my agent open files or share my design?**
No. Files, sharing, plug-ins and preferences stay with you.

**Can my agent use the Builder on a published website?**
No. The connection works only on your own computer, while Tastemaker is running there.

**Can I use a local model?**
Yes. In the Builder, open **Agent**, then **Models**, and choose **Custom endpoint** for Ollama or any OpenAI-compatible address.

## Credits and licence

The Builder's editor is based on [FigCraft](docs/builder.md#the-editor-inside), which is open source under the MIT and Apache 2.0 licences.

Tastemaker is built by AIsiteshot4agent. All rights reserved.

# The Builder

The Builder is an interface design editor that runs in your browser. Start Tastemaker with `pnpm dev`, then open `http://localhost:5173/builder.html`.

<img src="../assets/builder.webp" alt="Open the Builder and watch your agent design: a 3D picture of the canvas with an agent's arrow on it">

## Find your way

| Where | What |
|---|---|
| Left | **File** (pages and layers), **Assets** (components), **Icons**, **Agent** (chat), **Variables** |
| Middle | The canvas, with the tools in a bar at the bottom |
| Right | **Design** and **Prototype** settings for what you selected |
| Top right | The play button presents your prototype. The arrow beside it also has **Preview**, **Open website** and **Copy website link** |

## Work with an agent

There are two ways:

- **In the Builder:** open **Agent**, connect a model in the **Models** tab, and write what you want. You can add reference pictures, or dictate with the microphone.
- **From your own app:** connect Claude Code, Cursor or another app. See [Connect your AI app](connect-your-agent.md).

The agent appears on the canvas as an arrow with its name, and you see each layer as it is made. Press **Stop** to stop it. Each list of changes is one undo step.

## Save and export

- Designs are saved in your browser a moment after each change. **Recent** lists them.
- **Export project**, in the menu beside the file name, saves everything to a folder or a ZIP. You can also export one page, the components, the assets or a finished website.
- To open an export again, use **Recent**, then **Import folder** or **Import file**.

Clearing your browser's site data also removes the designs saved there. Export the ones you want to keep.

## The editor inside

The editor is based on FigCraft, an open-source design editor written in Rust and compiled to WebAssembly. FigCraft is available under the MIT and Apache 2.0 licences. Its licence files come with every copy of the Builder.

# Mind Map Notes for Claude

A keyboard-first **mind-map notebook** that Claude sets up for you as an artifact. You write into it as you learn: notes branch out with Tab and Enter, maps save across devices, and you can ask Claude about any note right where you wrote it.

![An AI fundamentals mind map with colour-coded branches, emoji and links](docs/screenshot.png)

> Most mind-map skills *generate* a diagram from text you already have (Mermaid, markmap, images). This one is different: it's a place where you build and keep maps over time.

## Features

- **Fast note-taking.**
  - Tab adds a child note and Enter adds a sibling.
  - Type to edit, use the arrow keys to move around, and drag notes onto a new parent.
  - Notes save while you type.
- **Many maps.** ⌘O opens a quick switcher to find a map or create a new one. Each map has its own link.
- **Links.**
  - `[[Map name]]` links to another map.
  - ⌘K or `[[` links to a single note.
  - Backlinks show which maps point to the one you're on.
  - Back and forward (⌘[ / ⌘]) step through your jumps.
- **Ask Claude on any note.** Press Alt+Q. The answer streams into a pop-up, and you can keep asking follow-up questions. The thread is saved with the note.

  <img src="docs/answer.png" alt="Claude's answer to a flagged note, shown in a pop-up" width="720">

- **Find things.**
  - ⌘F lists search results and zooms to the one you pick.
  - ⇧⌘F highlights matches across the map.
  - Bookmarks and zoom-to-note (Alt+Z) help on big maps.
- **Make it yours.**
  - Colours per branch and emoji per note.
  - Bold, italic and underline.
  - Three layouts: left-to-right, balanced, and columns.
  - Seven fonts, including hand-drawn, handwriting and typewriter styles.
  - Images (paste or drop) and clickable `https://` links.
- **Storage stats** sit in the map switcher (⌘O).

  <img src="docs/switcher.png" alt="The map switcher listing several maps with storage use" width="720">

  Each map holds up to 256 KB, about 3,000 to 4,000 notes. Answers and images are stored separately.

## Install

### Claude app (claude.ai or desktop): full experience

1. Download `mindmap-notes.zip` from the [latest release](../../releases/latest).
2. In Claude, go to **Customize → Skills**, click **+**, then **Upload a skill**, and choose the zip.
3. In a new chat, say: **"Set up my mind map app."**

Claude publishes your own private copy as an artifact. Your maps are saved to your account.

### Claude Code

```
/plugin marketplace add sathishgs/mindmap-notes
/plugin install mindmap-notes@mindmap-notes
```

Claude Code can't publish artifacts, so it saves the app as an HTML file for you to open in a browser. Maps are then saved in that browser only, and images and Ask Claude are unavailable.

### Other agents that support Agent Skills

Copy `plugins/mindmap-notes/skills/mindmap-notes/` into your agent's skills folder. Behaviour is the same as in Claude Code.

## Using it

Press the **Keys** button (keyboard icon) in the app for every shortcut. To get started:

| Key | What it does |
|---|---|
| Tab / Enter | New child / sibling note |
| Esc | Stop typing |
| ⌘O | Switch or create a map |
| ⌘K, or type `[[` | Link to a note or map |
| ⌘F | Search |
| Alt+Q | Ask Claude about the note |
| Alt+Z | Zoom to the note |
| ⌘[ | Go back |

From chat you can also ask Claude things like "answer the questions I flagged in my mind map".

## Privacy

Your maps live in the artifact's own storage in your Claude account, and only you can see them unless you share the artifact. Ask Claude uses your own Claude usage, and Claude asks your permission the first time.

## Licence

- App and skill: [MIT](LICENSE).
- Bundled font: **Typewriter Elite**, a renamed and merged build of Special Elite by Astigmatic, under the Apache License 2.0. See [`licenses/`](plugins/mindmap-notes/skills/mindmap-notes/licenses).
- Other fonts load from Google Fonts.

Not affiliated with or endorsed by Anthropic.

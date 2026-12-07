---
name: mindmap-notes
description: Set up, update or repair a keyboard-first mind map notes app, and answer, add or reorganise notes in it. Use for any request about the mind map app or its notes.
license: MIT (app). Bundled typewriter font under Apache-2.0, see licenses/.
---

# Mind map notes

`assets/index.html` is a complete, tested, single-file web app (fonts embedded). Publish it as-is. Don't rewrite it; make targeted edits only when the user asks for a change.

## Set up

### In the Claude app (claude.ai / desktop), the full experience

1. Publish `assets/index.html` unchanged as a new artifact titled **"Mind Maps"** (icon `map`).
2. Declare its capabilities exactly: `{"db": {}, "assets": {}, "sample": {}}`.
   - `db` saves the maps to the user's account, so they sync across devices.
   - `assets` enables pasting and dropping images into notes.
   - `sample` powers Ask Claude.
3. Don't seed the database. An empty store opens one map called "My mind map". The user renames a map by editing its centre note.
4. Tell the user it's ready and point them to the **Keys** button (keyboard icon) for shortcuts.

### Where artifacts can't be published (Claude Code, other agents)

Save `assets/index.html` where the user asks and tell them to open it in a browser. In this mode:
- maps are saved in that browser only;
- images and Ask Claude are unavailable;
- the status line says "Saved in this browser only".

## Update an existing copy

When the user asks for the latest version, republish `assets/index.html` onto their existing artifact. Use the same slug, take the live version as the base, keep its title, and make sure the same three capabilities are declared. Maps live in the artifact's database, so they're kept.

## Data model (for answering or editing notes)

- `maps/<id>`: one map, `{root, nodes, lay, font, at, by}`. At most 256 KB, about 3,000 to 4,000 short notes.
  - The first map's id is `main`. Other ids are slugs of their names, also used as the URL hash (`#kafka-notes`).
  - `nodes` maps an id to `{t: text, k: [child ids], ...}`. Optional fields:
    - `c` folded · `d` got it · `q` ask Claude · `ans` answered (`1`) · `err`
    - `b` bookmark · `col` colour index · `em` emoji
    - `fb` / `fi` / `fu` bold / italic / underline
    - `img` [asset ids] · `s` side ("R"/"L", root children only)
- `maps/<id>/ans/<nodeId>`: Claude's answer, `{t, thread: [{q, a}], at}`. Answers and follow-ups live here so they don't count toward the map's limit.
- `index/<id>`: `{name, at, out}`, where `out` lists the lower-cased map names the map links to (used for backlinks).
- Links inside note text:
  - `[[Map name]]` links to a map.
  - `[[#nodeId|label]]` links to a note in the same map.
  - `[[Map name#nodeId|label]]` links to a note in another map.
  - `https://` URLs are clickable.

### Answering flagged questions from chat

When the user says "answer my ? notes": read `maps/<id>` and find nodes with `q: 1` and no `ans`. For each one:
1. **Set** `maps/<id>/ans/<nodeId>` to `{"t": "…", "thread": [], "at": <ms>}`.
2. **Merge** `{"nodes": {"<nodeId>": {"ans": 1}}}` into `maps/<id>` with `ifVersion` from your read.

Write answers in plain text: no Markdown, no `**`, short paragraphs, and `• ` bullets. Never overwrite the whole map document.

## Changing the app

Edit in place and keep everything else intact. These parts are load-bearing:

- **Saving:** a draft saves about 400 ms after typing pauses. The page ignores its own save echoes (`by` equals its client id) and never applies an older copy over newer edits. Closing the page never alters notes.
- **Zoom:** zoom only scales the finished drawing (`applyZoom`). Notes have no CSS transitions. Note sizes are cached and measured inside the wide `#nodes` layer.
- **Undo:** each round of typing is a single undo step.
- **Fonts:** fonts load one per stylesheet and only count as loaded once they arrive. "Typewriter Elite" is embedded. Keep its licence comment.

After a change, test in a browser if you can:
1. Create notes with Tab and Enter.
2. Reload mid-typing.
3. Switch maps with ⌘O.
4. Check that no note is lost and every line meets its note.

## Known caveat

Grammar extensions such as Grammarly can swallow typing events, which can leave new notes saved empty. If the user reports empty notes, ask whether one is on. The fix is to add `data-gramm="false" data-gramm_editor="false" data-enable-grammarly="false"` to the note text elements.

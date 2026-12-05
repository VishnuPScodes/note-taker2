# Paper Notes (JotUp)

A personal notetaker in one self-contained `index.html` (HTML + CSS + vanilla JS, no build step, no login, no server). Live at https://jotup.vercel.app.

- **Local-first.** Notes live in the browser's IndexedDB (`paper-notes`). In Chrome/Edge you can also choose a folder on your computer and every note is written there as a readable `.json` file (File System Access API). In browsers without it (Brave by default, Safari, Firefox) notes stay in the browser only: use **Settings → Export all** now and then. Nothing leaves the browser unless you turn folder sync on.
- Notebook-style editor with `/` slash commands, to-dos, toggles, dropdowns, callouts, tables, code blocks (Copy button, language label), Mermaid diagrams, highlighter, `[[links]]` between notes with backlinks, and images saved to `/attachments/`.
- Version history per note, a secret guard that offers to blur API keys and passwords, recurring reminders, and a Recently deleted bin (30 days).

## Run locally
Open `index.html` in Chrome or Edge, or serve the folder (`python3 -m http.server`).

## Deploy
Static site. On Vercel, import this repo with Framework Preset **Other** and no build command.

## Agent API: `window.jotup`

Built so Claude (driving the browser) or a script in DevTools can create, update and read notes reliably. Every call returns a Promise. Writes go through one queue, so parallel calls never overwrite each other, and each one resolves only after the change is committed to IndexedDB (and to the folder, when one is connected).

```js
await jotup.ready
const {id, url, warnings} = await jotup.createNote({
  path: 'ishangam sga/dry run',          // folders are created if missing ('/' or '›' between levels)
  title: 'Test',
  markdown: '# Hi\n- [x] done\n\n```bash\necho hi\n```',   // or html: '<p>…</p>'
  tags: ['Dry run'],                      // optional; also color: '#dbeafe', pinned: true
})
await jotup.appendToNote(id, '- one more line')            // Markdown string, or {markdown} / {html}
await jotup.updateNote(id, {title: 'New title', markdown: '…', tags: [], pinned: false, path: 'Other/folder'})
await jotup.getNote(id)          // {id, title, path, folderId, tags, color, pinned, created, updated, url, html, markdown}
await jotup.listNotes({path: 'ishangam sga', includeSubfolders: true, tag: 'Dry run', limit: 100})
await jotup.search('echo')       // same matching as the search box
await jotup.listFolders()
await jotup.listVersions(id)     // earlier versions, newest first
await jotup.restoreVersion(id, vid)
jotup.open(id)                   // show it (same as visiting #/n/<id>)
jotup.help()
```

- If the note is open in the editor, appends and updates show up there immediately. Anything you typed but hadn't saved yet is kept and saved together with the change.
- `warnings` lists credentials the secret guard spotted in what was written (for example "an AWS access key").
- Before every API write, the previous text is kept in Version history.
- Other open JotUp tabs pick up changes straight away (BroadcastChannel). A tab where you are reading a note refreshes it; a tab where you are typing keeps your text and shows a notice.

### Events and state for scripts
- `#ed` (the note body, `role="textbox"`, `aria-label="Note body"`) carries `data-save-state="saved" | "dirty" | "error"`.
- `window` receives a `jotup:saved` CustomEvent after every save, with `event.detail.id`.
- Test ids: `note-title`, `save-note`, `new-note`, `new-folder`. Cards are `role="button"` with `aria-label="Open note: <title>"`; folders `aria-label="Open folder: <name>"`.

## Deep links
| URL | Shows |
|---|---|
| `/#/` | Home |
| `/#/f/<folder-id>` | That folder |
| `/#/n/<note-id>` | That note, opened in the editor |
| `/#/new?folder=<folder-id>` | A new note in that folder (becomes `#/n/<id>` once saved) |

Back and Forward move between them.

## Markdown
Pasted Markdown (plain-text clipboard, as copied from Claude) and Markdown sent to the API become editor blocks:

`#`–`###` headings (`####`+ become level 3) · paragraphs (single line breaks kept) · `**bold**` `*italic*` `` `code` `` `~~strike~~` `==highlight==` `<u>underline</u>` · `[links](https://…)` and bare URLs (only `http(s):`, `mailto:`, `tel:` and `#/` links are kept) · `[[Note title]]` links · bullet, numbered and `- [ ]` / `- [x]` to-do lists, nested by indentation · `> quotes` · callouts `> [!INFO]`, `[!WARNING]`, `[!DANGER]`, `[!SUCCESS]`, `[!NOTE]` (GitHub's `[!TIP]`, `[!IMPORTANT]`, `[!CAUTION]` also work) · fenced code with a language (`` ```mermaid `` draws a diagram) · pipe tables · `---` dividers · `<details><summary>` toggles · tables drawn with box characters (`┌─┬─┐`). Raw HTML inside Markdown is shown as text, never run.

**Export as Markdown** (note ⋯ menu) and **Export all** produce the same syntax back. **Import Markdown file…** is in each folder's ⋯ menu.

## Backup
- **Settings → Export all (.zip)** gives you `backup.json` (everything: notes, folders, tags, reminders) plus every note as a `.md` file in its folder path, with front matter (`id`, `title`, `tags`, `created`, `updated`).
- **Import backup…** accepts that `.zip` or the `.json`. Notes keep their ids, so importing into a fresh profile restores identical notes, and importing twice doesn't duplicate.
- Settings shows the last backup time. In browser-only mode the header badge shows a dot when it's more than 7 days old.

## Storage
IndexedDB `paper-notes`: `meta` (settings, folders, tags, and each note's history under `ver:<noteId>`, newest 40), `notes` (full notes), `index` (light entries for lists and search). The app opens the database without asking for a new version, so it never upgrades it and an old open tab can never block a new one. `localStorage` holds only theme and editor-window preferences.

## What survives `sanitize()`
Every note's HTML passes through `sanitize(html, paste)` when it is loaded, and again when HTML is pasted or sent to the API.

**Always removed:** `script`, `style`, `iframe`, `object`, `embed`, `link`, `meta`, `title`, `form`, `input`, `textarea`, `button`, `svg`, `video`, `audio`, `canvas`, `noscript`; every `on*` attribute; `href`/`src`/`action` values starting with `javascript:` or `data:text`. The API also drops `<img>` (only attachment figures are images).

**Pasted HTML** keeps only these tags, with all attributes except `href` removed: `p div br h1 h2 h3 ul ol li b strong i em u s strike del a code blockquote hr mark span pre table thead tbody tr td th`. `h4`–`h6` become `h3`; images are dropped.

**Notes, the API and templates** keep these tags and their attributes, and the editor recognises these structures:

| Block | Markup |
|---|---|
| To-do list | `ul.todo > li[data-checked="true\|false"]` |
| Toggle | `div.toggle[data-open="1\|0"] > div.tg-head(span.tg-arrow + span.tg-title) + div.tg-body` |
| Callout | `div.callout[data-kind="info\|warn\|danger\|success\|note"] > span.co-ic + div.co-body` |
| Code block | `pre.codeblock[data-lang] > code` (`data-lang="mermaid"` renders a diagram) |
| Table | `table.tbl > thead > tr > th` + `tbody > tr > td` |
| Highlight | `mark.hl-y \| .hl-g \| .hl-p \| .hl-b \| .hl-o` |
| Dropdown | `span.dd[data-label][data-options="A\|B\|C"][data-value]` |
| Note link | `a.note-link[data-note="<id>"][href="#/n/<id>"]`, or `a.note-link.missing[data-title]` |
| Blurred secret | `span.secret` |
| Image / file | `figure.photo[data-att]`, `a.file-att[data-att]` (files live in the folder's `/attachments/`) |

The Copy button, language label and drawn diagrams are added on screen (`.deco`) and never saved.

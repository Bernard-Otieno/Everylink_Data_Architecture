# Everylink data architecture

Interactive map of the Everylink pilot database: tables, views, a data dictionary and notes.

**Live page:** `https://<your-username>.github.io/<repo-name>/`

## What's in this repo
| File | What it is |
|---|---|
| `index.html` | The interactive page (Tables, Views, Dictionary, Notes). No server needed. |
| `data.json` | The shared content everyone sees. Replace it to update the page. |
| `DATA_DICTIONARY.md` | Every table, column, link, view and note, readable on GitHub. |
| `diagrams/` | Static images of the tables and views. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Turn on GitHub Pages (once)
1. **Settings → Pages**
2. Source: **Deploy from a branch** · Branch: **main** · Folder: **/ (root)** · **Save**
3. After about a minute the page is live at the address above.

## Update what everyone sees
1. Open the live page and make your edits (click any text, drag boxes, add columns).
2. Click **Publish (data.json)**. A `data.json` file downloads.
3. In this repo: **Add file → Upload files**, drop in the new `data.json`, commit.
4. About a minute later, everyone sees the change when they open or refresh the page.

Edits on the page stay in that person's browser until someone publishes them this way.
If two people publish, the last upload wins, so agree on one person who uploads.
The working copy the team edits live is the Everylink page in Claude; publish from there to keep GitHub in step.

## PROMPT-VAULT

<br>

## 1. Hero Section

![Prompt-Vault](https://raw.githubusercontent.com/barshasantak/prompt-vault/main/images/promptvault_128.png)
 
<br>

Prompt Vault is the fast, private command centre for the prompts you rely on every day. Built to give your best prompts a dedicated home on your Mac, it helps you capture your ideas once, keep them neatly structured, and put them to work the moment you need them—with no cloud, no clutter, and nothing slowing down your workflow.

Crafting a great prompt takes time. Yet too often, the prompts that give you the best results end up buried in old chat histories, scattered across random notes, or rewritten from scratch over and over again. Prompt Vault solves that for good, giving you a fast, private home for your reusable prompts so your best work is always organised, searchable, and impossible to lose.

_Give your prompts the fast, private home they deserve. Write once. Find instantly. Copy in one click._


## 2. Why Prompt Vault?

• Write Once, Reuse Effortlessly: 
Stop starting from a blank page every time you open an AI tool. Save the prompts you come back to again and again, keep them in one dependable place, and build a personal prompt library you can rely on.

• Organize with Folders and Tags: 
Structure your library the way you think. Group your prompts into clear folders by project, topic, or workflow, and add tags so you can cross-reference and filter your collection effortlessly as it grows.

• Find Any Prompt in Milliseconds: 
Built for speed from the ground up. Skip the endless scrolling through past chats or messy documents—find the exact prompt you need instantly and stay in your flow.

• Copy with One Click: 
When you need a prompt, every second counts. Copy any prompt straight to your clipboard with a single click and paste it directly into whichever tool or assistant you are using.

• 100% Local. Completely Private: 
Your prompts hold your workflows, your ideas, and your hard-won refinements. Prompt Vault keeps everything stored 100% locally on your Mac. There is no cloud dependency and no unnecessary clutter—everything stays safely on your machine, completely under your control.


## 3. Built for anyone who works with prompts on a daily basis

• Developers and engineers keeping coding, debugging, and review prompts close at hand

• Writers, marketers, and creators maintaining consistent briefs, templates, and styles

• Researchers, analysts, and students organising repeatable workflows

• Anyone who wants a fast, reliable place to store their best prompts and never lose them


## 4. What Prompt Vault does

| You want to… | Prompt Vault gives you… |
|---|---|
| Keep prompts you reuse | A library with a title, text, folder and tags for each prompt |
| Reuse them in one click | **Copy** (⇧⌘C), plus **Pinned**, **Most Used** and **Recently Used** shortcuts at the top of the sidebar |
| Find one among hundreds | Instant search across titles, text and tags (⌘K) |
| Know how big a prompt is | A live **Words · Characters · ~Tokens** bar, with a warning for very large prompts |
| Make variations safely | **Duplicate** (⌘D): edit a copy without touching the original |
| Share prompts or avoid lock-in | **Export** to Markdown files or one JSON bundle; **import** by drag and drop |
| Never lose your work | Automatic daily backups, one-click **Restore** with an automatic safety net |
| Trust your history | A tamper-evident **audit log** you can verify at any time |

**Privacy in one sentence:** Prompt Vault has no account, no cloud, no analytics and makes no network connections; your data lives in one folder on your Mac (see [section 14](#14-where-your-data-lives-privacy-and-moving-to-a-new-mac)).


## 5. Installing and first launch

**Requirements:** a Mac running **macOS 14 Sonoma or later**. No other software is needed.

1. Drag **Prompt Vault** into your **Applications** folder (or run it from where you were given it).
2. Open it. If macOS says the app can't be opened because the developer can't be verified (this happens with apps not distributed through the App Store), open **System Settings ▸ Privacy & Security**, scroll to the message about Prompt Vault, and click **Open Anyway**. You only need to do this once.
3. On first launch the app creates its data folder and takes its first backup automatically.
4. You may see a macOS prompt about **Keychain** access. Prompt Vault stores a small integrity marker for its audit log there (see [section 11](#11-the-audit-log)). Choose **Always Allow**. If you choose Deny, the app still works, and Settings ▸ Audit Logs will show a warning.

> **Closing the window quits the app.** Backups run while Prompt Vault is open, so leaving it open (or opening it regularly) keeps your backups current.


## 6. Quick start (5 minutes)

1. **Create a prompt:** press **⌘N**, type a title and the prompt text. Optionally add tags and choose a folder.
2. **Save:** press **⌘S**.
3. **Copy it:** press **⇧⌘C** (or click **Copy**). A "Copied!" badge appears; paste anywhere.
4. **Keep it handy:** click the **star** to pin it. Pinned prompts live under **Pinned** at the top of the sidebar.
5. **Find it later:** press **⌘K** and type a few letters of the title, a word from the text, or a tag.

That's the whole loop. The rest of this guide covers each part in detail.


## 7. The window at a glance

```
┌───────────────┬──────────────────────┬─────────────────────────────────────────────┐
│  SIDEBAR      │  PROMPT LIST         │  DETAIL        [🔍 Search …  ⌘K]  ⬆▾  ✎     │
│               │                      │  Copy  Edit  Save   ☆  ⧉  🗑                │
│ Quick Access  │  Title               │                                             │
│  ★ Pinned     │  preview text…       │  Title                                      │
│  🔥 Most Used  │  Dec 9 · Copied 4×   │  📁 Work › Clients · Updated … · Copied 4×  │
│  ⟲ Recently…  │                      │  [tag] [tag]                                │
│ Library       │  Title               │  ┌───────────────────────────────────────┐  │
│  All Prompts  │  preview text…       │  │ prompt text                           │  │
│  Uncategorized│                      │  └───────────────────────────────────────┘  │
│ Folders       │                      │  Words 128 │ Characters 742 │ ~Tokens 186   │
│  📁 Work      │                      │                                             │
│ Tags          │                      │                                             │
│  # email   4  │                      │                                             │
│ [New Folder]  │                      │                                             │
└───────────────┴──────────────────────┴─────────────────────────────────────────────┘
```

- **Sidebar (left):** *Quick Access* (Pinned, Most Used, Recently Used), *Library* (All Prompts, Uncategorized), your **Folders**, and your **Tags** with counts. The **New Folder** button is at the bottom.
- **Prompt list (middle):** the prompts in whatever you selected on the left, with a text preview, last-edited date and "Copied N×" when relevant. The window subtitle shows how many prompts are listed.
- **Detail (right):** the selected prompt, with its action bar (**Copy, Edit, Save**, plus **star**, **Duplicate** and **trash** icons) and the size bar at the bottom.
- **Search bar (top centre):** always visible. **Import / Export** menu and **New Prompt** button are at the top right.


## 8. Working with prompts

### Create

Press **⌘N** (or click the **New Prompt** pencil-and-square button). The editor opens with:

- **Title** — up to 200 characters. If you leave it empty, the first line of the prompt text (up to 60 characters) becomes the title; if there is no text either, it's called **Untitled Prompt**.
- **Folder** — defaults to the folder currently selected in the sidebar, otherwise *Uncategorized*.
- **Tags** — see [Tags](#tags).
- **Text** — the prompt itself, in a monospaced font so formatting and code stay aligned.

**Save** (⌘S) becomes available once you've typed something. **Cancel** discards a prompt you haven't saved yet.

### View

Selecting a prompt shows it read-only: title (with a ★ if pinned), folder path, last-updated time, usage ("Copied 4×, last Dec 9, 2:14 PM"), tags and the full text. You can select and copy any part of the text with the mouse.

### Edit and save

Click **Edit** (⌘E). Change the title, folder, tags or text, then **Save** (⌘S) or **Cancel**. An orange **Unsaved** badge shows while you have changes.

**You can't lose edits by accident.** If you click another prompt, change folders, start a new prompt, duplicate, or quit while an edit has unsaved changes, Prompt Vault asks you to **Save**, **Discard Changes** or **Cancel**.

### Copy

Click **Copy**, press **⇧⌘C**, or right-click a prompt ▸ **Copy Prompt**.

- Only the prompt **text** is copied (not the title).
- A **Copied!** badge confirms it.
- Each copy of a saved prompt adds one to its **copy count** and updates its **last copied** time. These power *Most Used* and *Recently Used*. (A prompt you are still writing, and haven't saved, can't be counted.)
- Copying from the editor copies exactly what's on screen, including unsaved changes.

### Pin (favourite)

Click the **star** in the action bar, hover over a prompt in the list and click its star, right-click ▸ **Pin**, or press **⌥⌘P**. Pinned prompts show a filled yellow star and appear under **Pinned**.

### Duplicate (fork)

Click the **Duplicate** icon, press **⌘D**, or right-click ▸ **Duplicate**.

- Creates **"Title (Copy)"** with the same text, folder and tags. The copy starts **unpinned** with **zero** usage; the original is never changed.
- The copy is **saved immediately** and opens in edit mode with the title selected, ready for you to rename and adapt.
- **Cancel** keeps the copy as it is. If you didn't want it, delete it.
- If you are looking at Pinned, Most Used or Recently Used, the app switches to *All Prompts* so you can see the new copy.

### Delete

Click the **trash** icon, right-click ▸ **Delete…**, or choose **Prompt ▸ Delete Prompt…**. Confirm in the dialog.

Deleting can't be undone inside the app, so if you delete something by mistake, [restore a backup](#10-backups-and-restore) that was made before the deletion. A tag that no remaining prompt uses is removed automatically.

### Size bar: words, characters, ~tokens

At the bottom of the detail pane (while viewing or editing) you'll see **Words**, **Characters** and **~Tokens**, updating as you type.

- **Tokens are an estimate.** Different AI models split text differently; expect roughly ±25 %. The formula is in [section 16](#f-token-estimate).
- A **Large prompt** badge (orange) appears at about **4,000** estimated tokens and a **Very large prompt** badge (red) at about **32,000**. Hover over the badge for the explanation: it may not fit smaller context windows and can be costly to paste into an API playground.


## 9. Organising: folders and tags

### Folders

Folders can contain other folders, to any depth.

| Action | How |
|---|---|
| New folder | **New Folder** button at the bottom of the sidebar |
| New subfolder | Right-click a folder ▸ **New Subfolder…** |
| Rename | Right-click ▸ **Rename…** |
| Delete | Right-click ▸ **Delete…** |
| Move a prompt into a folder | Edit the prompt and choose the **Folder** |

- Selecting a folder shows its prompts **and those in all its subfolders**.
- Folder names can be up to 120 characters and must be unique among siblings (ignoring upper/lower case).
- **Deleting a folder never deletes prompts.** Its prompts and subfolders move up one level (to the parent folder, or to *Uncategorized*/the top level). If a moved subfolder's name would clash, it becomes "Name (2)".
- **Uncategorized** shows prompts that aren't in any folder.

### Tags

Tags are labels that cut across folders (for example `email`, `gpt`, `code-review`).

- In the editor, type a tag and press **Return** or type a **comma**. Click the **×** on a tag to remove it. A **Suggestions** row offers your most-used tags (and narrows as you type).
- Tags ignore upper/lower case ("Email" and "email" are the same tag). A leading `#` is removed. A prompt can have **up to 20 tags**, each **up to 32 characters**.
- The sidebar lists every tag with how many prompts use it. **Click a tag to filter** by it (a ✓ appears). Select several to narrow further: a prompt must carry **all** the selected tags. Click **Clear** (next to the *Tags* heading) to remove the filter.


## 10. Finding prompts

### Search

Click the search bar or press **⌘K** (or **⌘F**). Results update as you type; press **Esc** to clear the box.

- Searches **titles, prompt text and tags** together.
- Words match from their **beginning**: "summ" finds "summarize" and "summary".
- Several words → **every** word must match (in any order).
- Upper/lower case, accents and punctuation don't matter. Characters such as quotes, `*`, `AND` and `OR` have no special meaning; they're treated as plain text.
- Best matches come first: title matches rank highest, then tags, then text.

> **Search works inside what you've selected.** The search bar combines with the sidebar: if a folder, Pinned, or a tag filter is selected, only those prompts are searched. To search *everything*, select **All Prompts** and clear any tag filter.

### Browsing

Pick anything in the sidebar to narrow the list: a folder, **Uncategorized**, a smart view, or tags. The list is sorted by most recently edited (smart views and search have their own order). Up to 1,000 prompts are listed at a time; narrow with a folder, tag or search for very large libraries.


## 11. Pinned, Most Used and Recently Used

Found under **Quick Access** at the top of the sidebar.

| View | Shows | Order |
|---|---|---|
| **Pinned** | Every prompt you've starred | Most recently edited first |
| **Most Used** | Your **25** most-copied prompts | Highest copy count first (ties: most recently copied) |
| **Recently Used** | The **25** prompts you copied most recently | Newest copy first |

Most Used and Recently Used fill in as you copy prompts; until then they show "Nothing Used Yet". Editing a prompt, or pinning one, doesn't change its usage. Only copying does.


## 12. Import and export

Take your prompts anywhere, and bring existing ones in, without lock-in. The same menu serves both: click the **Import / Export** button at the top right. It's grouped under **Import** and **Export** headings.

### Export

Choose what to export from the **Import / Export** menu (or **File ▸ Export**, or right-click):

| Export… | Markdown | JSON |
|---|---|---|
| **Selected prompt** | One `.md` file (you choose the name and place) | One `.json` file |
| **Current folder** (including subfolders) *(shown when a folder is selected)* | A folder of `.md` files that mirrors your folders | One `.json` bundle |
| **Entire library** | A folder of `.md` files that mirrors your folders | One `.json` bundle |

- For **Markdown files**, you choose a destination and Prompt Vault creates a new folder named **`PromptVault Export <date-time>`** inside it, so nothing is ever overwritten. File names come from prompt titles (characters macOS dislikes become `-`; duplicate names get " 2", " 3"). The result opens in Finder.
- For **JSON**, a single file holds all prompts **and** the folder structure, including empty folders.
- Exports contain the **saved** version of a prompt. Unsaved edits aren't included.
- **Included:** title, text, folder, tags, pinned state, created/updated dates. **Not included:** copy counts and last-copied times, because they describe your habits, not the prompt.
- In Markdown files, a `/` inside a folder name is written as `-` (because `/` separates folders). JSON keeps it exactly.

A Markdown prompt looks like this:

```markdown
---
title: "Summarize article"
folder: Work/Clients
tags: [gpt, email]
pinned: true
created: 2026-12-07T10:00:00Z
updated: 2026-12-07T11:30:00Z
---

Summarize the following article in five bullet points for a busy executive…
```

### Import

Three ways:

1. **Drag and drop** `.md`, `.markdown`, `.txt` or `.json` files, or whole folders of them, onto the Prompt Vault window.
2. **Drop onto a folder in the sidebar** (it highlights): every file goes straight into that folder.
3. **Menu:** **⇧⌘I**, or Import / Export ▸ **Import Prompts…**, or right-click a folder ▸ **Import Into Folder…**.

**Where do imported prompts go?** In this order:

1. Dropped/imported *onto a specific folder* → into that folder.
2. Otherwise, the file's own `folder:` (created if it doesn't exist; matched ignoring case).
3. Otherwise, if you imported a *folder of files*, the folder structure becomes your folder structure (the imported folder's name becomes a top-level folder; an export made by Prompt Vault is the exception: its `PromptVault Export …` wrapper is ignored).
4. Otherwise, the folder currently selected, or *Uncategorized* if none.

**How a file becomes a prompt**

- **Title:** the `title:` in the file's header, otherwise the **file name** (without extension).
- **Text:** everything after the header (or the whole file if there's no header).
- **Header (optional):** a block between two `---` lines at the top of the file with `key: value` lines. Recognised keys: `title`, `folder`, `tags` (a list like `[a, b]`, a dashed list, or comma-separated), `pinned` (also `favorite`, `starred`), `created` (also `date`), `updated` (also `modified`). Anything else is ignored. A leading `---` block is read as a header **only** if every line is a `key: value` pair; ordinary text between two horizontal rules is kept as prompt text.
- **Prompt Vault JSON bundles** (`.json`) are accepted too and restore folders, tags, pins and dates.

**Safety**

- Importing the same files twice is harmless: a prompt with the **same title, text and folder** as an existing one is **skipped** (and counted in the result message).
- An import is **all-or-nothing** for your library: either every readable file is added, or, if something goes wrong in the database, none is.
- Files that can't be imported never stop the others. They're listed in the result message. Reasons include: unsupported type, **larger than 5 MB**, not text (binary, or not UTF-8/UTF-16), empty, or an invalid/newer-version JSON bundle. A single import accepts up to **10,000 files**.
- When it finishes, a message such as *"Imported 12 prompts · 2 new folders · 3 duplicates skipped"* appears at the bottom of the window.


## 13. Backups and restore

### Automatic backups

Prompt Vault backs up your library for you:

- **When:** at launch (if the last backup is more than 24 hours old), **hourly checks** while the app is open, and right after your Mac **wakes from sleep**. So a day of sleep or time off is caught up as soon as you're back.
- **How:** a consistent snapshot is copied while you keep working, then checked with SQLite's integrity check and stamped with a **SHA-256 checksum** so tampering or corruption can be detected later.
- **Where:** `~/Library/Application Support/PromptVault/Backups/` (Settings ▸ Backups ▸ **Reveal in Finder**). File names look like `PromptVault-20261209T101530Z.sqlite` (UTC date and time) with a matching `.sha256` file.
- **How long:** backups older than your **retention** setting are removed after each successful backup. The **newest backup is always kept**.

**Settings ▸ Backups** (⌘,):

| Setting | Meaning |
|---|---|
| **Keep backups for N days** | 3 to 21 days (default **14**) |
| **Backup Now** | Take and verify a backup immediately |
| **Reveal in Finder** | Open the backups folder |

### Restore from a backup

Use this if you deleted something by mistake, imported something you regret, or a file was damaged.

1. Open **Settings ▸ Backups** (⌘,) and scroll to **Restore**. Each backup shows its date, size and number of prompts.
2. Click **Restore…** next to the backup you want, then confirm **Restore**.

What Prompt Vault does for you, in this order:

1. **Verifies the backup** — its checksum must match and it must pass SQLite's integrity check. A backup that fails, or has no checksum file, is rejected and **nothing is changed**.
2. **Saves a safety snapshot** of your *current* library, listed as **Before restore**.
3. **Swaps the backup in** (no restart needed) and upgrades it to the current format if it came from an older version.
4. **If anything fails, rolls back automatically** to your previous library and tells you so.
5. **Records the restore in the audit log.**

After a restore, the window resets to *All Prompts* with nothing selected.

**Undo a restore:** open the Restore list and restore the newest **Before restore** entry.

Good to know:

- A restore **replaces your whole library** with the backup's contents. It does not merge. To combine libraries, export from one and import into the other.
- Prompt Vault keeps the **5 newest** "Before restore" snapshots (separate from your daily backups and never counted as one).
- You can't restore while the main window has **unsaved edits**; save or cancel first.
- A backup and a restore can't run at the same time.
- A backup made by a **newer** version of the app, or a file that isn't a Prompt Vault database, is refused.
- Backups copied in from elsewhere must come with their `.sha256` file.


## 14. The audit log

Prompt Vault keeps a private, **tamper-evident** diary of what happened in your library. It's most useful if you need to know *"has anything been changed behind my back?"*

- Each entry is chained to the one before it with a cryptographic fingerprint (SHA-256). Editing, deleting or reordering any entry breaks the chain.
- The newest fingerprint is also stored in your Mac's **Keychain** (item *PromptVault.audit*), so even deleting the end of the log, or replacing the whole log with a forged one, is detected.

**What's recorded:** app launches; prompts created, updated, deleted, copied, pinned/unpinned, duplicated (with the prompt's id and title); folders created, renamed and deleted; settings changes; exports and imports (**counts only**); backups created, pruned, failed, restored, or failing to restore; log verification and rotation.

**What's never recorded:** prompt text, and the names or locations of files you import or export.

**Settings ▸ Audit Logs:**

| Control | Meaning |
|---|---|
| **Rotate log at** | 1, 3, 5, 10 or 20 MB (default **5 MB**). When the active log reaches this size it's archived (with its own checksum) and a new log starts that continues the chain |
| **Active log** line | Current size, number of archives, and the latest entry number |
| **Verify Log Integrity** | Checks every entry in every file |
| **Reveal in Finder** | Opens the logs folder |

**Reading the result of Verify Log Integrity**

- ✅ *"Chain intact: N entries across M files verified."*: nothing has been altered.
- ❌ *"Tampering or corruption detected"*: each problem is listed (see [the table in section 15](#verification-findings)).
- ⚠️ A warning about a missing **secure checkpoint** means the Keychain marker couldn't be found. The log itself may be fine, but removal of the newest entries can't be ruled out.

> The audit log is **tamper-evident, not tamper-proof**. It reliably reveals changes, but someone with full control of both your files and your Keychain could in theory forge history. For personal use that's the right trade-off.


## 15. Settings reference

Open with **Prompt Vault ▸ Settings…** or **⌘,**.

| Tab | Setting | Values | Default |
|---|---|---|---|
| Backups | Keep backups for | 3–21 days | 14 |
| Backups | Backup Now / Reveal in Finder | — | — |
| Backups | Restore list | every backup + "Before restore" snapshots | — |
| Audit Logs | Rotate log at | 1 / 3 / 5 / 10 / 20 MB | 5 MB |
| Audit Logs | Verify Log Integrity / Reveal in Finder | — | — |

Changes take effect immediately and are recorded in the audit log.


## 16. Keyboard shortcuts

| Action | Shortcut |
|---|---|
| New prompt | **⌘N** |
| Save | **⌘S** |
| Edit | **⌘E** |
| Copy prompt text | **⇧⌘C** |
| Pin / Unpin | **⌥⌘P** |
| Duplicate | **⌘D** |
| Search (focus the search bar) | **⌘K** or **⌘F** |
| Clear search | **Esc** (in the search bar) |
| Import prompts… | **⇧⌘I** |
| Settings | **⌘,** |
| Quit | **⌘Q** |

Everything else is in the menus: **File** (New Prompt, Import Prompts…, Export, Save), **Edit** (Search Prompts, Quick Search) and **Prompt** (Edit, Copy Prompt, Pin/Unpin, Duplicate, Delete Prompt…).


## 17. Where your data lives, privacy, and moving to a new Mac

### Locations

Everything is inside your user account:

```
~/Library/Application Support/PromptVault/
├── PromptVault.sqlite          ← your library  (you may also see -wal and -shm files: normal)
├── Backups/                    ← daily & manual backups, "Before restore" snapshots, .sha256 files
└── Logs/
    ├── audit.log               ← the active audit log
    └── archive/                ← rotated audit logs (+ .sha256 files)
```

To open it: in Finder choose **Go ▸ Go to Folder…** (⇧⌘G) and paste the path above. Your settings (backup retention, log size) are kept in the app's preferences. The audit log's integrity marker is a Keychain item named **PromptVault.audit** (account *chain-head*), visible in **Keychain Access**.

### Privacy

- Prompt Vault **never connects to the internet** and has no account, sync, telemetry or ads.
- Your library is stored **unencrypted** on disk, protected like any other file in your user account. Turn on **FileVault** (System Settings ▸ Privacy & Security) to encrypt your whole disk, and keep in mind that exports and backups are as sensitive as the library itself.

### Moving to a new Mac

**Easiest:** on the old Mac choose **Import / Export ▸ Entire Library as JSON Bundle…**, copy the `.json` file across, and on the new Mac use **Import Prompts…**. Folders, tags, pins and dates come along. (Copy counts don't.)

**Exact copy:** on the new Mac, after launching Prompt Vault once, copy the old Mac's backup `.sqlite` file *and its `.sha256` file* into the new Mac's `Backups` folder, then restore it from **Settings ▸ Backups**.

### Uninstalling

Delete the app. Your data stays in the folder above until you delete it. To remove everything, also delete `~/Library/Application Support/PromptVault` and the **PromptVault.audit** item in Keychain Access.


## 18. FAQ

**The list is empty, but I know I have prompts.**
Check what's selected in the sidebar and whether a tag filter or a search is active: they combine. Select **All Prompts**, click **Clear** next to *Tags*, and clear the search box.

**Search doesn't find a word I know is there.**
Search matches the *start* of words ("summ" finds "summary", but "mary" doesn't) and is limited to the current sidebar selection (see [section 7](#7-finding-prompts)).

**Delete didn't seem to work.**
After confirming **Delete**, the prompt leaves the list immediately. If you're looking at *Pinned*, *Most Used* or *Recently Used*, check *All Prompts* too. If a delete fails, a message appears at the bottom of the window.

**"Most Used" / "Recently Used" are empty.**
They fill in as you copy prompts with **Copy** / ⇧⌘C.

**My Mac asked for Keychain access.**
That's the audit log's integrity marker. Choose **Always Allow**. If you denied it, Settings ▸ Audit Logs shows *"Couldn't update the secure checkpoint…"*; the log still works but can't detect removal of its newest entries. Allow access in **Keychain Access** to fix it.

**Settings ▸ Audit Logs says "The secure checkpoint is ahead of the log (entries may have been removed)".**
The Keychain marker remembers an entry that is no longer in the log files: the log files were deleted or shortened. If you did that deliberately (for example, you cleared the `Logs` folder), delete the **PromptVault.audit** item in Keychain Access and relaunch to start a fresh chain.

**Can I use Prompt Vault on more than one Mac?**
There is no sync. Use **JSON export/import** to copy a library between Macs.

**Can I edit the exported Markdown files in another app and re-import them?**
Yes. Keep the header block (or not: without it the file name becomes the title), then import them back. Re-importing unchanged prompts is safe: exact duplicates are skipped. An edited prompt is imported as a new prompt, because it no longer matches the old text.


## 19. Troubleshooting

**Messages you might see**

| Message | Meaning / what to do |
|---|---|
| *Prompt Vault couldn't start* | The database couldn't be opened (disk full, permissions, or damage). Free up space or check the data folder's permissions. As a last resort restore a file from the `Backups` folder by hand (see [section 16-G](#g-backups-and-restore-internals)). |
| *A folder named “X” already exists here.* | Folder names must be unique within the same parent (case-insensitive). |
| *There are no prompts to export.* | The selection (for example an empty folder) contains no prompts. |
| *Nothing new to import* | Everything in the files already exists in your library. |
| *N files skipped: file — reason* | See import reasons in [section 9](#import). |
| *Save or cancel the edit that's open in the main window first. A restore would discard it.* | Finish or cancel your edit, then restore again. |
| *The backup's checksum doesn't match (file modified or corrupt). Nothing was changed.* | The backup file was altered or damaged. Use a different backup. |
| *This backup has no checksum file, so it can't be verified. Nothing was changed.* | Put the matching `.sha256` file next to the backup. |
| *This backup can't be restored: it was made by a newer version of Prompt Vault.* | Update Prompt Vault, then try again. |
| *… Your library was rolled back to how it was before the restore.* | The restore failed part-way; nothing was lost. |
| *A backup or restore is already in progress.* | Wait a moment and try again. |

<a id="verification-findings"></a>
**Verify Log Integrity findings, in plain language**

| Finding | What it means |
|---|---|
| `modifiedEntry` | An entry's contents were changed after it was written |
| `chainBreak` | An entry doesn't link to the one before it (it was edited and re-fingerprinted, or spliced in) |
| `deletedEntries` | Entries are missing from the sequence (or a whole archive file is missing) |
| `reorderedOrDuplicate` | Entries are out of order or repeated |
| `malformedLine` | A line isn't a valid log entry (damaged or edited) |
| `archiveHashMismatch` | An archived log file no longer matches its recorded checksum |
| `badContinuation` | A new log file doesn't correctly continue from the previous one |
| `truncated` | The log ends earlier than the Keychain marker says it should: the newest entries were removed |
| `checkpointMismatch` | The log doesn't match the Keychain marker: history was rewritten |
| `checkpointMissing` *(warning)* | No Keychain marker found, so removal of the newest entries can't be ruled out |
| `unreadableFile` | A log file couldn't be read |

If a real problem appears and you didn't touch the files, first make sure no sync or clean-up tool is modifying the `Logs` folder, then restore from a backup if you suspect your library, and keep the logs folder for reference.


## 20. Reporting Issues
You can report any issues here: [https://forms.gle/XDUkjJ2TJzEruakX9](https://forms.gle/XDUkjJ2TJzEruakX9){:target="_blank"}

Please provide clear, detailed information and the correct repository for the issue so it can be properly triaged and addressed. 


## 21. Technical reference

For the curious, administrators, and anyone who wants to verify or recover data by hand.

### A. Architecture

- **App:** a native macOS SwiftUI application (display name *Prompt Vault*, bundle identifier `com.example.PromptVault`, version 1.0, macOS 14+). One window; closing it quits the app. Settings via **⌘,**.
- **Core library** (`PromptVaultCore`, a local Swift package): database, search, import/export, backup/restore and audit log. **No third-party dependencies**: it uses Apple's own **SQLite 3** (built into macOS), `CryptoKit` for SHA-256, and the system **Keychain**.
- **Database access:** a single Swift **actor** owns one read-write SQLite connection (**WAL** journal, foreign keys enforced, 5-second busy timeout). All reads and writes are serialised on it, and every write is one transaction that rolls back on error. After every committed change (and after a restore) the list, folder and tag views refresh automatically.
- **Backups** read from their own read-only connection, so a backup never blocks editing.

### B. Database structure

File: `PromptVault.sqlite` (SQLite 3, WAL mode; dates are UTC text `YYYY-MM-DD HH:MM:SS.SSS`).

| Table | Purpose |
|---|---|
| `folders` | `id`, `parent_id` → folders, `name` (1–120 chars; unique among siblings, case-insensitive), `created_at` |
| `prompts` | `id`, `title`, `body`, `folder_id` → folders (deleted folder ⇒ NULL), `created_at`, `updated_at`, `is_pinned` (0/1), `copy_count`, `last_copied_at` |
| `tags` | `id`, `name` (unique, case-insensitive) |
| `prompt_tags` | many-to-many link `(prompt_id, tag_id)`; removed automatically with the prompt or tag |
| `prompt_fts` | FTS5 full-text index over `title`, `body`, `tags` (kept in sync by database triggers) |
| `grdb_migrations` | schema version bookkeeping (`identifier`): `v1` (core schema), `v2` (pinned/usage columns). The name is kept for compatibility with earlier builds |

Pinning and copying don't change `updated_at` (they aren't edits) and don't re-index text.

### C. How search works

- Index: SQLite **FTS5**, tokenizer `unicode61` with accent folding (`remove_diacritics 2`), prefix indexes for 2- and 3-letter starts.
- Your text is split into letters/digits; each piece is quoted and made a **prefix** match (`"summ"*`), and pieces are **AND**-ed. Operators typed by the user can't change the query.
- Ranking: `bm25` with weights **title 10 · tags 4 · body 1**, then most recently updated.
- Combined with the sidebar selection (folder subtree, smart view, tag filter) in one query. Up to **1,000** results; smart views **25**.

### D. Markdown file format

```text
---                              ← first line must be exactly ---
title: "text"                    ← always double-quoted (\" \\ \n escapes)
folder: Work/Clients             ← path; "/" separates levels; quoted only if it contains anything but
                                   letters, digits, space . _ / + ( ) -
tags: [gpt, "a, b"]              ← flow list; each tag quoted only when needed
pinned: true                     ← written only when pinned
created: 2026-12-07T10:00:00Z    ← ISO-8601, UTC
updated: 2026-12-07T11:30:00Z
---                              ← closing fence (--- or ...)
                                 ← exactly one blank line
<prompt text, verbatim>          ← followed by exactly one newline
```

- Writing adds one blank separator line and one trailing newline; reading removes exactly one of each, so text round-trips **byte-for-byte**.
- Reading also accepts: CRLF line endings, a UTF-8 BOM, `'single quoted'` and plain values, dashed (`- a`) or comma-separated tags, `#` comments, unknown/nested keys (ignored), and dates as `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS`.
- File extensions: `.md`, `.markdown`, `.txt` (same parser). Encoding: UTF-8 (or UTF-16 with a byte-order mark).

### E. JSON bundle format

```json
{
  "format": "promptvault.bundle",
  "version": 1,
  "exportedAt": "2026-12-09T10:15:30Z",
  "folders": [["Work"], ["Work", "Clients"], ["Empty folder"]],
  "prompts": [
    {
      "title": "Summarize article",
      "body": "Summarize the following…",
      "folder": ["Work", "Clients"],
      "tags": ["gpt", "email"],
      "pinned": true,
      "createdAt": "2026-12-07T10:00:00Z",
      "updatedAt": "2026-12-07T11:30:00Z"
    }
  ]
}
```

`format` and `version` are required; a bundle with a higher `version` than the app understands is refused. Folder paths are arrays, so names containing `/` survive.

### F. Token estimate

For non-CJK text: `max(characters ÷ 4, words × 1.33)`; plus **1.5 per Chinese/Japanese character** (Han and Kana; each counts as its own word). The result is rounded up. Words are whitespace-separated runs; **Characters** counts user-perceived characters (an emoji is 1). Badges: **Large** ≥ 4,000, **Very large** ≥ 32,000 estimated tokens.

### G. Backups and restore internals

**Backup files.** `PromptVault-<yyyyMMdd'T'HHmmss'Z'>.sqlite` (UTC; ISO-8601 basic format, no colons) plus `<same name>.sqlite.sha256` containing `<hex digest>  <file name>`. "Before restore" snapshots are named `PromptVault-PreRestore-<stamp>.sqlite`. Each backup is a single, self-contained SQLite file (rollback-journal mode) created with SQLite's **Online Backup API** (128 pages per step) from a consistent snapshot. It's written as `*.partial`, checked with `PRAGMA integrity_check`, checksummed, then renamed into place.

**Check a backup by hand (Terminal):**

```bash
cd ~/Library/Application\ Support/PromptVault/Backups
shasum -a 256 PromptVault-20261209T101530Z.sqlite      # compare with the .sha256 file
sqlite3 PromptVault-20261209T101530Z.sqlite "PRAGMA integrity_check;"      # expect: ok
sqlite3 PromptVault-20261209T101530Z.sqlite "SELECT COUNT(*) FROM prompts;"
```

**Restore sequence** (the app does all of this): verify checksum (required) → integrity check → schema compatibility (every migration id in the backup must be known to this app; older is upgraded, newer is refused) → verified safety snapshot of the live database → copy the backup into the live database in **one transaction** using the Online Backup API run in reverse → apply any newer migrations → `quick_check` → notify the UI → audit entry. On failure after the copy, the safety snapshot is copied back.

**Manual recovery (only if the app can't start).** Quit the app, move `PromptVault.sqlite`, `PromptVault.sqlite-wal` and `PromptVault.sqlite-shm` out of the data folder, copy a backup in as `PromptVault.sqlite`, and relaunch. The app upgrades it if needed.

### H. Audit log format

Files: `Logs/audit.log` (active) and `Logs/archive/audit-<first>-<last>-<stamp>.log` (+ `.sha256`). One JSON object per line:

```json
{"hash":"…64 hex…","payload":"{\"id\":\"42\",\"title\":\"Summarize article\"}","prev":"…64 hex…","seq":317,"ts":"2026-12-09T10:15:30.123Z","type":"prompt.updated"}
```

- **Fingerprint:** `hash = SHA-256( prev | seq | ts | type | payload )` (UTF-8, `|`-separated, lowercase hex). The first entry's `prev` is `SHA-256("PromptVault.audit.genesis.v1")`.
- **Durability:** each entry is written and flushed to disk before the app continues. After a crash, a half-written final line is detected and removed on the next launch (and noted in the log).
- **Rotation:** at the chosen size the file is archived and the new file begins with a `chain.continuation` entry that records the archive's name and SHA-256; sequence numbers and the hash chain continue across files.
- **Keychain anchor:** the latest `(seq, hash)` is stored in the Keychain (service `PromptVault.audit`, account `chain-head`), written after the log line is safely on disk and never moved backwards.
- **Verification** walks every archive and the active file as one chain, checks sequence numbers, links, fingerprints, archive checksums and the Keychain anchor.

### I. Limits and defaults

| Item | Value |
|---|---|
| Prompt title | up to 200 characters (auto-title from text: 60) |
| Folder name | 1–120 characters, unique among siblings |
| Tags per prompt / tag length | 20 / 32 characters |
| Prompts listed at once | 1,000 |
| Most Used / Recently Used | 25 each |
| Backup retention | 3–21 days (default 14); newest always kept |
| "Before restore" snapshots kept | 5 |
| Backup schedule | at launch if > 24 h, hourly check, on wake |
| Audit log rotation | 1 / 3 / 5 / 10 / 20 MB (default 5) |
| Import: file size / files per import | 5 MB / 10,000 |
| Import: accepted | `.md`, `.markdown`, `.txt`, `.json` (Prompt Vault bundle) |
| Large / Very large prompt badge | ≈ 4,000 / ≈ 32,000 estimated tokens |

### J. Building from source (developers)

Open `PromptVault.xcodeproj` in **Xcode 15 or later** on macOS 14+; there are no packages to download. Run the unit tests with `cd Packages/PromptVaultCore && swift test` (or the *PromptVaultCore-Package* scheme in Xcode). `ARCHITECTURE.md` in the project describes the design in depth.

---

## 22. Glossary

| Term | Meaning |
|---|---|
| **Prompt** | A saved piece of text, with a title, optional folder and tags |
| **Folder** | A container for prompts; folders can nest |
| **Tag** | A label that can be attached to any prompts, across folders |
| **Smart view** | Pinned, Most Used, Recently Used (and All Prompts / Uncategorized): lists built from your data, not folders |
| **Token** | The unit AI models count text in; roughly ¾ of an English word |
| **Frontmatter / header** | The `---`-fenced `key: value` block at the top of a Markdown file |
| **JSON bundle** | One file holding a whole set of prompts plus their folders |
| **Backup** | A verified, dated copy of your whole library |
| **Safety snapshot** | The automatic "Before restore" backup taken just before a restore |
| **Checksum (SHA-256)** | A fingerprint of a file; if the file changes, the fingerprint no longer matches |
| **Audit log** | A chained, verifiable record of what happened in the app |
| **Keychain** | macOS's secure store; used here for the audit log's integrity marker |
| **WAL** | "Write-ahead log": SQLite's journal mode that lets backups run while you edit |

 <br>
 
 <hr>
 
 <small>*© 2026 Santak Das, Tara Design Studio. All rights reserved.*</small>

 <br>
 

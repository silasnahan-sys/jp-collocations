# なりきり on the phone: screenshots in, real captures out, Syncthing between vaults

Written 2026-12-07 in a cloud session. **Status: DECIDED, NOT BUILT.**
To be folded into DESIGN as the next section after §65 once the PC's work is
pushed.

Provenance: read against `origin/design/layers-core` (v1.5.0, Aug 28), the
Sep–Nov session transcripts, and the user's answers in this session. The live
code is **v1.39.0 on the user's PC, uncommitted** (DESIGN reaches §65 there).
Nothing below may be built on GitHub's v1.5.0. Implementation starts after the
push, and starts by re-reading §31–§65 for anything that supersedes a line
here.

---

## 1. The ask

> "while doing なりきり on my phone … collect notes from my captures and
> screenshots and reconciled transcripts far better than current … practice
> without getting distracted with note taking … I want actual captures, no
> summary or AI BS … then go on my Lenovo and iPad vaults using Syncthing …
> it needs to be heavily processed for a foolproof workflow."

The user's answers in this session:

- **What is captured during practice:** screenshots of YouTube, plus the
  reconciled transcript. The screenshots show **the actual subs and/or the
  テロップ**. The テロップ sometimes has better kanji 表記, but the subs are
  not a rephrase: the subs are the wording and the テロップ is the spelling
  authority. The two must be kept apart, never merged into one line.
- **Vaults:** separate vaults per device. Syncthing shares only some folders.
- **Reading the screenshot:** any method is acceptable, as long as the notes
  hold only real captures.
- **Standing rule:** "whatever gets closest to what I want without
  breaking." Make the decision; don't keep asking.

## 2. What changed since §25.5

§25.5 built 発話セッション for a **two-device** practice: video on the iPhone,
the plugin on the iPad mini beside Apple Notes, with 📍/🎤 taps in
FollowAlong. The practice is now **phone-only**. Any design that needs a
second screen, or needs Obsidian open during practice, is out.

The §25.1 law still governs, at its strictest. **Live phases emit marks.** On
the phone the mark is the gesture the user already makes: pause, then take a
screenshot. §25.3 and §25.7 already named the screenshot as the universal
mark. This section extends that doctrine to YouTube and adds the part that
never existed: getting those marks off the phone and into the vaults safely.

## 3. Failure ledger: what earlier work leaves broken for this workflow

| # | Failure | Where |
|---|---|---|
| F1 | なりきり assumes two devices; FollowAlong + 📍/🎤 need Obsidian on screen during practice | DESIGN §25.5, `FollowAlongView.ts` |
| F2 | Imported screenshots are stamped with **import** time, not capture time, so they cannot be placed on a timeline | `TrayView.ts` 📷 picker → `imageCard(path, Date.now())` |
| F3 | Marks, sessions and tray all live in the plugin blob, which is **read once at load and never re-read** (`data-manager.ts` contract). With Syncthing syncing it, whichever device saves last silently erases the others | `_inbox`, `_speakSessions`, `data-manager.ts` |
| F4 | How the plugin reaches the iPhone was asked on 2026-11-06 and never answered; the phone ran v1.32 while the desktop ran v1.38 | session "UI/UX redesign", wrap-up |
| F5 | GitHub is frozen at v1.5.0; 34 versions sit unpushed on one disk. This is the blind-parallel hazard from STATE-2026-08-26 §5, recurring at 30× the scale | repo vs PC |
| F6 | The only screenshot reader is podcast-only (`PLAYER_PROMPT`). Nothing reads a YouTube player, its CC subs or its テロップ | `player-shot.ts` |
| F7 | Marks stop in the tray (a plugin store), so a mark made on one device is invisible in another device's vault | `inbox.ts` |

## 4. The workflow

### 4.1 Live (iPhone, YouTube app)

Pause, then screenshot. **Nothing else.** No Obsidian, no typing, no rating.
なりきり already pauses at every turn, and a paused YouTube player shows its
scrub bar, so the time is on the screenshot for free. Portrait or landscape
both work; portrait also shows the title.

### 4.2 Transit (Syncthing, no Shortcuts)

The iPhone's Syncthing app sends the **Screenshots album** as a send-only
photo folder. Both current iOS clients can do this: Möbius Sync (≥1.27.9,
"Photo Folder", send-only only) and Synctrain (syncs photo albums directly).
This satisfies the Shortcuts ban; the iOS limit is only that the app must be
opened for the sync to run. On the Lenovo it lands in a receive-only folder
**outside every vault**. The album holds all screenshots, including private
ones, and only なりきり shots may enter a vault.

### 4.3 Harvest (Lenovo, plugin v1.39+, one command, idempotent)

`なりきり収穫` command, which also runs when the folder gains files:

1. **New files only.** A ledger keyed by content hash records what has been
   harvested (stored Lenovo-local in the plugin blob, single writer). Source
   images are never modified, moved or deleted.
2. **Capture time.** The PNG's embedded metadata first, then the file mtime.
   Which of these the Syncthing app preserves is a **probe** on the first real
   batch, pinned by a golden after that. Import time is never used (F2).
3. **Session = time cluster.** Reuse `sessionGroups` with its 30-minute gap.
   A session is written only once it is **closed**: its last shot is more than
   2 h old. Shots that arrive late write an addendum file, never an edit
   (§5 rule W2).
4. **Read each shot.** A YouTube variant of `PLAYER_PROMPT` on the same pinned
   vision client returns `{app, title?, elapsed?, duration?, subs[], telop[]}`,
   **verbatim, each as seen**. A shot with `app ≠ youtube` is skipped and stays
   outside the vault; the run log lists it by filename only.
5. **Which video.** Try these in order, and **never guess**:
   1. The read title against watch history for that day (`yt-history`,
      `filterByRange` around the capture time).
   2. `matchEpisodeNote` against existing transcript notes.
   3. Subs text against vault transcripts.
   4. Otherwise the session note carries a visible 「動画未特定」 line with a
      URL paste box.

   One resolved shot resolves its whole session, because one session is one
   video. If shots disagree, the session is split at the change point.
6. **Transcript.** Use the existing note, or fetch and freeze one
   (`transcript.ts`; yt-dlp is available on the desktop).
7. **Align.** `elapsed` gives the line index. With no time visible, the read
   subs are matched against lines in reading space (`local-matcher`), bounded
   by the neighbouring shots' times.
8. **Reconcile, in the user's sense.** Per shot, record the three texts side
   by side, each verbatim: transcript, subs as read, テロップ as read. Where
   the テロップ and the transcript agree in reading but differ in kanji,
   `diffCorrections` marks it as a **表記 candidate** (status `suggested`,
   into `ReconLibrary`). The subs' wording is never replaced.
9. **Write** the session note into the shared folder (§5).

### 4.4 The session note: raw material only

```markdown
---
source: youtube
video_id: abc123
title: 【ゆる言語学ラジオ】…
session: 2026-12-07 21:14–21:52
shots: 14
harvested_by: lenovo
---
# なりきり 2026-12-07 21:14 — 【ゆる言語学ラジオ】…

## 1 · 03:12  [▶ 03:12](https://youtu.be/abc123?t=192)
![[2026-12-07 2114/IMG_4410.png]]
> [!transcript] 03:05–03:20
> A: …直前の発話…
> **B: やっぱりそこでレバレッジが聞くんですよね**
> A: …次の発話…

> [!subs]- 字幕（読み取り）
> やっぱりそこでレバレッジが聞くんですよね

> [!telop]- テロップ（読み取り）
> レバレッジが効く

> [!hyoki]- 表記の差（候補）
> 聞く → 効く（どちらも「きく」）— テロップの表記。字幕の文言はそのまま
```

A 表記 candidate is only raised when both sides have **the same reading**.
A difference in wording, such as どっか vs どこか, is not a spelling
correction. It stays visible in the two callouts and nothing is inferred
from it.

The rules this follows:

- The **screenshot is the primary record** and is always embedded.
- Transcript lines are copied **verbatim from the frozen transcript**, with
  the shot's line in bold and ±2 turns of context.
- Everything the machine **read** sits in a folded callout labelled 読み取り.
  It is always next to the image it came from, so it can be checked by eye.
- **No summary, no gloss, no classification, no "key points".** Captures
  enter the catalog only when the hand ratifies them later through the
  existing 🏷️ path, on the iPad or the Lenovo.
- Images are **copied** into the session folder, so deleting a screenshot
  from Photos afterwards loses nothing.

## 5. Sync topology: the single-writer law

Syncthing loses data in exactly one way: two devices writing the same file.
So every file has exactly **one** writer.

| Folder | iPhone | Lenovo | iPad | Holds |
|---|---|---|---|---|
| **A** `iphone-screenshots` | Photo folder, **send-only** | **receive-only**, outside the vault, Trash-can versioning | — | raw shots (input only) |
| **B** `なりきり/` (same path inside each vault) | send-receive | send-receive (harvester writes here) | send-receive | session notes + copied images |
| **C** plugin build (optional, §6) | receive-only | **send-only** | receive-only | `main.js`, `manifest.json`, `styles.css` |
| `.obsidian/` | **never synced** | never synced | never synced | each device's plugin data stays local (F3) |

Rules for folder B:

- **W1.** The harvester only **creates** files. It never rewrites one, so a
  note annotated on the iPad cannot be clobbered by the Lenovo.
- **W2.** Late shots go into a new addendum file (`… 追補 HH-MM.md`), never
  into the existing note.
- **W3.** Annotations are written on one device at a time. This is the only
  way to cause a conflict, and it is the natural way people work anyway. If
  a `.sync-conflict` file does appear, the harvester's run log names it rather
  than ignoring it. This follows the sidecar precedent, which also lists them.

## 6. The unanswered install question (F4)

Folder C answers it. The Lenovo's build output is shared send-only into
`.obsidian/plugins/jp-collocations/` on the iPhone and the iPad, with ignore
patterns `/data.json`, `/data.json.bak`, `/part_*`. The phone then stops
lagging the desk by six versions, and plugin data is never touched.

**Probe first:** the iOS folder picker may hide `.obsidian`. If it does,
folder C stays manual. It is not on the capture path, so nothing breaks
either way.

## 7. Build plan (after the push), with goldens

- `src/notes/narikiri-shots.ts` (PURE): the YouTube prompt, the verbatim parse
  (subs and telop as separate arrays), the capture-time extraction, session
  closing and addendum decisions, the video-resolution order, alignment, and
  note rendering.
- `src/notes/harvest-ledger.ts` (PURE): the content-hash ledger and the W1/W2
  decisions.
- `main.ts` wiring: the command, a folder watcher on A, and settings for
  folder paths A and B. No secrets are added; the vision key is the existing
  `ocrApiKey`.
- `golden/narikiri-shots.mjs`, registered in `all.mjs`.
- **Probes on the first real batch** (3–5 shots: paused, portrait and
  landscape, one with CC and one with テロップ), each locked into a fixture
  afterwards: filename and time metadata from the Syncthing app, player
  chrome layout, and whether the subs and the テロップ can be told apart.

## 8. Explicitly NOT

- No Obsidian on the phone during practice.
- No iOS Shortcuts anywhere.
- No syncing of `.obsidian` or of any plugin blob.
- No AI-written text in a note: the vision model **transcribes** what the
  screenshot shows and nothing more, and its output is labelled 読み取り.
- No merged "best" line: the subs, the テロップ and the transcript stay three
  separate records.
- The tool never deletes from Photos or from folder A.

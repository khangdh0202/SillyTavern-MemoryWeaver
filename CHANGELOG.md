# Changelog — Memory Weaver

> **English** · [Tiếng Việt](CHANGELOG.vi.md)

All notable changes to this project. Versions match `manifest.json`.

## [0.10.1] — 2026-12-27

- **Memories use the name you actually play as.** Your messages were always listed under the current persona, even when they carry another name: a Storyline session played as a card, `/send name=...`, or a persona changed in the middle of a chat. The memory pass now reads the name on each message, so facts about you are no longer filed under the wrong person. A message without a name still falls back to the persona.

## [0.10.0] — 2026-12-04

- **Settings tab in the dashboard**: the settings are now inside the dashboard too.
- **Simple / Advanced mode**: Simple hides the expert controls; nothing is switched off.
- **Health dot** on the Memory button.
- Interface polish shared with the other extensions of the suite.

## [0.9.3] — 2026-12-03

- **Replies cut off by the token limit are handled.** Reasoning models count their thinking inside the reply limit, so the memory reply could be cut in half. Every pass now gets a 16384-token reply budget (only tokens actually produced are billed); a reply that is still cut off is reported as such and retried at once with half the messages.
- The cleanup pass works in batches of at most 40 memories, so it no longer fails on long lists.
- Common model mistakes no longer throw away a whole pass: unescaped quotes and line breaks are repaired, and an edit to a memory that does not exist is skipped.
- Health warns when no API is connected, with an **Open API Connections** button.
- The dashboard shows your persona name instead of "USER".

## [0.9.2] — 2026-10-31

**Bilingual UI**

- Bilingual UI: English (default) or Tiếng Việt, plus Auto (follow SillyTavern). New **Language** setting at the top of the settings drawer; switching applies immediately. Prompts sent to the AI are not translated.

## [0.9.1]

**Audit fixes**

- Run undo is all-or-nothing: a whole burst (all chunks of one run) is undone together, diffs are kept for the newest 3 bursts, too-large runs are marked not undoable, and undo is refused across a memory wipe.
- The "Super Smart" preset restore asks before shrinking *max memories* below the current store size.
- Auto consolidation keeps a persisted counter and rotates through memory groups.
- Chapters: limited automatic retries per range, same-chat guard, chapters made stale by edits/deletions are flagged with **Rewrite this chapter**; at the 60-chapter cap the two oldest are merged instead of stopping.
- Retention: keeps the longer of two duplicates, never evicts both copies, stricter transient rule, ~5× faster near-duplicate scan; the scene tier is no longer starved by pins/foundation.
- UI: correct unprocessed-message snippets for NFD/Hangul text, a diagnostic hint when injection is off, word-based name-merge suggestions, IME Enter guard, mobile menu, light-theme colors.
- The generate interceptor skips the recall wait when injection is off.

## [0.9.0]

**Smarter memory**

- **Story chapters**: roughly every 100 memorized messages the AI writes a chapter summary; the "story so far" rides the main prompt and the optimizer prompt. New **Story** tab to edit / lock / delete / regenerate.
- **AI consolidation** (**AI merge & clean up memories**): merges paraphrases, supersedes stale facts, drops trivia, normalizes names — never adds, never touches locked/pinned entries; optional automatic cadence.
- **Per-run diffs + undo**: the Health tab shows what each recent run added/changed/deleted, with **Undo this pass**.
- **Same-turn vector recall**: before the AI replies, a bounded generate interceptor waits (default up to 1.5 s) for recall on the newest message.
- Retention v2 (duplicates and transient lines go first, foundation facts protected, importance-inflation dampening); the optimizer sees more existing memories (default 150, configurable up to 300).
- One-click **Turn on Super Smart mode** preset with **Restore previous settings**.

## [0.8.0]

**"Why did the AI forget?"**

- A diagnostic search in the **In prompt** tab explains, per matching memory, whether it is injected, cut by budget, filtered out or not relevant this turn (with one-click fixes), and finds facts still sitting in unprocessed messages.
- **Pin to prompt** (always injected, own quota) is now separate from **Lock** (only protects against AI edits/eviction).
- Recall packing fix (no more ~30% wasted budget); near-duplicate cleanup with one-click merge; entity rename/merge; jump to the source message; **Remember everything** drains a long backlog; per-run token estimates; default input budget 6000 → 12000.
- The send-form button shows amber **review** after history edits instead of red **error**.
- Fixes: the max-memories field evicting on a keystroke, review losing earlier dirty ranges, acknowledge marking unread messages as covered, lossy export/import, schedule undo clobbering newer changes, stale vector results for a new message.

## [0.7.0]

**Dashboard overhaul**

- Tabbed dashboard where the list comes first, a single scroll container and sticky tabs; the **In prompt** tab shows the exact `[Chat Memories]` block the AI sees next turn, plus an **AI sees this** mark on each row.
- Actionable alerts (retry, review edited history, skip an oversized message), 10-run history, accent-insensitive search, filter chips, bulk lock/importance/delete, a stateful send-form button, a slimmer settings drawer (memory list / export / import moved into the dashboard).
- Fixes: fresh chats stuck on "legacy unverified", long messages truncated at 1500 chars while counted as covered (removed in v0.6.5 — messages are never truncated now), one-message batches once the store passed ~100 entries, the rescan moving the cursor backwards or running concurrently, NFC/NFD Vietnamese text breaking dedupe, locked entries that could not be deleted, schedule rows lost on postpone or a lowered cap, the greeting being re-counted on every reopen.

## [0.6.0]

**Control & polish**

- Lock entries against AI edits and eviction; one-level undo for destructive actions; skip oversized messages; an execution line (model + duration + token estimates); markdown export/import; recall inspector + `/memories action=recall`; opt-in schedule auto-ops (OFF by default); vector indexes purged when their chat is deleted; importance rubric + recent floor.

## [0.5.0]

**Hardened core**

- A single mutation boundary guards every write against chat switches, mid-flight edits and clears; the optimizer reads the backlog in order (≤ 60 counted messages per chunk, ≤ 2 chunks per run by default, bounded by an estimated input budget); every patch is structurally validated and rejected atomically on conflicts; source edits below the coverage cursor mark coverage *needs review*; a corrupted chat state is never overwritten (a bounded copy is kept in `memoryWeaverState_recovery`).

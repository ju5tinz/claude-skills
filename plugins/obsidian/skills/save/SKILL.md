---
name: save
description: Save the current conversation to the user's Obsidian vault as a session note, and fold what was learned into linked topic notes. Use when the user asks to save, record, archive or log this conversation or its conclusions to Obsidian, their vault, or their notes, or accepts an offer to do so.
argument-hint: "[anything to emphasise or leave out]"
allowed-tools: Read, Grep, Glob, Write, Edit
---

# Save this conversation to the Obsidian vault

The vault is at `~/Obsidian/ClaudeVault`. It serves two purposes: a knowledge base the user reads in Obsidian, and a memory that later Claude sessions consult through the `obsidian:recall` skill. Write every note for a reader who was not in this conversation and has only the note.

- `Sessions/` holds one note per conversation: what happened and why.
- `Topics/` holds one note per tool, concept or project: what is known now. Topic notes are rewritten as knowledge grows, and link back to the sessions they came from.

This session's ID is `${CLAUDE_SESSION_ID}`.

The user's extra instructions for this save, if any: $ARGUMENTS

## Step 1: Find or create the session note

Grep `Sessions/` for `session_id: ${CLAUDE_SESSION_ID}`.

- If a note has it, this conversation was saved before. Read that note and rewrite it to cover the whole conversation as it now stands. Keep its file name, so links to it keep working.
- If none does, create `Sessions/<YYYY-MM-DD> <Title>.md` using today's date.

If the session ID above was not filled in (it still reads as a `${...}` placeholder), match on today's date and the project instead, and leave `session_id` empty.

The title is three to seven words naming the subject, not the activity: "Obsidian history skill design", not "Discussion about skills". Obsidian file names cannot contain `* " \ / < > : | ? # ^ [ ]`.

## Step 2: Write the session note

```markdown
---
type: session
date: 2026-11-30
project: obsidian-skill
source: claude-code
session_id: bd2f9237-0133-4f11-aea8-9c377ed5eb34
topics: ["[[Obsidian]]", "[[Claude Code skills]]"]
---
# Obsidian history skill design

## Goal
What the user set out to do, in one or two sentences.

## Summary
What happened and where things ended up. A short paragraph or two.

## Decisions
- **The decision.** The reason for it, and what was rejected if that matters.

## Open questions
- Anything unresolved, or a next step that was named but not done.
```

- `project` is the name of the working directory. `source` is always `claude-code`.
- `topics` lists the topic notes from step 3 as quoted wikilinks. Fill it in after choosing them.
- Record the reason for each decision. The reason is what a future reader cannot reconstruct.
- State outcomes as they actually were. If something was left broken, untested or abandoned, say so.
- Leave out the play-by-play: which files were read, which commands ran, dead ends that taught nothing. Keep a dead end only when knowing about it would save someone from repeating it.
- Omit a section that would be empty.

## Step 3: Choose the topics

Pick the subjects this conversation produced durable knowledge about. Most conversations have one to four. Some have none, and then the session note alone is the right result.

A topic is a tool, a concept, or a project: "Obsidian", "Claude Code hooks", "obsidian-skill project". The test is whether a different conversation next month could plausibly add to the same note. A narrow detail ("Obsidian property syntax") belongs inside the broader topic's note, not in its own.

Knowledge is durable if it would still be useful after this task is finished: how something works, a constraint that was discovered, a decision that stands, a preference of the user's. The state of today's work is not; that belongs in the session note.

## Step 4: Create or update each topic note

Duplicates are the main way this vault degrades, so search before creating. For each topic:

1. Glob `Topics/*.md` and compare names. Grep the `aliases:` lines for the name and its variants (abbreviation, plural, older name).
2. If a note covers the same subject under any name, update that note. Add the new name to its `aliases` if it differs.
3. Only if nothing matches, create `Topics/<Name>.md`.

```markdown
---
type: topic
aliases: [obsidian vault]
updated: 2026-11-30
---
# Obsidian

## Summary
Two or three sentences saying what this is and the most important things known about it. Recall reads this first and often reads nothing else.

## Details
The knowledge itself, organised by sub-subject under `###` headings once it outgrows a few paragraphs.

## Sources
- [[2026-11-30 Obsidian history skill design]]

## My notes
```

When updating an existing topic note:

- Read the whole note first.
- Rewrite Summary and Details so they read as one coherent account of what is known now. Merge the new knowledge into the place it belongs; do not append a dated section per session.
- Keep existing knowledge unless this conversation showed it to be wrong or out of date. When you replace something, the note should state the current fact; the history lives in the session notes.
- Add this session to Sources if it is not already listed, newest first, and set `updated` to today.
- Never change anything from the `## My notes` heading to the end of the file. That section belongs to the user. Use Edit on the parts above it; if you must rewrite the file, copy that section back exactly.
- If the user's text in My notes contradicts what you are about to write in Details, leave both and mention the conflict in your report.

When writing Details, link other topics with `[[Name]]` the first time each is mentioned, where a note for it exists or is being created in this save.

## Step 5: Report

Tell the user what was written, as a short list: the session note, then each topic note marked created or updated, with one line on what changed in the updated ones. Mention any conflict with their My notes sections, and anything you chose to leave out that they might have expected.

## Rules that apply throughout

- Never write secrets into the vault: API keys, tokens, passwords, private keys, connection strings. Describe them ("the staging API key") instead, even when the value appeared in the conversation.
- Write file paths, commands and error messages exactly as they were, in code formatting. These are what people search for later.
- Only write inside `~/Obsidian/ClaudeVault`.

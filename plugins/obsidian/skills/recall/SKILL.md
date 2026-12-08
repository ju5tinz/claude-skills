---
name: recall
description: Look up past Claude conversations and accumulated knowledge in the user's Obsidian vault. Use only when the user asks to recall, look up, or check what was previously saved, discussed or decided (e.g. "what did we decide about X", "check my vault for Y", "recall last week's sessions"). Do not run it unprompted.
argument-hint: "[topic, project, or date range]"
allowed-tools: Read, Grep, Glob
---

# Recall from the Obsidian vault

The vault is at `~/Obsidian/ClaudeVault`. It is written by the `obsidian:save` skill and has two kinds of note:

- `Topics/<Name>.md`: durable knowledge about one tool, concept or project. Frontmatter has `type: topic`, `aliases`, `updated`. Sections: Summary, Details, Sources, My notes.
- `Sessions/<YYYY-MM-DD> <Title>.md`: the record of one conversation. Frontmatter has `type: session`, `date`, `project`, `source`, `session_id`, `topics`. Sections: Goal, Summary, Decisions, Open questions.

Topic notes say what is known now. Session notes say what happened and why. A topic's Sources section links to the sessions it was built from.

The request is: $ARGUMENTS

If that is empty, take the subject from the user's latest message. If there is no subject at all, ask what they want to look up.

## How to search

Work from cheap to expensive, and stop as soon as you can answer.

1. **Topics by name.** Glob `Topics/*.md` and match the subject against file names, then grep the `aliases:` lines. Try obvious variants (singular and plural, abbreviation and full name).
2. **Sessions by property.** For a project, grep `^project:` in `Sessions/`. For a date or date range, glob on the file name prefix (`Sessions/2026-11-*.md`). For a subject, grep the `topics:` lines.
3. **Full text.** Only if the first two found nothing relevant, grep the whole vault for the subject and for two or three related terms.

## How to read

- Read a topic note's Summary first. Read its Details only if the Summary doesn't answer the question.
- Follow a Sources link into a session note when the user wants the reasoning behind something, the history, or a decision's date. Otherwise leave session notes unopened.
- The "My notes" section of a topic is the user's own writing. Where it disagrees with Details, trust it over Details and say that the two differ.
- If more than about five notes match, read the most recent or most specific ones and list the rest by name.

## How to answer

- Answer the question directly, then name the notes you used as wikilinks, e.g. `[[Obsidian]]` and `[[2026-11-30 Obsidian history skill design]]`.
- Give the date of anything that could have gone stale: a decision, a version, a state of work in progress. The vault records what was true when it was written.
- If the vault has nothing on the subject, say so plainly. Do not fill the gap from general knowledge as if it had been recalled.
- This skill only reads. If the user wants a note corrected, change it only when they ask, and never touch the text under a topic's "My notes" heading.

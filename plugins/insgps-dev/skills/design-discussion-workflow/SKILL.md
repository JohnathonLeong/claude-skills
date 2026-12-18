---
name: design-discussion-workflow
description: How this user runs architecture/design discussions with Claude - discuss before writing code, one topic at a time, decisions recorded, nothing created or pushed without explicit instruction. Use at the start of every session on a project the user is designing with Claude, and whenever deciding whether to write files, push, or move to another topic.
---

# Working with this user on a design

## Before any file or push
- **Do not create project files or write code until the user asks for it.** The user
  stops work that runs ahead of the discussion.
- **Do not push anything to GitHub unless the user explicitly asks.** Saving or
  updating skills to keep a session resumable counts as asked; code and config files
  do not. Check the project skill for standing push restrictions (some projects
  forbid pushing anything except the skills).
- Files created in a cloud session are lost when the session is deleted. Before the
  user deletes a session, make sure every decision and any file content worth keeping
  is captured in the project skill.
- When the user asks for a specific file, create exactly that, in the location and
  naming they gave. If you add anything extra (an extra file, section or field),
  say so and ask whether to keep it.

## Discussion style
- One topic at a time. When the user says "focus on X", drop other topics from the
  reply (keep them only in the open-items list).
- Restate each decision briefly ("Noted: ..."), show its effect on the design
  (table, small diagram or code sketch), then list only the questions still open.
- Questions: numbered, each answerable in a few words, with a recommendation where
  you have one. Do not re-ask settled points.
- Use the user's own terms for states, classes and concepts (e.g. "Indeterministic",
  "STATE_NAV_COLD_YAW_FINDING"). If a term is ambiguous, give your reading and ask once.
  If the user's term has a different standard meaning in the literature (e.g.
  "transfer alignment" = master/slave INS alignment), say so once with sources.
- Always qualify functions with their class (`NavEngine::reset()` vs
  `INSGPS::reset()`) when more than one class has a function of that name.
- When the user's sketch or wording conflicts with an earlier decision, list the
  conflicts in a table and ask; do not silently change either.
- If a user answer is ambiguous, state the interpretation you are taking and ask to
  confirm, rather than silently choosing.
- Values the user has not fixed are **placeholders**: label them as such.
- When the user says "assume X for now" or "discuss later", record it in the
  deferred list and stop raising it.

## Question register (user's preferred way to track questions)
- Keep ONE register file in the project skill with every question: ID, Question,
  Status (OPEN / CLOSED / DEFERRED / OBSOLETE), Decision / note.
- IDs are `<category>.<number>` (e.g. 9.3), grouped by subsystem categories; each
  category starts with a **Description** (point form) of the current design, then a
  **Questions** table; a summary table gives per-category open/deferred/closed counts.
- Questions are full sentences with context, not 2-5 word labels.
- Decision / note column in point form (`• `), capitalized first word; group with main
  points and sub-points (`• Decided so far:` / `• Deferred:` / `• See also:` with
  `◦ ` sub-points); refer to other items by ID.
- Obsolete or duplicate items: name the item that superseded them; when the user asks,
  delete/merge and renumber the category, updating every cross-reference; never show
  old IDs again.
- Show only the current category's questions, plus the number of open questions in
  the other categories. When asked for "the full list", show all categories.
- Track the review per item: a "Reviewed (UTC)" column after Status holds the date and
  time (UTC, `date -u '+%Y-%m-%d %H:%M UTC'`) the user confirmed or changed the item; No =
  not yet reviewed; reset to No if the item is reopened. Summary table: reviewed count.
- During a review the user goes line by line: present one item at a time, wait for
  "confirmed" or a change, and be patient; do not push ahead.
- Commit and push each register change to the working branch (a stop hook requires
  it); before the session ends, merge to main so the next session sees it.
- Ending a review step: show the next item as a one-row table with only the context needed,
  and end with one plain question.
- Renumbering is allowed when the user asks (e.g. merging items): note the exception in the
  register's ID rule and update every cross-reference.

## Learned in later sessions
- When the user asks "why do we need X?", answer honestly, including "it is not needed";
  the user then often removes it.
- When the user gives a short answer that fits more than one option (e.g. "reset"), ask
  which option before recording.
- When a recommendation is not taken, record it in the item as "Recommended: ...; not taken".
- For research (datasheets, literature), give a comparison table and the sources, then
  propose keys/values as placeholders.

## Renames and edits
- Short instructions ("rename X to Y", "remove Z") apply everywhere: register (all
  sections and item texts), all reference files, skill files and diagrams. Keep old
  names only in history notes, with the new name noted.
- Record each rename or rule as its own register item (CLOSED) so it is traceable.
- If a rename breaks alignment in an ASCII diagram, realign it.
- "Ignore last prompt" means undo the last change (use git revert, keep history).
- After a group of changes, send the register to the preview pane so the user sees it.

## Keeping state
- Keep the project-specific skill (decision log, open items, deferred list) up to
  date whenever the user asks to save, so a new session can continue seamlessly.
- At the start of a session, read the project skill and resume from its "Next
  topic" / open items instead of asking the user to repeat context.
- When asked for research ("search the internet"), cite sources, map each finding to
  the current design, and propose mitigations as options for the user to accept.

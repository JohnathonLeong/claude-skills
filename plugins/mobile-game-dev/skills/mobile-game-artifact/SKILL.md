---
name: mobile-game-artifact
description: Build, test and publish a phone-first HTML game (or other single-page app) as a claude.ai artifact, with a phone-frame preview, a reserved ad-banner strip, Playwright checks, and a GitHub repo kept in step. Use when making or changing a mobile web game or puzzle app that is published as an artifact, especially for Android phones.
---

# Phone-first game as a claude.ai artifact

A generic workflow for a single-file HTML game that the user tests in the claude.ai side panel and later ships on Android phones. Game-specific skills (such as `electronics-tutor`) build on this one.

## Standing user preferences

- **Give the artifact link after every update**, in every reply that publishes. The link stays the same between versions, so remind the user to reload the panel.
- Keep replies short: what changed, how it was checked, and the link.
- Ask before big redesigns or new content batches. Plan first if the user says "do not proceed yet".
- Make only original games. No recreations of existing titles.
- **Keep a "To discuss further" list** of undecided questions and put-off ideas (see the section of that name below).

## Layout rules

- **Reference phone:** Samsung Galaxy S25 Ultra, **412 × 915 CSS px**, portrait.
- **App shell:** a flex column of header, content (takes the leftover space) and a dark control deck at the bottom. Make tap targets at least 44 px, and use `100dvh` with `env(safe-area-inset-bottom)`.
- **Ad strip:** reserve a fixed bottom strip, `--ad: 60px` plus the safe-area inset, holding `<div id="ad-slot">` sized for a 320 × 50 banner. Nothing in the game may draw over it, and sheets and pop-ups stop above it. Real Google ads can't load inside an artifact because of its CSP, so this is a placeholder only. Real ads come from AdMob in an Android WebView wrapper, or AdSense when the page is self-hosted.
- **Phone-frame preview** for testing in the side panel or on a desktop:
  - `@media (min-width:460px)` turns the app into a `.phone` box of exactly 412 × 915, centred with `transform: translate(-50%,-50%) scale(var(--k))`.
  - JS sets `--k = min(1, (innerWidth-24)/412, (innerHeight-60)/915)` and updates it on resize.
  - Show a caption under it such as "Phone preview · Galaxy S25 Ultra · 412 × 915 at 80%".
  - Put the ad strip inside the frame, absolutely positioned at its bottom, so the preview matches the phone exactly.
- **Screen flow:** a title screen ("Tap to start"), then a home screen with an overall progress bar and chapter cards, then the game. Tapping the header title returns to the home screen.
- **Horizontal trays:** add ‹ › scroll buttons that disable at the ends, map the mouse wheel to sideways scrolling, and use scroll-snap.
- **Drag and drop with pointer events:**
  - A ghost element follows the pointer and the drop target highlights.
  - A drag starts only after moving about 8 px, so taps still work.
  - On touch, trays use `touch-action: pan-x`, so a sideways swipe scrolls and an upward drag picks an item up.
  - Dropping on an occupied target swaps the two items, or sends the old item back when it came from the tray.
- **Questions:** tapping an option only selects it. A **Submit** button checks the answer and only then reveals the result.

## Editing safely

- Keep the game as one `index.html` with no build step and no external scripts, because the artifact CSP blocks them. Google Fonts via fonts.gstatic.com is fine.
- Make multi-line or exact edits with the Edit tool, or with a Python script saved by Write and then run with `python3 file.py`. Assert that each `old` string occurs exactly once. Avoid long heredocs inside Bash: the safety checker can misread them and refuse the command.
- Expose a test hook such as `window.CB = {LEVELS, evaluate, ...}` so scripts can drive the game logic directly.

## Verifying with Playwright

Chromium and Playwright are pre-installed: `require('playwright')`, `chromium.launch()`.

1. **Load with no errors:** collect `pageerror` events and expect `[]`.
2. **Phone run:** at 412 × 915, play the changed flow by clicking real elements. Check state through the DOM, then take a screenshot (deviceScaleFactor 1) and look at it.
3. **Panel run:** at about 600 × 780, the side-panel size, check that the phone frame scales and that taps still land on the right element.
4. **Content checks:** brute-force every level's solution space, and test every screen for overlapping text using `getBBox()` intersections on SVG text.
5. **Long scripts:** wrap them in `timeout 600`. A command still running after 2 minutes moves to the background; wait for its notification, and don't start a second copy.

## Publishing

1. **First publish of a session:** call `mcp__claude-artifacts__guide` with topic `pages` once.
2. **Publish** with `mcp__claude-artifacts__publish_files`, using `files=[{as:'index.html', path:<abs path>}]`, the artifact `slug`, the last `base_version`, and a short `label`. Pass `title` only when renaming.
3. **Keep the returned `version`:** it is the next `base_version`.
4. **Commit and push to the GitHub repo** too, so the repo and the artifact stay in step:
   - Commit messages end with the session's attribution lines.
   - Push to `main` unless the user asks for branches. This is the user's own solo repo, created for this game.
5. **Reply** with the change summary and the artifact link.

## Creating a GitHub repo for the user

`gh` may report an invalid token, but `api.github.com` calls through the session proxy are authenticated.

1. **Create the repo:** `curl -s -X POST https://api.github.com/user/repos -H "Accept: application/vnd.github+json" -H "Content-Type: application/json" -d '{"name":"Name-With-Dashes","private":true}'`. Spaces in the name become dashes. Default to private and tell the user.
2. **Attach it:** call `add_repo` with access `push`, clone it into `/home/user/<repo>`, then call `register_repo_root`.
3. **Enable this plugin in the new repo**, so every future session on it loads these skills. Add `.claude/settings.json`:
   ```json
   {
     "extraKnownMarketplaces": {
       "jl-skills": { "source": { "source": "github", "repo": "JohnathonLeong/claude-skills" } }
     },
     "enabledPlugins": { "mobile-game-dev@jl-skills": true }
   }
   ```
4. **Add a game-specific skill** at `.claude/skills/<game-name>/SKILL.md`. It should hold the artifact slug and link, the repo, the game's own rules, its content plan, a code map and its check tools. It should name this skill (`mobile-game-dev:mobile-game-artifact`) as its base, and end with an empty **To discuss further** table (#, Topic, Context, Raised). See `JohnathonLeong/Electronics-Sim-Tutor` for an example.
5. **First push:** add the files and a short README, then `git checkout -b main && git commit && git push -u origin main`.

## To discuss further

**Every game's skill keeps its own "To discuss further" section,** as a table with the columns #, Topic, Context and Raised (date). The list carries open questions from one session to the next, because chat history doesn't carry over.
- **Add an item** whenever the user leaves a question unanswered, or an idea is offered and put off.
- **Mention items** to the user when they're relevant to the current task. At the start of a session, mention the list if the user asks what's next.
- **Remove an item** once it's decided or done, and record the outcome where it belongs in the skill.
- **Commit** list changes with the session's other work, so they're never lost when the session ends.
- **Where items go:** items about one game go in that game's skill. Items about the framework or all games go in the list below, in this skill, committed to `JohnathonLeong/claude-skills`.

### Framework items

| # | Topic | Context | Raised |
|---|---|---|---|
| 1 | Template repo for new games | A GitHub template repo with `.claude/settings.json`, a README and a game-skill outline would let a new game start ready-made. The setup script already installs this plugin in every session, so a template is optional. Not decided. | 2026-12-15 |
| 2 | Starter game shell | The phone shell (title screen, home screen with progress bars, phone-frame preview, ad strip, tray, drag and drop, Submit flow) could be pulled out of Electronics Tutor into a reusable starter `index.html` in this plugin. Not decided. | 2026-12-15 |

## Improving this skill

This skill lives in the `JohnathonLeong/claude-skills` marketplace repo, under `plugins/mobile-game-dev/`. When a lesson from one game applies to all games, edit it there, bump `version` in `plugin.json`, and push. Game repos pick up the new version through `claude plugin update`, or the next time a session installs the plugin.

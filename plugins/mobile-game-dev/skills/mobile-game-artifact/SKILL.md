---
name: mobile-game-artifact
description: Build, test and publish a phone-first HTML game (or other single-page app) as a claude.ai artifact, with a phone-frame preview, a reserved ad-banner strip, Playwright checks, and a GitHub repo kept in step. Use when making or changing a mobile web game or puzzle app that is published as an artifact, especially for Android phones and tablets.
---

# Phone-first game as a claude.ai artifact

A generic workflow for a single-file HTML game that the user tests in the claude.ai side panel and later ships on Android phones. Game-specific skills (such as `electronics-tutor`) build on this one.

## Standing user preferences

- **Give the artifact link after every update**, in every reply that publishes. The link stays the same between versions, so remind the user to reload the panel.
- Keep replies short: what changed, how it was checked, and the link.
- Ask before big redesigns or new content batches. Plan first if the user says "do not proceed yet".
- Make only original games. No recreations of existing titles.
- **Keep a "To discuss further" list** of undecided questions and put-off ideas (see the section of that name below).
- **Version every project** (see Versioning below). Tell the user the version and what changed whenever it moves.

## Versioning

Every project (each game, and this plugin) carries a release version. The user asked for this for all current and future projects.

**Version name: MAJOR.MINOR.PATCH**, starting at **1.0.0** for the first release to players (a store upload, or the first share outside the user).
- **MINOR** (1.0.0 → 1.1.0): new content or features, such as new levels or chapters, a new mechanic, or a change to ads.
- **PATCH** (1.1.0 → 1.1.1): fixes only, such as a level bug, a typo or a layout problem.
- **MAJOR** (1.x → 2.0.0): a milestone or redesign, such as the planned content being complete or a new look. Agree it with the user.

**Where it lives**
- **One place:** `const VERSION = 'x.y.z';` at the top of the game's script in `index.html`. Show it on the title screen (small text, for example "Version 1.0.0") and expose it on the test hook (`window.CB.VERSION`).
- **Android:** `app/build.gradle` reads `versionName` from that constant (a regex over `../index.html`), so it can't drift.
- **History:** `CHANGELOG.md` in the repo root. Add each change under "Unreleased" as it's made; when a version is cut, rename that heading to `## x.y.z (date)` (plus `· Android versionCode N` for a store build). Keep each entry's opening lines under 500 characters so they paste into Play's "What's new".
- **Git:** tag the release commit `vX.Y.Z` and push the tag (`git push origin vX.Y.Z`). The tag is what lets a later session restore that exact release (`git checkout vX.Y.Z`); builds such as `.aab` files are never committed and can always be rebuilt from it. In claude.ai cloud sessions the git proxy refuses tag pushes and the GitHub API refuses ref writes, so there give the user the commit and ask them to create the tag on GitHub (Releases → Draft a new release → new tag `vX.Y.Z` on that commit), pasting the CHANGELOG entry as the notes. Give them the exact steps: Releases → Draft a new release → Choose a tag → type `vX.Y.Z` → "Create new tag on publish" → Target (branch, or Recent commits for an exact commit) → title and notes → Publish.
- **Artifact:** start the publish `label` with the version when one is cut, for example `v1.1.0 chapters 13–14`.
- **The game's skill** records the current release (version, versionCode, tag) in its own Versioning section.

**When it moves**
- **Cut a version** whenever a build goes to players: every store upload, and whenever the user asks for a release. Several changes between releases share one bump, choosing the largest kind among them.
- **Artifact-only work in progress** doesn't need a new version; it collects under "Unreleased".
- **Android versionCode** (an integer, separate from the name): +1 for every bundle meant for upload, because Play refuses a code it has seen, even from an upload that was never released. A bundle that was never uploaded doesn't use up a code: rebuild with the same code instead.
- Before the first upload, the first release is 1.0.0 / versionCode 1, whatever earlier test builds were labelled.

**This plugin:** bump `version` in `plugin.json` by the same rules whenever a skill changes.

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
- **Tablets (Android app):** keep the phone layout and scale it up, rather than designing a second layout. Lock the app to portrait. In the Android build only, the assets script adds a viewport script to `<head>`: when the WebView is 560 dp wide or more (7" and 10" tablets), it sets `<meta name="viewport" content="width=w, initial-scale=k, minimum-scale=k, maximum-scale=k, user-scalable=no">`, where w keeps the page about 760 CSS px tall (never under 412) and k = WebView width / w. It recomputes on resize (split screen), working out the WebView width as `innerWidth * k`. Raise the shell's column cap (for example `max-width:560px`) so the layout fills that width. The WebView needs `setUseWideViewPort(true)`, `setLoadWithOverviewMode(false)` and `setSupportZoom(false)`, or it ignores the tag. Phones keep `width=device-width`. On the web, wide windows keep the phone-frame preview. Electronics Tutor's `tools/android-assets.js` is the working example.
- **Questions:** tapping an option only selects it. A **Submit** button checks the answer and only then reveals the result.

## Editing safely

- Keep the game as one `index.html` with no build step and no external scripts, because the artifact CSP blocks them. Google Fonts via fonts.gstatic.com is fine.
- Make multi-line or exact edits with the Edit tool, or with a Python script saved by Write and then run with `python3 file.py`. Assert that each `old` string occurs exactly once. Avoid long heredocs inside Bash: the safety checker can misread them and refuse the command.
- Expose a test hook such as `window.CB = {LEVELS, evaluate, ...}` so scripts can drive the game logic directly.
- **Keep level titles unique** across the whole game. Scripts find levels by title, and an edit aimed at one level can silently land on another with the same name.
- **Secrets:** never print, `cat` or grep a password or any other secret into the conversation. Hand secret files to the user with SendUserFile instead.
- **Deleting files:** use full absolute paths in `rm`, never `cd dir && rm *`; the safety checker refuses the second form.

## Verifying with Playwright

Chromium and Playwright are pre-installed: `require('playwright')`, `chromium.launch()`.

1. **Load with no errors:** collect `pageerror` events and expect `[]`.
2. **Phone run:** at 412 × 915, play the changed flow by clicking real elements. Check state through the DOM, then take a screenshot (deviceScaleFactor 1) and look at it.
3. **Panel run:** at about 600 × 780, the side-panel size, check that the phone frame scales and that taps still land on the right element.
3a. **Tablet run (Android assets page):** open the assets copy of the page with Playwright `isMobile: true, hasTouch: true` (that honours the viewport meta tag, as the WebView does) at about 600 × 880 and 800 × 1130. Check that the layout fills the width and that real taps (`page.tap`) land on the right element.
4. **Content checks:** brute-force every level's solution space, and test every screen for overlapping text using `getBBox()` intersections on SVG text.
   - Include **reversed (flipped) parts** in the brute force. Many shortcut answers only show up with a part turned round.
   - Every unintended passing build is a bug to fix: change the parts on offer, add a goal, or fix the engine if the physics is wrong. Builds that are the same circuit with parts swapped are fine.
   - **"Find the fault" levels** (sockets pre-filled with one part wrong): check that the starting build fails with a clear message and the fixed build passes.
   - **Engine changes:** keep a copy of the last committed `index.html` and compare every level's results old against new. Expect zero differences outside the levels you meant to change.
4a. **Play every level with real input** before a store release, on phone and both tablet sizes: for each level take its recorded answer, or brute-force one in the page (the audit's method), then enter it with `page.tap` (part, then socket, then Power on), answer questions with Submit, set knob sliders into their passing range, and expect the success sheet fully on screen with no page errors. Tap a socket's own hit area, not its whole group: the group's centre can fall on empty space beside its label. "Find the fault" levels need the preset part flipped (tap the socket, then Flip) or swapped by a drag. When a few levels fail identically on every screen size, suspect the test script before the game.
5. **Long scripts:** wrap them in `timeout 600`. A command still running after 2 minutes moves to the background; wait for its notification, and don't start a second copy.

## Publishing

1. **First publish of a session:** call `mcp__claude-artifacts__guide` with topic `pages` once.
2. **Publish** with `mcp__claude-artifacts__publish_files`, using `files=[{as:'index.html', path:<abs path>}]`, the artifact `slug`, the last `base_version`, and a short `label`. Pass `title` only when renaming.
3. **Keep the returned `version`:** it is the next `base_version`.
4. **Commit and push to the GitHub repo** too, so the repo and the artifact stay in step:
   - Commit messages end with the session's attribution lines.
   - Push to `main` unless the user asks for branches. This is the user's own solo repo, created for this game.
5. **Reply** with the change summary and the artifact link.

## Android packaging (Google Play)

Electronics Tutor's `android/` folder is the working example; copy it for a new game.

- **Wrapper:** a WebView app with `minSdk` 26 and target/compile SDK at Play's current requirement (36 in 2026). Serve the game through androidx.webkit `WebViewAssetLoader` at `https://appassets.androidplatform.net/assets/index.html`. Never change that origin after release, or players lose their saved progress (`localStorage`).
- **Package name (must match Play Console):** Play only accepts a bundle whose package name matches the app created in Play Console, and it's permanent after the first accepted upload. This user's Play Console apps use `com.devotg.<appname>` (lower case, no separators, e.g. `com.devotg.electronicstutor`). For a new game, use that pattern for `applicationId` and `namespace`, and put the Java sources under the matching folder (`app/src/main/java/com/devotg/<appname>/`, with the matching `package` line). Before the first upload, ask the user to confirm the package name shown in Play Console. If Play rejects an upload with "needs to have the package name X", change all three to X and rebuild with the same version and versionCode: a rejected upload doesn't use up a code. The AdMob IDs don't depend on the package name. Record the package name in the game's skill.
- **Assets script** (`tools/android-assets.js`): copies `index.html` into `app/src/main/assets/`, switches web fonts to bundled woff2 files (works offline), turns off the desktop phone frame, sets `--ad:0px` and hides the web ad placeholder (the app draws a real banner below the WebView), and adds any app-only UI such as a Privacy settings button.
- **Ads:** AdMob anchored adaptive banner in a view below the WebView, never over the game. Google's UMP consent form runs first, and ads load only once it allows; where the rules require it, offer a Privacy settings button that reopens the form (JS bridge). Debug builds use Google's sample banner unit (`ca-app-pub-3940256099942544/9214589741`); only release builds use the user's real unit. Warn the user never to tap their own real ads. Ask whether the Play audience includes under-13s, and set the child-directed flag if so.
- **Signing:** release bundles are built unsigned; the user signs them before uploading to Play. Keep signing files, and anything about them, out of the repo, the skills and commit messages.
- **Save the SDK install as the environment's setup script** (update_environment) once a build has worked, so later sessions get the Android SDK without redoing it: download the command-line tools from `dl.google.com`, `sdkmanager` the platform and build-tools into `/opt/android-sdk`, and write `sdk.dir` into each `*/android/local.properties`. Test it first into a scratch SDK folder and build with that. The game's skill names the environment.
- **Restoring a past release:** check out its tag and rebuild; the user signs the bundle. A fix shipped from an old state still needs a new, higher versionCode and a new version name.
- **Building in a cloud session:** the Android SDK downloads from `dl.google.com`, which the default network blocks. Propose a personal environment named after the repo that allows it (create_environment). If the session started on another environment, `switch_environment` (network only) to the game's environment allows `dl.google.com` but doesn't run its setup script. Install the SDK by hand: download the newest `commandlinetools-linux-*_latest.zip` named in `https://dl.google.com/android/repository/repository2-3.xml` into `/opt/android-sdk/cmdline-tools/latest`, accept the licences, run `sdkmanager "platforms;android-36" "build-tools;36.0.0" "platform-tools"`, and write `sdk.dir=/opt/android-sdk` into `android/local.properties`.
- **Launcher icon from the store icon:** when the user supplies a 512 × 512 store icon, make the adaptive-icon layers from it with a script (Electronics Tutor's `tools/launcher-icon.py`, Pillow). Scale the artwork so its farthest drawn pixel from the centre sits inside the 66 dp safe circle of the 108 dp foreground, on the icon's own background colour, so round and squircle masks never clip it. Also make a white monochrome layer (alpha from distance to the background colour) for themed icons. Write PNGs for mdpi to xxxhdpi into `res/drawable-*dpi/`. Check by previewing the foreground under a circle mask and a rounded-square mask.
- **Store screenshots:** script them from the Android assets page (Electronics Tutor's `tools/store-shots.js`) into `android/store/screenshots/phone/`, `tablet-7/` and `tablet-10/`. Use 9:16 portrait: phone 405 × 720 at scale 8/3 (1080 × 1920), 7" 608 × 1080 at scale 2 (1216 × 2160), 10" 810 × 1440 at scale 2 (1620 × 2880), all with `isMobile: true`. Show the strongest screens first (title, home, a solved build, a failure with its explanation, special features). Play accepts phone shots in the tablet slots, but advise against it: Google wants tablet shots to show the app on a tablet, and phone-shaped ones there can cost featuring on large screens.
- **Deliver:** `release/<Name>-<version>.aab` for Play and `release/<Name>-<version>-test-ads.apk` for the user's phone, removing older builds that were never uploaded. The store icon (512 × 512) and feature graphic (1024 × 500) go in `android/store/`.
- **Play Console reminders for the user:** contains ads (yes), advertising ID use, data safety for the ads SDK, a privacy policy that mentions AdMob, the content rating, the target audience, and for a new personal developer account a closed test with 12 testers for 14 days before production. Once live: link the app in AdMob and publish `app-ads.txt`.

## Creating a repo for a new app

Every new app (game or not) starts from the template in this plugin, `templates/new-app/`, so its repo has the same layout and its skill the same sections from day one. In a session the plugin's files are under `~/.claude/plugins/cache/jl-skills/mobile-game-dev/<version>/`; otherwise clone `JohnathonLeong/claude-skills`.

1. **Agree the names** with the user: the app name, the repo name (spaces become dashes), the skill slug (lower case with dashes, e.g. `electronics-tutor`) and the Android package name (`com.devotg.<appname>`, lower case, no separators).
2. **Create the repo:** call `offer_new_repository` with the repo name. The user creates it in the form that appears (private unless they choose public), then names it in their next message. Don't create it any other way.
3. **Attach it:** call `add_repo` with access `push`, clone it into `/home/user/<repo>`, then call `register_repo_root`.
4. **Copy the template** into the clone:
   - `README.md` and `CHANGELOG.md` as they are.
   - `dot-claude/settings.json` → `.claude/settings.json` (enables this plugin, so every later session on the repo loads these skills).
   - `dot-claude/skills/APP-SLUG/SKILL.md` → `.claude/skills/<skill-slug>/SKILL.md`.
   - `gitignore` → `.gitignore`.
   - The template stores `dot-claude` and `gitignore` without their dots so that they don't act on this plugin's own repo: a `.claude/skills` folder there would load the half-filled outline as a skill.
5. **Fill the placeholders:** replace every `{{...}}` with the agreed values, or with "not yet" where nothing is known. Check with `grep -rn '{{' .` that none are left. Keep the skill's sections and their order; leave its Outstanding bugs, Development ideas and To discuss further tables empty.
6. **Build the app** (`index.html`) and publish its artifact, then put the artifact link and slug in the skill.
7. **First push:** `git checkout -b main && git add -A && git commit && git push -u origin main`.

## To discuss further

**Every app's skill keeps three lists** (the template has them), because chat history doesn't carry over between sessions:
- **Outstanding bugs** (#, Bug, Details, Logged): known bugs that must be fixed in the next release. When fixed, remove the row and note the fix in `CHANGELOG.md` under "Unreleased".
- **Development ideas** (#, Idea, Details, Logged): ideas the user has deferred. Don't build them until the user picks one up.
- **To discuss further** (#, Topic, Context, Raised): open questions. When the user decides one, record the outcome where it belongs (a rule in the skill, a bug, or a development idea) and remove it from this list.

The user may refer to the lists by short names, such as "PS#3" for item 3 of the project skill's list, or "GS#2" for item 2 of the generic skill's list below.

For **To discuss further:**
- **Add an item** whenever the user leaves a question unanswered. An idea the user puts off goes in Development ideas instead.
- **Mention items** to the user when they're relevant to the current task. At the start of a session, mention the list if the user asks what's next.
- **Remove an item** once it's decided or done, and record the outcome where it belongs in the skill.
- **Commit** list changes with the session's other work, so they're never lost when the session ends.
- **Where items go:** items about one app go in that app's skill. Items about the framework or all apps go in the list below, in this skill, committed to `JohnathonLeong/claude-skills`.

### Framework items

| # | Topic | Context | Raised |
|---|---|---|---|
| 2 | Starter game shell | The phone shell (title screen, home screen with progress bars, phone-frame preview, ad strip, tray, drag and drop, Submit flow) could be pulled out of Electronics Tutor into a reusable starter `index.html` in this plugin. Not decided. | 2026-12-15 |
| 3 | Android wrapper template | The `android/` folder and `tools/android-assets.js` from Electronics Tutor could become a reusable template in this plugin (package name, AdMob IDs and app name as settings). Not decided. | 2026-12-15 |
| 4 | Rollback and hotfix procedure | Offered as a written procedure (branch from an old tag, fix, release as a higher version, merge back, check saved-progress compatibility, halt a Play rollout). The user said "not for now". | 2026-12-15 |

## Improving this skill

This skill lives in the `JohnathonLeong/claude-skills` marketplace repo, under `plugins/mobile-game-dev/`. When a lesson from one game applies to all games, edit it there, bump `version` in `plugin.json`, and push. Game repos pick up the new version through `claude plugin update`, or the next time a session installs the plugin.

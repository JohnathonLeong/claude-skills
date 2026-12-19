---
name: mobile-app-artifact
description: Build, test and publish a phone-first single-page HTML app (games included) as a claude.ai artifact, with a phone-frame preview, an optional ad-banner strip, Playwright checks, and a GitHub repo kept in step. Use when making or changing a mobile web app or game that is published as an artifact, especially for Android phones and tablets.
---

# Phone-first app as a claude.ai artifact

Generic workflow for a single-file HTML app (game or not): tested in the claude.ai side panel, shipped later on Android phones and tablets. Each app's own skill builds on this one.

## 1. Working with the user

- **Replies:** short. What changed, how it was checked, and the artifact link.
- **Artifact link:** in every reply that publishes. It stays the same between versions, so remind the user to reload the panel.
- **Ask first:** before big redesigns or new content batches. If the user says "do not proceed yet", plan only.
- **Original work only:** no recreations of existing games or titles.
- **Ad banner:** when starting a new app, remind the user to decide whether it has an ad banner (section 3). They can change it at any time during development.
- **Versions:** tell the user the version and what changed whenever it moves (section 2).
- **Tracking list:** keep one per skill, in `Tracking-List.md` (section 9).

## 2. Versioning

Every project (each app, and this plugin) has a release version. The user asked for this for all current and future projects.

**Numbers: MAJOR.MINOR.PATCH**
- First release to users (a store upload, or the first share outside the user) is **1.0.0**, and Android versionCode 1, whatever earlier test builds were called.
- **PATCH** (1.1.0 → 1.1.1): fixes only (bug, typo, layout).
- **MINOR** (1.0.0 → 1.1.0): new content or features, or a change to ads.
- **MAJOR** (1.x → 2.0.0): a milestone or redesign (planned content complete, a new look). Agree it with the user.
- Several changes between releases share one bump: the largest kind among them.

**When to cut a version**
- Whenever a build goes to users: every store upload, and whenever the user asks for a release.
- Artifact-only work in progress doesn't need one: it collects under "Unreleased".

**Where it's recorded**
- **Code:** `const VERSION = 'x.y.z';` at the top of the app's script in `index.html`, the only place it's set. Shown on the title screen in small text ("Version 1.0.0") and on the test hook (e.g. `window.CB.VERSION`).
- **Android:** `app/build.gradle` reads `versionName` from that constant (a regex over `../index.html`), so it can't drift.
- **Android versionCode** (an integer, set by hand): +1 for every bundle uploaded to Play, because Play refuses a code it has seen, even from a release that never went out. A bundle never uploaded, or rejected by Play before it was accepted, doesn't use up a code: rebuild with the same one.
- **`Change-Log.md`** (repo root): the app's change history, in the format below (the user's format, 2026-12-19). An older app with `CHANGELOG.md` renames it (`git mv`) and converts it the next time it's touched.

**Change log format**
- **Top of the file:** how versions work, where releases are (the Git tags), what "Unreleased" means, the tag table, and the "What's new" rules below.
- **Tags:** every change starts with one tag:

  | Tag | Use for | In "What's new"? |
  |---|---|---|
  | `[Bugs Fixed]` | Something that didn't work as it should is fixed | Yes |
  | `[Features]` | Something new that players can do or see | Yes |
  | `[Content]` | Levels, chapters or text added or changed | Yes |
  | `[Improvement]` | Something that already worked now works or looks better | Yes |
  | `[Ads]` | Ads, consent or privacy | Yes |
  | `[Build]` | The Android wrapper or build, with no change for players | No |
  | `[Dev]` | Repository notes and tools only, not in the app | No |

- **"Unreleased (since x.y.z)"** at the top, built from the commits since the latest release tag (`git log <tag>..HEAD`), with these parts in order:
  1. The tag and commit it's compared against, and the suggested next version and versionCode, with the reason (e.g. PATCH: fixes only).
  2. **What's new (paste into Play Console):** a fenced block wrapped in `<en-US>` … `</en-US>`, under 500 characters.
  3. **Changes players will notice:** numbered, each with its tag, a bold title, and points for before, after, and whether answers or saved data are affected. Name the tracking-list item it closes (e.g. PS#2.1).
  4. **Changes under the hood (no change for players):** `[Build]` items.
  5. **Development-only changes (not in the app):** `[Dev]` items.
  6. **Checks done for these changes:** each check and its result.
  7. **Before uploading this release:** the steps (set `VERSION`, raise versionCode, rename the heading, build, sign and upload, paste "What's new", create the GitHub release).
- **"What's new" block:** written from "Changes players will notice" onwards, leaving out `[Build]` and `[Dev]`. Short, generic statements grouped under their tag name, with no level names, part names or other detail; similar changes share one line. Example:
  ```
  <en-US>
  Bugs Fixed:
  - Resolved overlapping items.
  </en-US>
  ```
- **Cutting a version:** rename "Unreleased (since x.y.z)" to `## x.y.z (date)`, plus `· Android versionCode N` for a store build, and start a new empty "Unreleased" above it. Each released version keeps its "What's new" block and a "Details" list of tagged changes.
- **Artifact:** start the publish `label` with the version, e.g. `v1.1.0 chapters 13–14`.
- **The app's skill:** records the current release (version, versionCode, tag).

**Git tags**
- Tag the release commit `vX.Y.Z`. A later session restores that release with `git checkout vX.Y.Z`. Builds (`.aab` and so on) are never committed: they're rebuilt from the tag.
- Outside cloud sessions, push it: `git push origin vX.Y.Z`.
- In claude.ai cloud sessions, tag pushes and GitHub's API for releases and tags are refused, so give the user the commit and these steps: Releases → Draft a new release → Choose a tag → type `vX.Y.Z` → "Create new tag on publish" → Target (the branch, or Recent commits for an exact commit) → title, and the CHANGELOG entry as notes → Publish.

**Hotfix for a released version** (standard practice: Semantic Versioning with a hotfix branch)
1. Branch from the release tag: `git checkout -b hotfix/X.Y.Z+1 vX.Y.Z`.
2. Fix only the bug. Leave unreleased work on `main` out of it.
3. Bump PATCH (e.g. 1.0.0 → 1.0.1), raise the versionCode, add a `Change-Log.md` entry.
4. Test, and check that users' saved data from the old version still loads (`localStorage` keys and format).
5. Build, release, and tag the release commit `vX.Y.Z+1`.
6. Merge the hotfix branch back into `main`, so the next release keeps the fix.
7. If a Play staged rollout of the bad version is still running, halt it in Play Console.

**This plugin:** bump `version` in `plugin.json` by the same rules whenever a skill changes.

## 3. Layout

- **Reference phone:** Samsung Galaxy S25 Ultra, **412 × 915 CSS px**, portrait.
- **Shell:** flex column of header, content (takes the leftover space) and a dark control deck at the bottom. Tap targets at least 44 px. Use `100dvh` and `env(safe-area-inset-bottom)`.
- **Ad banner (yes or no):** decided by the user for each app and recorded in the app's skill. It can change at any time:
  - **Adding it:** add the ad strip below, and AdMob in the Android app (section 7).
  - **Removing it:** take out the strip, `#ad-slot`, the AdMob code and the consent form, and set Play's "Contains ads" to no.
  - Either way it's a MINOR version bump once released (section 2), and the app's skill and README are updated to match.
- **Ad strip** (apps with an ad banner only): fixed at the bottom, `--ad: 60px` plus the safe-area inset, holding `<div id="ad-slot">` sized for a 320 × 50 banner.
  - Nothing draws over it; sheets and pop-ups stop above it.
  - In an artifact it's a placeholder only: real Google ads can't load there (CSP). Real ads come from AdMob in the Android app, or AdSense when the page is self-hosted.
- **Phone-frame preview** (side panel, desktop):
  - `@media (min-width:460px)` makes the app a `.phone` box of exactly 412 × 915, centred with `transform: translate(-50%,-50%) scale(var(--k))`.
  - JS sets `--k = min(1, (innerWidth-24)/412, (innerHeight-60)/915)` and updates it on resize.
  - Caption underneath, e.g. "Phone preview · Galaxy S25 Ultra · 412 × 915 at 80%".
  - The ad strip, if any, sits inside the frame, absolutely positioned at its bottom, so the preview matches the phone.
- **Tablets:** how the app uses the extra space (7" and 10") is decided per app. Test it (section 5).

## 4. Editing safely

- **One file:** the app is a single `index.html`, no build step, no external scripts (the artifact CSP blocks them). Google Fonts via fonts.gstatic.com is fine.
- **Edits:** multi-line or exact edits with the Edit tool, or a Python script saved with Write and run with `python3 file.py`, asserting each `old` string occurs exactly once. No long heredocs in Bash: the safety checker can misread them and refuse the command.
- **Test hook:** expose e.g. `window.APP = {...}` (the app's data and key functions) so scripts can drive its logic.
- **Secrets:** never print, `cat` or grep a password or other secret into the conversation. Hand secret files to the user with SendUserFile.
- **Deleting:** full absolute paths in `rm`, never `cd dir && rm *` (the safety checker refuses that form).

## 5. Verifying with Playwright

Chromium and Playwright are pre-installed: `require('playwright')`, `chromium.launch()`.

1. **No errors:** collect `pageerror` events and expect `[]`.
2. **Phone:** at 412 × 915, run the changed flow by clicking real elements. Check state through the DOM; take a screenshot (deviceScaleFactor 1) and look at it.
3. **Side panel:** at about 600 × 780, check the phone frame scales and taps still land on the right element.
4. **Tablets:** open the Android assets copy of the page with `isMobile: true, hasTouch: true` (honours the viewport meta tag, as the WebView does) at about 600 × 880 (7") and 800 × 1130 (10"). Check the layout and that real taps (`page.tap`) land correctly.
5. **Content:** run the checks listed in the app's own skill. Test every screen for overlapping text (`getBBox()` intersections on SVG text).
6. **Before a store release:** go through every screen and flow with real taps on phone, 7" and 10", expecting no page errors. The app's skill says how to cover its content.
7. **Long scripts:** wrap in `timeout 600`. A command still running after 2 minutes moves to the background: wait for its notification, don't start a second copy.

## 6. Publishing

1. **First publish of a session:** call `mcp__claude-artifacts__guide` with topic `pages` once.
2. **Publish:** `mcp__claude-artifacts__publish_files` with `files=[{as:'index.html', path:<abs path>}]`, the artifact `slug`, the last `base_version` and a short `label`. Pass `title` only to rename.
3. **Keep the returned `version`:** it's the next `base_version`.
4. **Commit and push** so the repo and artifact stay in step: commit messages end with the session's attribution lines; push to `main` unless the user asks for branches (the user's own solo repo).
5. **Reply** as in section 1.

## 7. Android app (Google Play)

**Files:** `android/` (the wrapper), and `tools/android-assets.js`, `tools/launcher-icon.py`, `tools/store-shots.js`.
- If the user names an earlier app of theirs to copy from, attach its repo with `add_repo` (access `read`) and clone it next to the app's repo.
- When copying, rename the package folder and `package` lines to the new app's package name, and adapt `tools/store-shots.js` to the new app's screens.
- Take only the generic parts below. Text zoom, pinch zoom, orientation, link handling and tablet behaviour are decided per app.

**Wrapper**
- WebView app, `minSdk` 26, target and compile SDK at Play's current requirement (36 in 2026).
- Serve the page through androidx.webkit `WebViewAssetLoader` at `https://appassets.androidplatform.net/assets/index.html`. Never change that origin after release, or users lose their saved data (`localStorage`).
- If the page changes its viewport meta tag (e.g. for tablets), the WebView needs `setUseWideViewPort(true)`, or it ignores the tag.

**Package name**
- This user's Play Console apps use `com.devotg.<appname>` (lower case, no separators).
- Set it in `applicationId` and `namespace`, and put the Java sources in the matching folder (`app/src/main/java/com/devotg/<appname>/`, with the matching `package` line).
- It must match the app in Play Console, and it's permanent after the first accepted upload: ask the user to confirm it before the first upload.
- If Play rejects an upload with "needs to have the package name X", change all three to X and rebuild with the same version and versionCode.
- The AdMob IDs don't depend on it. Record it in the app's skill.

**Assets script** (`tools/android-assets.js`): copies `index.html` into `app/src/main/assets/`, and in that copy:
- switches web fonts to bundled woff2 files (works offline);
- turns off the desktop phone frame;
- sets `--ad:0px` and hides the web ad placeholder (with ads, the app draws a real banner below the WebView);
- adds any app-only UI, such as a Privacy settings button for ads.

**Ads** (apps with an ad banner only)
- AdMob anchored adaptive banner in a view below the WebView, never over the page.
- Google's UMP consent form runs first; ads load only once it allows. Where the rules require it, a Privacy settings button reopens the form (JS bridge).
- Debug builds use Google's sample banner unit (`ca-app-pub-3940256099942544/9214589741`); only release builds use the user's real unit. Warn the user never to tap their own real ads.
- Ask whether the Play audience includes under-13s; if so, set the child-directed flag.

**Signing:** release bundles are built unsigned; the user signs them before uploading. Keep signing files, and anything about them, out of the repo, the skills and commit messages.

**Code shrinking (R8)**
- Play Console checks how much of an app's code is obfuscated. From February 2027 an upload needs at least 25% (Google says it's enforced only above 10 MB of DEX code for apps, 50 MB for games, but the console shows the figure for every app). A release build without R8 shows 0%.
- Turn it on in every release build, in `app/build.gradle` under `release`: `minifyEnabled = true`, `shrinkResources = true`, `proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'`.
- The page calls the WebView bridge by method name, so `app/proguard-rules.pro` must keep those names: `-keepattributes JavascriptInterface` and `-keepclassmembers class * { @android.webkit.JavascriptInterface <methods>; }`. AdMob and UMP ship their own rules.
- Check each build: in `app/build/outputs/mapping/release/mapping.txt`, the bridge's methods map to their own names.
- Give the user `mapping.txt` with each bundle, to upload in Play Console (App bundle explorer → the version → Downloads → ReTrace mapping file), so crash reports stay readable.

**Android SDK in cloud sessions**
- It downloads from `dl.google.com`, which the default network blocks: propose a personal environment named after the repo that allows it (create_environment). The app's skill names the environment.
- Once a build works, save the SDK install as that environment's setup script (update_environment), tested first into a scratch SDK folder: download the command-line tools from `dl.google.com`, `sdkmanager` the platform and build-tools into `/opt/android-sdk`, and write `sdk.dir` into each `*/android/local.properties`.
- A session started on another environment can `switch_environment` (network only) to the app's one: that allows `dl.google.com` but doesn't run the setup script. Install by hand: the newest `commandlinetools-linux-*_latest.zip` named in `https://dl.google.com/android/repository/repository2-3.xml` into `/opt/android-sdk/cmdline-tools/latest`, accept the licences, `sdkmanager "platforms;android-36" "build-tools;36.0.0" "platform-tools"`, and write `sdk.dir=/opt/android-sdk` into `android/local.properties`.

**Launcher icon** (from the user's 512 × 512 store icon, with `tools/launcher-icon.py` and Pillow)
- Scale the artwork so its farthest drawn pixel from the centre sits inside the 66 dp safe circle of the 108 dp foreground, on the icon's own background colour: round and squircle masks never clip it.
- Also make a white monochrome layer (alpha from distance to the background colour) for themed icons.
- Write PNGs for mdpi to xxxhdpi into `res/drawable-*dpi/`. Check by previewing the foreground under a circle mask and a rounded-square mask.

**Store screenshots** (with `tools/store-shots.js`, from the Android assets page, all `isMobile: true`, 9:16 portrait)
- Phone: 405 × 720 at scale 8/3 → 1080 × 1920, in `android/store/screenshots/phone/`.
- 7" tablet: 608 × 1080 at scale 2 → 1216 × 2160, in `tablet-7/`.
- 10" tablet: 810 × 1440 at scale 2 → 1620 × 2880, in `tablet-10/`.
- The app's strongest screens first.
- Play accepts phone shots in the tablet slots, but advise against it: Google wants tablet shots to show the app on a tablet, and phone-shaped ones there can cost featuring on large screens.

**Deliver**
- `release/<Name>-<version>.aab` for Play, and a test APK for the user's phone (`release/<Name>-<version>-test-ads.apk` if it has ads, else `-test.apk`). Remove older builds that were never uploaded.
- Store icon (512 × 512) and feature graphic (1024 × 500) go in `android/store/`.

**Play Console reminders for the user**
- Contains ads (yes or no, matching the app), content rating, target audience, data safety, and a privacy policy.
- With ads: advertising ID use, data safety for the ads SDK, and a privacy policy that mentions AdMob.
- A new personal developer account needs a closed test with 12 testers for 14 days before production.
- Once live, with ads: link the app in AdMob, and publish `app-ads.txt`.

## 8. New app repo

Every new app (game or not) starts from this plugin's template, `templates/new-app/`, so every repo has the same layout and every app skill the same sections. In a session the plugin's files are under `~/.claude/plugins/cache/jl-skills/mobile-app-dev/<version>/`; otherwise clone `JohnathonLeong/claude-skills`.

1. **Agree the names** with the user: app name, repo name (spaces become dashes), skill slug (lower case with dashes, e.g. `my-app`) and package name (section 7).
   - **Ad banner:** remind the user to decide whether the app has one (section 3), and record the answer in the app's skill. It can change later.
2. **Create the repo:** call `offer_new_repository` with the repo name. The user creates it in the form (private unless they choose public), then names it in their next message. Don't create it any other way.
3. **Attach it:** `add_repo` with access `push`, clone it into `/home/user/<repo>`, then `register_repo_root`.
4. **Copy the template** into the clone:
   - `README.md`, `Change-Log.md` → as they are.
   - `dot-claude/settings.json` → `.claude/settings.json` (enables this plugin for every later session on the repo).
   - `dot-claude/skills/APP-SLUG/SKILL.md` and `Tracking-List.md` → `.claude/skills/<skill-slug>/`.
   - `gitignore` → `.gitignore`.
   - (Stored without the dots so they don't act on this plugin's own repo, where a `.claude/skills` folder would load the half-filled outline as a skill.)
5. **Fill the placeholders:** every `{{...}}` with the agreed values, or "not yet". Check with `grep -rn '{{' .` that none are left. Keep the skill's sections and order; leave its tracking list empty.
6. **Build the app** (`index.html`), publish its artifact, and put the artifact link and slug in the skill.
7. **First push:** `git checkout -b main && git add -A && git commit && git push -u origin main`.

## 9. Tracking list

Every skill keeps its outstanding items in a file named **`Tracking-List.md`** in the skill's own folder, next to `SKILL.md`, because chat history doesn't carry over between sessions.
- **App skills:** `.claude/skills/<skill-slug>/Tracking-List.md` (the template has it).
- **This skill:** `Tracking-List.md` next to this file, for items about the framework or all apps (committed to `JohnathonLeong/claude-skills`).
- A skill's folder holds only `SKILL.md` and `Tracking-List.md` unless the user asks for more.

**Creating a tracking list**
- **When:** for every new app (section 8, step 4), and for any existing app or skill whose folder has no `Tracking-List.md`. Create it before adding the first item, not only when one comes up.
- **How:** copy the template's `dot-claude/skills/APP-SLUG/Tracking-List.md` into the skill's folder, then:
  - replace `{{APP_NAME}}` with the app's name and `{{DATE}}` with today's date;
  - keep the four sections, their numbers and their order, all "None." and the summary at 0;
  - if the app's `SKILL.md` still holds an old tracking list, move its items into the new file (renumbered by section, e.g. its first bug becomes #2.1), tell the user the old and new numbers, and leave only a pointer in `SKILL.md`.
- **Point to it:** the app's `SKILL.md` ends with a short "Tracking list" section saying the items are in `Tracking-List.md`, to read it at the start of a task, and that the rules are in this skill's section 9. The template's skill outline already has this.
- **Commit** the new file with the session's other work.

**Layout**
1. **Summary** (section 1) at the top: a table with the number of open items per category and the total, and the date last updated. Update it whenever an item is added or removed.
2. **Categories,** each a table (#, item, details, date logged) or "None.". Write the details column as short points, not sentences: start each with `• ` and separate them with `<br>`; indent sub-points with `&nbsp;&nbsp;◦ `.
   - **Bugs:** must be fixed in the next release. When fixed, remove it and note the fix in `Change-Log.md` under "Unreleased".
   - **Future Dev:** ideas deferred by the user. Don't build until the user picks one up.
   - **Open Questions:** waiting for the user's answer.
   - Add another category only if the user asks for one.
3. **Numbering:** sections are numbered 1. Summary, 2. Bugs, 3. Future Dev, 4. Open Questions, and items by section: the first bug is #2.1, the second Future Dev item #3.2. The user may say "PS#2.1" (the app's list) or "GS#3.1" (this skill's list).
   - A new item takes the next number after the highest in its section.
   - Numbers are never reused or shifted when an item is removed, so references stay valid (gaps are fine).
   - An item that moves to another section gets that section's next number; say the old and new numbers in the reply.

**Rules**
- **Start of every session:** read both tracking lists, this skill's (GS) and the app's (PS), and show the user their open items (numbers and titles, grouped by section, or "no open items") before starting work. After that, mention items when they're relevant or the user asks what's next.
- **Add** an item when a bug is left for later, the user defers an idea, or a question goes unanswered.
- **Remove** an item once it's decided or done, and record the outcome where it belongs (a rule in the skill, a fix in the changelog, or a new item).
- **Commit** list changes with the session's other work, so they're never lost.

## 10. Improving this skill

It lives in `JohnathonLeong/claude-skills`, under `plugins/mobile-app-dev/`. When a lesson from one app applies to all apps, edit it there, bump `version` in `plugin.json`, and push. App repos get the new version through `claude plugin update`, or the next time a session installs the plugin.

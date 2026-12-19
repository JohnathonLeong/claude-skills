---
name: {{app-slug}}
description: Work on {{APP_NAME}}, {{ONE_LINE_DESCRIPTION_LOWER}} in this repo. Use for any change to its content, features, UI or publishing. Also load the generic `mobile-app-dev:mobile-app-artifact` skill (from the jl-skills plugin marketplace, enabled in `.claude/settings.json`).
---

# {{APP_NAME}}

The app is a single file, `index.html`, at the root of this repo. Also follow the generic **mobile-app-dev:mobile-app-artifact** skill (from `JohnathonLeong/claude-skills`) for layout, testing, versioning and publishing.

## Where it lives

| What | Value |
|---|---|
| Artifact link (give it after every update) | {{ARTIFACT_URL}} |
| Artifact slug | `{{ARTIFACT_SLUG}}` (get the current `version` with `get_artifact` before publishing) |
| GitHub | `{{GITHUB_OWNER}}/{{REPO_NAME}}` (private), branch `main` |
| Android package name | `com.devotg.{{appname}}` (must match the app in Play Console; permanent after the first upload) |
| Ad banner | {{AD_BANNER}} (yes or no; the user can change it during development, see the generic skill's Layout section) |
| Cloud environment | {{ENVIRONMENT_OR_NONE}} |
| Checks | {{CHECK_COMMANDS}} |
| Saved data | {{LOCALSTORAGE_KEYS}} |

## App rules (from the user)

Rules the user has set for this app. Add each new rule here as soon as the user gives it.

- {{RULE}}

## Content plan

| # | Part | Status |
|---|---|---|
| 1 | {{PART}} | planned |

- **Before starting a new content batch,** confirm it with the user.

## Versioning

Follows the generic skill's **Versioning** rules.
- **Current release:** none yet (the first release to players is 1.0.0, Android versionCode 1).
- **Where it's set:** `const VERSION` at the top of the script in `index.html`, shown on the title screen and exposed on the test hook.
- **History:** `CHANGELOG.md`. New work goes under "Unreleased" until a version is cut.

## Code map (`index.html`)

- `<style>`: {{STYLE_NOTES}}
- Screens: {{SCREENS}}
- Data: {{DATA}}
- Test hook: `window.{{HOOK}}` exposes {{HOOK_CONTENTS}}

## Adding or changing content

1. {{STEP}}
2. Run the checks above and expect no problems.
3. Take screenshots of changed screens at 412 × 915 and look at them.
4. Publish the artifact, then commit and push to GitHub.

## Tracking list

**Summary:** 0 open items: 0 outstanding bugs, 0 development ideas, 0 open questions. Update this line whenever an item is added or removed. The rules are in the generic skill's **Tracking list** section.

### Outstanding bugs (fix in the next release)

None.

### Development ideas (deferred until the user picks one up)

None.

### Open questions

None.

# Change log: {{App name}}

Changes to the app since each release, ready to copy into Google Play Console. Format: the generic skill (`mobile-app-dev:mobile-app-artifact`), section 2, "Change log format".

- **Version numbers** follow MAJOR.MINOR.PATCH (see "Versioning" in `.claude/skills/{{app-slug}}/SKILL.md`). The version is set once, in `const VERSION` near the top of the script in `index.html`. The title screen shows it, and the Android build uses it as `versionName`.
- **Releases** are the Git tags on GitHub (current release: none yet).
- **"Unreleased"** collects every change made since the latest release. When the next version is cut, that heading becomes `## x.y.z (date) · Android versionCode N`.
- **Tags:** every change starts with one tag saying what kind of change it is:
  - `[Bugs Fixed]`: something that didn't work as it should is fixed
  - `[Features]`: something new that players can do or see
  - `[Content]`: levels, chapters or text added or changed
  - `[Improvement]`: something that already worked now works or looks better
  - `[Ads]`: ads, consent or privacy
  - `[Build]`: the Android wrapper or build, with no change for players
  - `[Dev]`: repository notes and tools only, not in the app
- **For Play Console:** each version starts with a "What's new" block under 500 characters. Paste it into the release's release notes (Play Console → Test and release → the track → Create new release → Release notes).
  - **Where it comes from:** the changes in "Changes players will notice" and the sections after it, leaving out `[Build]` and `[Dev]` changes, which players can't see.
  - **How it's written:** short, generic statements grouped under their tag name, with no level names, part names or other detail (e.g. "Resolved overlapping items."). Similar changes share one line.
  - The detailed list below that block is for you, not for players.

## Unreleased

# claude-skills

A Claude Code plugin marketplace (`jl-skills`) holding reusable skills for app development (games included) and INS/GNSS navigation development.

## Plugins

| Plugin | Skills | Purpose |
|---|---|---|
| `insgps-dev` | `insgps-generic`, `design-discussion-workflow`, `cpp11-portable-no-stdlib`, `qtcreator-msvc2017-build` | Generic INS/GNSS/odometer navigation design (engine and state machine, initialization and yaw finding, GNSS checks, 18-state ESKF, config files, IMU datasheet parameters, researched pitfalls); how to run a design discussion with a question register; portable C++11 without the standard library; Qt Creator 4.11.2 / MSVC2017 32-bit builds. |
| `mobile-app-dev` | `mobile-app-artifact` | Build, test and publish phone-first HTML apps (games included) as claude.ai artifacts: S25 Ultra layout, tablet scaling, optional ad strip, phone-frame preview, Playwright checks, GitHub sync, versioning, Android (Google Play) packaging, and a template for new app repos. |

## Use it in a repo

Add `.claude/settings.json` to the repo:

```json
{
  "extraKnownMarketplaces": {
    "jl-skills": { "source": { "source": "github", "repo": "JohnathonLeong/claude-skills" } }
  },
  "enabledPlugins": { "mobile-app-dev@jl-skills": true }
}
```

For a navigation repo, enable `"insgps-dev@jl-skills": true` instead (or as well).

Any Claude Code session that opens the repo then installs the plugin and loads its skills.

To add it by hand instead, run:

```
/plugin marketplace add JohnathonLeong/claude-skills
/plugin install mobile-app-dev@jl-skills
/plugin install insgps-dev@jl-skills
```

## Layout

```
.claude-plugin/marketplace.json        marketplace catalogue
plugins/<plugin>/.claude-plugin/plugin.json
plugins/<plugin>/skills/<skill>/SKILL.md            the skill (plus Tracking-List.md, its outstanding items)
plugins/mobile-app-dev/templates/new-app/   starting files for a new app repo (README, CHANGELOG, gitignore, dot-claude/ settings and skill outline and tracking list; rename on copy)
```

To add a new plugin, create its folder under `plugins/` and list it in `marketplace.json`. To change an existing plugin, bump its `version` in `plugin.json`.

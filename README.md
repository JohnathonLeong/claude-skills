# claude-skills

A Claude Code plugin marketplace (`jl-skills`) holding reusable skills for game development.

## Plugins

| Plugin | Skills | Purpose |
|---|---|---|
| `mobile-game-dev` | `mobile-game-artifact` | Build, test and publish phone-first HTML games as claude.ai artifacts: S25 Ultra layout, ad strip, phone-frame preview, Playwright checks, GitHub sync, versioning, Android (Google Play) packaging. |

## Use it in a game repo

Add `.claude/settings.json` to the repo:

```json
{
  "extraKnownMarketplaces": {
    "jl-skills": { "source": { "source": "github", "repo": "JohnathonLeong/claude-skills" } }
  },
  "enabledPlugins": { "mobile-game-dev@jl-skills": true }
}
```

Any Claude Code session that opens the repo then installs the plugin and loads its skills.

To add it by hand instead, run:

```
/plugin marketplace add JohnathonLeong/claude-skills
/plugin install mobile-game-dev@jl-skills
```

## Layout

```
.claude-plugin/marketplace.json        marketplace catalogue
plugins/<plugin>/.claude-plugin/plugin.json
plugins/<plugin>/skills/<skill>/SKILL.md
```

To add a new plugin, create its folder under `plugins/` and list it in `marketplace.json`. To change an existing plugin, bump its `version` in `plugin.json`.

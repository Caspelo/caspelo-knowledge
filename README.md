# caspelo-knowledge

Caspelo's Claude plugin. Everything Claude uses lives inside `plugins/caspelo/`. Files outside that folder are not installed.

## Skills

| Skill | What it does |
|---|---|
| `caspelo-context` | Facts about Caspelo: what we do, offer, segment, team, rules. Other skills load it first. **Change the offer or segment here.** |

Coming: `latvian-copy`, `cold-outreach`, `daily-outreach`.

## Install

1. Get added as a collaborator on this repo.
2. Claude → Customize → Plugins → Add marketplace → `ozolins16/caspelo-knowledge`, install `caspelo`, turn on "Sync automatically".
   In Claude Code, one line does both: `/plugin install caspelo --marketplace ozolins16/caspelo-knowledge`

## Updating

Edit, commit, push. Everyone gets the new version on their next sync.

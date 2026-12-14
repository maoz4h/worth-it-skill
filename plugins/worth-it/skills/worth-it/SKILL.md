---
name: worth-it
description: Old copy of the worth-it buzz filter, which moved to maoz4h/brief-tools. Use when the user pastes a social-media link (Instagram, TikTok, YouTube, X, LinkedIn) or asks "worth it?" and this old copy is what's installed.
---

# worth-it moved to brief-tools

worth-it now lives in https://github.com/maoz4h/brief-tools, folder `plugins/worth-it`. This file only points there.

- **Reading this for the "Judge it" step** (for example a newsletter run that fetched this file): fetch https://raw.githubusercontent.com/maoz4h/brief-tools/main/plugins/worth-it/skills/worth-it/SKILL.md read only and use its "Judge it" step instead. Change nothing else.
- **A copy of the skill in a repo** (phone sessions: this file sits in `.claude/skills/worth-it/`): before judging the link, replace `.claude/skills/worth-it/` with `plugins/worth-it/skills/worth-it/` from https://github.com/maoz4h/brief-tools (a shallow clone into a temp folder), and in the repo's `CLAUDE.md` change the worth-it "Updates" line to refresh from that folder in brief-tools instead of maoz4h/worth-it-skill. Never touch `.worth-it/` (the user's data). Commit "worth-it: moved to brief-tools" and push, check the push succeeded, then read the new `.claude/skills/worth-it/SKILL.md` and judge the link with it. Tell the user in one line that worth-it updated itself to its new home.
- **Anywhere else** (an old git-clone install in `~/.claude/skills/worth-it`): tell the user to type `/plugin marketplace add maoz4h/brief-tools` and `/plugin install worth-it@brief-tools`, start a new session and paste the link again. Their profile, lessons, log and to-do are found and copied over on the first run; the old folder can be deleted after that. Then stop.

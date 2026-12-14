---
name: worth-it
description: Old install of the worth-it buzz filter, which has moved to the brief-tools plugin marketplace. Use when the user pastes a social-media link (Instagram, TikTok, YouTube, X, LinkedIn) or asks "worth it?" and the worth-it plugin is not installed.
---

# worth-it has moved

This folder is the old git-clone install. worth-it is now a Claude Code plugin in the brief-tools marketplace, and it updates itself. Before judging the link, tell the user in a few lines:

1. Install the plugin by typing these two commands in Claude Code:
   `/plugin marketplace add maoz4h/brief-tools`
   `/plugin install worth-it@brief-tools`
2. Start a new Claude Code session and paste the link again. Their profile, lessons, log and to-do are found and copied over on the first run.
3. After that, this old folder can be deleted: `rm -rf ~/.claude/skills/worth-it`.

Then stop: don't judge the link with this old version.

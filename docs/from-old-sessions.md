# Notes for the next session (what the code does not show)

Public repo: write nothing personal here.

## 2026-12-14: worth-it moved to maoz4h/brief-tools
- The code lives only in brief-tools `plugins/worth-it` now. This repo keeps pointers so nothing installed breaks: the marketplace entry (git-subdir into brief-tools, so the plugin id `worth-it@worth-it-skill` and its data folder stay the same), the root `SKILL.md` for git-clone installs, and `plugins/worth-it/skills/worth-it/SKILL.md` at its old path, because phone copies refresh from that path and newsletter runs fetch it by URL. That pointer tells each of them where to go.
- Don't add code here again. Archiving the repo is the owner's call, later; archive only after the newsletter fetches worth-it from brief-tools and old phone copies have had time to move.
- Merge order: this change only works once brief-tools has `plugins/worth-it` on main (the marketplace entry points there).

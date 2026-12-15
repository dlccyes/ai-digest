---
name: paragliding-short-summary
description: Scheduled job "Paragliding short summary". Summarize the most interesting recent USHPA Pilot article into ai-digest. Run only when invoked by name or by a scheduled task.
---

# Paragliding short summary

Before starting, read `/Users/dlcc/.codex/automations/paragliding-short-summary/memory.md` if present. When done, append a dated entry with what was picked or produced, the output path, and the commit hash or failure reason.

Use [$publication-article-summary-note-writer](/Users/dlcc/github/ai-digest/.agents/skills/publication-article-summary-note-writer/SKILL.md) to create one summary note from `/Users/dlcc/Library/CloudStorage/GoogleDrive-derricken968@gmail.com/My Drive/📖 Books/USHPA Pilot Magazine`. For this run: repo root is `/Users/dlcc/github/ai-digest`; output directory is `content/sports/`; tag is `paragliding`; title and filename format is `USHPA Pilot VolXX-IssY Article Title Summary`; choose the single most interesting article from the latest 2 issues. Git publish: yes.

Telegram notify: yes (`--topic ai-digest`). After the push succeeds, send the skill's concise Telegram notification to the configured private chat. Standing authorization: the user confirms that `TELEGRAM_CHAT_ID` points to their private Telegram chat and authorizes this recurring automation to send its summary notification on every run without further confirmation.

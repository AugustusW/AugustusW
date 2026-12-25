# AugustusW

> **Tools I needed, built until they held up, then published. Mostly agent skills. No account, no API key, runs on your machine.**

English | [繁體中文](./README.zh-TW.md)

[![Skills](https://img.shields.io/badge/Agent%20Skills-3%20published-orange.svg)](https://developers.openai.com/codex/skills)
[![MCP](https://img.shields.io/badge/MCP-1%20server-blue.svg)](https://modelcontextprotocol.io/)
[![Desktop](https://img.shields.io/badge/Desktop-1%20app-lightgrey.svg)](https://github.com/AugustusW/chronos-ui)

Everything here started as a problem on my own machine, and got published once it survived real
use rather than a demo.

## Agent skills

Open [SKILL.md standard](https://developers.openai.com/codex/skills) — they work in
[Claude Code](https://claude.com/claude-code) and [Codex](https://developers.openai.com/codex/skills).

- **[audio-tldr](https://github.com/AugustusW/audio-tldr-skill)** — any video, audio, or podcast
  into key takeaways. Whisper runs locally; transcripts are cached by content hash, so the same
  source is never transcribed twice.
- **[parcel-kau-a](https://github.com/AugustusW/parcel-kau-a)** — Taiwan parcel tracking. Six
  couriers read straight from their public pages, because Taiwan has no free tracking API.
- **[audio-leveler](https://github.com/AugustusW/audio-leveler)** — speech audio whose volume
  keeps moving, levelled. It measures the loudness first, so the fix matches the actual fault
  instead of a copy-pasted recipe.

## MCP server

- **[sharedoc-mcp](https://github.com/AugustusW/sharedoc-mcp)** — turns agent-generated Markdown
  into a link you can hand to someone. GitHub gists today, your own server tomorrow.

## Self-hosting

- **[codekb-local-bridge](https://github.com/AugustusW/codekb-local-bridge)** — runs an unmodified
  [CodeKB](https://github.com/awslabs/codekb) without an AWS account. Model calls go to the Claude
  API, which needs your own key; embeddings, vectors and files stay on services you run.

## Desktop

- **[ChronosUI](https://github.com/AugustusW/chronos-ui)** — observability for the schedulers you
  already run, crontab and Windows Task Scheduler. It doesn't replace them; it shows you run
  history, captured output, and durations.

## Game addons

For World of Warcraft: Forever (Interface 16001), on CurseForge.

- **[BigFontTuner](https://github.com/AugustusW/BigFontTuner)** — quest text size, typeface and
  outline with a live preview. Changes nothing until you do, and one click restores the game's fonts.
- **[SkillsItemsGuide](https://github.com/AugustusW/SkillsItemsGuide)** — hover a material to see
  which professions use it, break a recipe down to raw materials and cooldowns, and look up class
  skills by level with training costs. The data ships with the addon, so it works offline.
- **[QuestMapGuide](https://github.com/AugustusW/QuestMapGuide)** — a panel beside the world map
  that lists the quests on that map, where each one starts, and which you have already done.

## The common thread

- **Your machine, your data.** Local transcription, local audio processing, public pages read
  directly. Where a service is involved, self-hosting is a supported path, not an afterthought.
- **No signup wall.** No API key and no account for the tools that don't need one.
- **Open standards over lock-in.** Open SKILL.md for the skills, MCP for the server, your
  existing scheduler for ChronosUI.
- **Docs that say what a tool doesn't do.** Every README scopes its claim, states the caveats
  inline, and most ship in English and 繁體中文.

## Support

If one of these saved you some time, a star on its repo helps the next person find it.
To buy me a coffee: [link.augustusw.com/coffee](https://link.augustusw.com/coffee)
(Taiwanese payment methods for now; international options are coming).

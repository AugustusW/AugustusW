# AugustusW

> **自己需要的工具，做到站得住腳才發出來。多數是 agent skill。不用帳號、不用 API key、跑在你自己的機器上。**

[English](./README.md) | 繁體中文

[![Skills](https://img.shields.io/badge/Agent%20Skills-4%20published-orange.svg)](https://developers.openai.com/codex/skills)
[![MCP](https://img.shields.io/badge/MCP-1%20server-blue.svg)](https://modelcontextprotocol.io/)
[![Desktop](https://img.shields.io/badge/Desktop-1%20app-lightgrey.svg)](https://github.com/AugustusW/chronos-ui)

這裡每一個專案都是從自己機器上的一個問題開始，撐過真實使用而不只是撐過 demo，才發出來。

## Agent skills

走開放的 [SKILL.md 標準](https://developers.openai.com/codex/skills)，在
[Claude Code](https://claude.com/claude-code) 與 [Codex](https://developers.openai.com/codex/skills) 都能用。

- **[audio-tldr](https://github.com/AugustusW/audio-tldr-skill)** — 影片、音訊、podcast 變成重點。
  Whisper 在本機跑，逐字稿依內容雜湊快取，同一個來源不會被轉錄第二次。
- **[parcel-kau-a](https://github.com/AugustusW/parcel-kau-a)** — 查台灣包裹。六家貨運直接讀它們的
  公開頁面，因為台灣沒有免費的查詢 API。
- **[audio-leveler](https://github.com/AugustusW/audio-leveler)** — 音量忽大忽小的語音，修成穩定的。
  它會先量響度，讓修法對得上真正的毛病，而不是照抄一段設定。
- **[sepia](https://github.com/AugustusW/sepia)** — 去除 AI 腔的寫作 skill：小說修敘事結構，專業文件
  依場合套規則。基於 StoryScope（arXiv:2604.03136）。

## MCP server

- **[sharedoc-mcp](https://github.com/AugustusW/sharedoc-mcp)** — 把 agent 產生的 Markdown 變成
  可以直接給人的連結。現在走 GitHub gist，之後可以是你自己的伺服器。

## 桌面應用

- **[ChronosUI](https://github.com/AugustusW/chronos-ui)** — 給你已經在用的排程器一個觀測介面，
  crontab 與 Windows 工作排程器。它不取代它們，只是讓你看得到執行紀錄、輸出與耗時。

## 共同點

- **你的機器，你的資料。** 本機轉錄、本機音訊處理、直接讀公開頁面。有牽涉服務的，自架是原本就
  支援的路，不是事後補的。
- **不擋在註冊牆後面。** 不需要 API key 或帳號的工具，就真的不需要。
- **用開放標準，不做綁定。** skill 走開放的 SKILL.md、server 走 MCP、ChronosUI 走你本來就有的排程器。
- **文件會寫清楚它「不做」什麼。** 每份 README 都把宣稱限定在範圍內、把但書寫在正文裡，並且同時
  有英文與繁體中文。

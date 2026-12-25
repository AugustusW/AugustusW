# AugustusW

> **自己需要的工具，做到站得住腳才發出來。多數是 agent skill。不用帳號、不用 API key、跑在你自己的機器上。**

[English](./README.md) | 繁體中文

[![Skills](https://img.shields.io/badge/Agent%20Skills-3%20published-orange.svg)](https://developers.openai.com/codex/skills)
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
  它會先分段量響度，針對需要的片段調整，而不是整體聲音異動。

## MCP server

- **[sharedoc-mcp](https://github.com/AugustusW/sharedoc-mcp)** — 把 agent 產生的 Markdown 變成
  可以直接給人的連結。現在走 GitHub gist，之後可以是你自己的伺服器。若要更完整功能可以透過Tailscale或購買網域增加密碼設定功能。

## 自架

- **[codekb-local-bridge](https://github.com/AugustusW/codekb-local-bridge)** — 不用 AWS 帳號，就能執行
  未經修改的 [CodeKB](https://github.com/awslabs/codekb)。模型走 Claude API，需要你自己的 key；
  向量計算、向量資料與檔案都留在你自己跑的服務上。

## 桌面應用

- **[ChronosUI](https://github.com/AugustusW/chronos-ui)** — 給你已經在用的排程器一個觀測介面，
  crontab 與 Windows 工作排程器。它不取代它們，只是讓你看得到執行紀錄、輸出與耗時。

## 遊戲插件

魔獸世界：永恆（Interface 16001）用，已上 CurseForge。

- **[BigFontTuner](https://github.com/AugustusW/BigFontTuner)** — 調整任務文字的字級、字型與描邊，
  附即時預覽。你不動它就什麼都不改，一鍵就能回到遊戲原本的字型。
- **[SkillsItemsGuide](https://github.com/AugustusW/SkillsItemsGuide)** — 滑鼠移到材料就知道哪些
  專業用得到；配方可以拆到原料，連冷卻次數一起算；職業技能依等級列出學費。資料跟著插件走，離線可用。
- **[QuestMapGuide](https://github.com/AugustusW/QuestMapGuide)** — 世界地圖旁的面板，列出這張地圖上的
  任務、每個任務從哪裡接，以及哪些已經做完。

## 共同點

- **你的機器，你的資料。** 本機轉錄、本機音訊處理、直接讀公開頁面。有牽涉服務的，自架是原本就
  支援的路，不是事後補的。
- **不擋在註冊牆後面。** 不需要 API key 或帳號的工具，就真的不需要。
- **用開放標準，不做綁定。** skill 走開放的 SKILL.md、server 走 MCP、ChronosUI 走你本來就有的排程器。
- **文件會寫清楚它「不做」什麼。** 每份 README 都把宣稱限定在範圍內、把但書寫在正文裡，多數同時
  有英文與繁體中文。

## 支持

如果其中哪個工具幫你省了時間，在它的 repo 按個星，能讓下一個需要的人比較容易找到。
想請我喝杯咖啡：[link.augustusw.com/coffee](https://link.augustusw.com/coffee)
（目前是台灣的付款方式，國際付款之後補上）。

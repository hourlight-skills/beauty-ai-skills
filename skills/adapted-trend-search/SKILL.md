---
name: adapted-trend-search
description: 搜尋小紅書和社群上的美業流行，整理成可以用的靈感。
---

# 美業流行搜尋

改寫來源是 browser-act 的 skills 專案裡的 xiaohongshu-search-full，作者是 browser-act，授權是 MIT，原始連結是 github.com/browser-act/skills。這個版本是重新寫過的台灣慣用繁體中文版本，改成用瀏覽器搜尋做流行整理的做法，不做自動化抓取，不做自動登入，沒有直接複製原文。

## 先問搜尋主題

- 先問使用者想找哪一類流行，例如美甲款式、護膚方式或精油用法。

- 問使用者要找台灣的流行還是其他地方的流行。

- 問使用者這次搜尋是要寫貼文、要開新服務或只是想看靈感。

- 問使用者有沒有不想跟風的風格，先排除那些。

## 做搜尋整理

- 用瀏覽器搜尋找公開的貼文和文章，記錄出處和日期。

- 整理出三到五個正在流行的主題，每個主題寫出是什麼和為什麼流行。

- 寫出每一個主題適合台灣客人的地方和不適合的地方。

- 遇到來源寫不清楚的地方，先標示待確認，不要寫成已經確認的事實。

## 寫成靈感清單

- 每一個靈感寫出主題、適合的服務、適合的客人和可以用的文案方向。

- 寫出每一個靈感的風險，例如成本太高或客人接受度不高。

- 寫出最值得先試的一個靈感，和試做的方式。

## 用 Muse 的方式做

- 記住使用者店裡的風格和客群，搜尋結果先對照風格再推薦。

- 記住之前試過的流行和結果，效果不好的就不要再推薦。

- 搜尋結果寫好先給使用者看，使用者確認之後再寫成貼文。

- 不要把其他店家的照片或文案直接拿來用。

## 不要做的事

- 不要自動登入別人的帳號，也不要自動抓取別人的資料。

- 不要複製別人的貼文和照片當成自己的。

- 不要寫醫療功效或保證效果的句子。

- 不要因為流行就推掉店裡原本的風格。

## Available connectors

- Facebook for publishing posts on Facebook Pages.

- Instagram for publishing posts and reels on Instagram.

- Threads for publishing posts on Threads.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- 先用小範圍試做一次，確認流程順暢再擴大使用。

- 每個月回頭看一次產出，刪掉沒用的步驟，留下真的省時間的步驟。

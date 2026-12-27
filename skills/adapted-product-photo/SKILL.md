---
name: adapted-product-photo
description: 把商品和作品照片做清晰度提升，方便放社群和價目表。
---

# 商品照片變清晰

改寫來源是 Meitu 的 meitu-skills 專案裡的 image-superres-enhance，作者是 Meitu，授權是 MIT，原始連結是 github.com/meitu/meitu-skills。這個版本是重新寫過的台灣慣用繁體中文版本，改成台灣美業商品照片的流程，沒有直接複製原文。實際處理需要另外接上修圖工具和帳號，這個技能只寫判斷和流程，不包含帳號密碼。

## 先問照片用途

- 先問使用者這張照片是什麼商品或作品，例如凝膠款式、精油瓶或課程材料。

- 問使用者照片要用在哪裡，例如價目表、社群貼文或購物頁面。

- 問使用者照片現在的問題是什麼，例如太糊、太暗或文字看不清楚。

- 問使用者要不要保留原圖的顏色和形狀，不要改成另一種樣子。

## 判斷照片種類

- 商品照片先確認商品名稱和價格，寫進說明再處理。

- 作品照片先確認款式名稱和服務內容，寫進說明再處理。

- 文字文件照片先確認文字內容，處理完要再讀一次文字有沒有跑掉。

- 遇到顧客照片先問顧客同意範圍，超過範圍就不要處理。

## 寫處理指示

- 寫出要提升的地方，例如清晰度、亮度和文字可讀性。

- 寫出不要動的地方，例如商品顏色、款式形狀和標籤文字。

- 寫出處理完要檢查的三件事，包含顏色有沒有跑掉、文字有沒有看錯、商品有沒有變形。

- 處理完先給使用者看，使用者確認之後再發佈。

## 用 Muse 的方式做

- 記住店裡常用的商品照片規格，下次處理先沿用。

- 處理前先備份原圖，處理不好了還能回到原圖。

- 記住哪一種照片放社群反應比較好，下次先沿用那一種。

- 不要把照片傳到公開平台，也不要交給其他人。

## 不要做的事

- 不要把商品照片修到和實品差太多。

- 不要在照片上加沒有的事實，例如沒有的價格或沒有的功效。

- 不要把顧客的照片拿來當商品照片用。

- 不要用處理過的照片做醫療功效的暗示。

## Available connectors

- Facebook for publishing posts on Facebook Pages.

- Instagram for publishing posts and reels on Instagram.

- Threads for publishing posts on Threads.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- 先用小範圍試做一次，確認流程順暢再擴大使用。

- 每個月回頭看一次產出，刪掉沒用的步驟，留下真的省時間的步驟。

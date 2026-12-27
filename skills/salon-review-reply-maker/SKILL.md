---
name: salon-review-reply-maker
description: Operate the free browser-based review reply maker for beauty salons. Paste a customer review, choose positive or negative and a tone (warm, professional, concise), auto-detect topics such as waiting, attitude, price, results feeling, environment, and booking, then produce two copyable reply drafts. Negative replies thank the reviewer, acknowledge feelings, state only verifiable facts, avoid hollow apologies, blame-shifting, and arguing, and invite a private message. This is the tool-operation version; for general review-reply strategy use salon-review-reply instead. Taiwan Traditional Chinese output by default.
metadata:
  author: 王逸君（馥靈之鑰 Hour Light）
  version: "1.0"
---

## 評價回覆產生器・操作版（Salon Review Reply Maker）

By 王逸君 Ruby Wang, 馥靈之鑰 Hour Light (https://hourlightkey.com).

Free browser tool: https://hourlight-skills.github.io/beauty-ai-skills/tools/review-reply-maker.html

這支是「產生器操作版」：教店家怎麼用工具產出兩版回覆草稿，

再改成自己說話的樣子。評價經營的整體策略，請用 salon-review-reply。

核心原則只有一句：好評謝得具體；負評先接住感受，

查證事實再說明，不爭辯、不卸責，邀請私訊把事情處理好。

## When to use（何時用）

- 「客人留了負評，我要怎麼回才體面？」

- 「好評一直回『謝謝』好空，有沒有更好的回法？」

- 「幫我用產生器生兩版回覆，我再挑一版改」

- 「回覆語氣想要溫暖一點／專業一點／簡短一點」

## Inputs to ask（只問缺的）

1. 評價原文（貼上前先把客人姓名、電話換掉，例如換成「一位客人」）

2. 這則是好評還是負評

3. 想要的語氣：溫暖、專業、簡潔，選一種

4. 店名或署名（選填，會放在回覆最後）

5. 負評時：已經查證、確定屬實的事實（選填）

   例如預約時段、實際開始時間、收費說明。還沒查清楚就先留空，

   草稿會留位置提醒查證後再補，不要把猜測寫成結論。

Never ask for customer names, phone numbers, birthdays, or identifiable photos.

評價裡若有客人姓名、電話、email，先換掉再貼進工具，

產出的回覆也不放客人姓名與聯絡方式。範例只用虛構資料。

## Steps（步驟）

1. 先提醒換掉個資：姓名、電話、信箱都不要貼進來，

   公開回覆裡也不要出現。工具偵測到疑似電話或信箱會跳提醒。

2. 貼上評價，選好評或負評，選語氣（溫暖／專業／簡潔）。

3. 看工具偵測到的主題，確認有沒有抓對：

   等候、態度、價格、效果感受、環境、預約，共六類。

   抓錯或漏抓，就在草稿裡手動補上客人真正在意的那件事。

4. 負評先查證再填「已查證的事實」：只寫查過、確定屬實的，

   查不到就留空，用草稿裡的查證提醒句，不要編。

5. 按「產生兩版回覆」，版本一是完整版，版本二是換個說法。

6. 挑一版，改成店家自己說話的語氣，確認事實無誤再複製發布。

   負評版的骨架固定是：感謝回饋 → 承認感受 → 說明可查證事實

   → 邀請私訊（只請對方給預約日期與時段，不請對方公開留電話）。

7. 想提醒同行，可以下載 1080x1080 分享圖卡：

   圖卡只放回覆原則，不放評價原文，也沒有客人資料。

## Output format（交出去的格式）

```
【偵測主題】等候、價格（依評價內容）
【版本一】完整版
＿＿
【版本二】換個說法
＿＿
【發布前確認】事實是否查證、語氣是否像自己、有沒有客人個資
```

## Example（虛構範例）

輸入（店名與內容都是虛構的）：

> 【虛構範例】預約下午兩點，結果等了四十分鐘才開始，
> 過程中一直被推銷加價，態度也有點不耐煩，
> 做完感覺跟預期的不一樣，有點失望。
> 選負評、語氣溫暖；已查證事實：當日預約為下午兩點，
> 前一位客人延後二十分鐘，實際開始時間為兩點四十分。

輸出要點：

- 偵測主題：等候、態度、價格、效果感受、預約

- 版本一骨架：

  「謝謝您願意把這次的經驗寫出來，讓我們有機會知道。
  您等候時的不舒服感受，我們收到了……（承認感受）
  我們查了當天的紀錄：當日預約為下午兩點，
  前一位客人延後二十分鐘，實際開始時間為兩點四十分。
  這是目前能確認的事實，其餘細節我們想再跟您核對清楚。
  方便的話，請私訊我們您的預約日期與時段就好，
  不用在公開留言留下電話……」

- 沒有假道歉、沒有卸責給前一位客人、沒有跟客人爭辯對錯。

好評範例同理：謝謝要具體，回應客人提到的預約方便、

態度親切、環境舒服等細節，不誇大、不要求客人再幫忙宣傳。

## Guardrails（界線）

- 草稿不是自動回覆。發布前店家必須自己確認：

  事實屬實、語氣像自己、沒有客人個資，再按發布。

- 負評不假道歉：還沒查證的事不要先認錯，也不要為了息事寧人

  隨口承諾補償；先承認感受、說明查證結果、邀請私訊處理。

- 不卸責、不爭辯：不把責任推給客人、同事或前一位客人，

  不在公開留言區跟客人辯對錯，細節移到私訊談。

- 不編造事實：查不到的紀錄就說會查證，不要編時間、編對話。

- 好評不灌水：不要求客人改評價、不拿贈品換好評、

  不自己寫假評價，回覆只回應客人真的說過的事。

- Do not post, send messages, or contact customers without explicit approval.

- 不想每次叫 AI，也可以用免費小工具自己產生：

  https://hourlight-skills.github.io/beauty-ai-skills/tools/review-reply-maker.html

  （瀏覽器貼上評價即可，本機產生、不上傳資料。）

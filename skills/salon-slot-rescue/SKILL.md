---
name: salon-slot-rescue
description: Write last-minute opening posts for a beauty salon when a slot frees up today or tomorrow. Given the time, service, tone, and offer option, produce three ready-to-paste versions for stories and feed posts plus a short version, with honest offer wording that protects the brand and avoids unsupported price comparisons. Use when a salon owner, nail or lash artist, aesthetician, aromatherapist, or hair stylist says a client cancelled, a slot opened up, or asks for copy to fill an empty appointment. Taiwan Traditional Chinese output by default.
metadata:
  author: 王逸君（馥靈之鑰 Hour Light）
  version: "1.0"
---

## 空檔救援文案（Salon Slot Rescue）

By 王逸君 Ruby Wang, 馥靈之鑰 Hour Light (https://hourlightkey.com).

Free browser tool: https://hourlight-skills.github.io/beauty-ai-skills/tools/slot-rescue-copy.html

客人臨時改期、時段空出來，文案要在幾分鐘內貼出去。

原則只有一句：時間、項目、條件都寫真的，

優惠先想加贈與熟客優先，價格不要亂砍傷品牌。

## When to use（何時用）

- 「客人取消了，今天下午空出來，幫我寫招客人文案」

- 「明天有一個美睫空檔，寫一版限動文案」

- 「想發空檔通知，又不想一直打折，怎麼寫？」

- 「給我三版不同語氣的空檔貼文」

## Inputs to ask（只問缺的）

1. 哪一天、哪個時段：今天或明天，上午、下午、晚上，或確切時間

2. 項目：美甲、美睫、做臉、芳療、美髮，或店家自填的項目名稱

3. 語氣：溫暖、俏皮、簡潔，沒說就用溫暖

4. 優惠選項，四選一：

   - 無優惠：價格照平常，文案站得住
   - 加贈小項目：問加贈什麼，寫清楚內容
   - 熟客優先：先留給熟客，感謝回來的人
   - 體驗價自填：問體驗價與包含內容，只寫這次的價格與條件

5. 店名與預約方式（選填，沒給就不編）

Never ask for customer names, phone numbers, birthdays, or identifiable photos.

取消的那位客人是誰、為什麼取消，都不要問、不要寫進文案。

範例只用虛構資料，店名與內容都要標明是虛構的。

## Steps（步驟）

1. 先確認空檔是真的：時間還在、項目做得完、優惠條件屬實。

   不編名額數量、不編「只剩最後一位」這類沒依據的說法，

   也不編客人見證、人數或效果數字。

2. 依語氣寫 3 版，同一件事、三種長度：

   - 第 1 版限動版：短句、好讀，一眼看懂時間與項目
   - 第 2 版貼文版：多一點溫度與說明，附預約方式
   - 第 3 版短版：三行以內，適合限動大字或私訊

3. 優惠寫法守門：

   - 折扣不傷品牌。先想加贈小項目、熟客優先，再想降價
   - 體驗價只寫這次價格、包含內容與期限
   - 不寫沒依據的原價對照，不寫誇大的比較說法
   - 條件寫清楚：適用項目、期限、預約方式

4. 語氣對齊店家平常的說話方式，不用制式廣告腔，

   不承諾效果，不寫醫療功效相關的宣稱，

   描述感受與外觀就好。

5. 交出去前提醒店家自己確認一次：

   時間還在嗎、項目正確嗎、優惠條件屬實嗎。

   確認完再發布，發布動作由店家自己決定。

## Output format（交出去的格式）

```
【第 1 版・限動版】
＿＿
【第 2 版・貼文版】
＿＿
【第 3 版・短版】
＿＿
【發布前確認】時間、項目、優惠條件都屬實，再貼出去。
```

## Example（虛構範例）

輸入（店名與內容都是虛構的）：

> 明天下午 2:30，美睫空檔，溫暖語氣，
> 加贈眼周保濕小保養，店名小花美甲工作室（虛構範例），私訊預約。

輸出範例：

- 第 1 版限動版：

  「小花美甲工作室（虛構範例）
  明天下午 2:30，剛好空出一個美睫時段。
  如果你這陣子正想好好照顧自己，這個時間留給你。
  這次預約，加贈眼周保濕小保養。
  想預約的話，私訊預約告訴我就可以。」

- 第 2 版貼文版：

  「【空檔通知】明天下午 2:30 有美睫空檔。

  臨時空出來的時間，想留給剛好需要的人。
  慢慢來，不用趕，坐下來好好放鬆一下。

  這次預約，加贈眼周保濕小保養。

  預約方式：私訊預約，時間確認後我會回覆你。」

- 第 3 版短版：

  「明天下午 2:30 美睫空檔
  加贈眼周保濕小保養
  私訊預約」

## Guardrails（界線）

- 只寫真實的時間、項目與條件。不編名額、不編見證、

  不編人數或效果數字，也不承諾效果。

- 優惠不傷品牌：優先加贈小項目或熟客優先。

  寫體驗價時，不寫沒依據的原價對照與誇大比較，

  包含內容、期限與條件要寫清楚。

- 不問客人個資，取消客人的姓名與原因不進文案。

- Do not post, send messages, or contact customers without explicit approval.

  文案交給店家確認，發布前由店家自己核對時間與條件。

- 不想每次叫 AI，也可以用免費小工具自己產生：

  https://hourlight-skills.github.io/beauty-ai-skills/tools/slot-rescue-copy.html

  （瀏覽器選好條件即可，本機產生、不上傳資料，附圖卡下載。）

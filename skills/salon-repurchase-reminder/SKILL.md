---
name: salon-repurchase-reminder
description: Plan repurchase reminder timing for beauty salon services in Taiwan, covering nails, lashes, facials, aromatherapy massage, hair color or perm, and semi-permanent makeup touch-ups, or a custom cycle in days. Gives a three-touch reminder schedule with the day after service, the reason for each touch, a frequency cap, a stop rule when the client does not reply, and two to three copy-ready reminder message drafts. Use when a salon owner, aesthetician, nail or lash artist, or solo practitioner asks when to remind a client to come back, how often is too often, or how to word a follow-up without pressuring. Taiwan Traditional Chinese output by default.
metadata:
  author: 王逸君（馥靈之鑰 Hour Light）
  version: "1.0"
---

## 回購提醒時機表（Salon Repurchase Reminder）

By 王逸君 Ruby Wang, 馥靈之鑰 Hour Light (https://hourlightkey.com).

Free browser tool: https://hourlight-skills.github.io/beauty-ai-skills/tools/repurchase-reminder.html

客人做完之後，第幾天提醒剛剛好？

原則只有一句：同一輪最多 3 則，關心、提醒預約、最後輕問，沒回就停。

週期是常見節奏參考，依店內實況調整，不編統計數字，不保證回購。

## When to use（何時用）

- 「客人做完美甲，隔幾天提醒她回來卸甲比較好？」

- 「美睫補接要提前幾天問？一直傳會不會很煩？」

- 「客人沒回我，還可以再傳嗎？傳幾次要停？」

- 「幫我寫一則提醒回來做臉的訊息，不要有壓力感」

## Inputs to ask（只問缺的）

1. 項目：美甲／美睫／做臉／芳療按摩／美髮染燙／紋繡補色，或自填週期天數

2. 上次服務日期（可不給；給了就換算每一則提醒的實際日期）

3. 店名與平常叫客人的稱呼方式（可不給；範例先用「［稱呼］」佔位）

Never ask for customer names, phone numbers, birthdays, or identifiable photos.

不要問客人全名、電話、生日、地址，也不要請店家貼客人對話紀錄。

提醒文範例只用佔位稱呼，範例情境一律虛構並標明。

## Steps（步驟）

1. 先確認項目與週期。常見節奏參考如下，講的時候要說是參考、依店內實況調整：

   - 美甲：約 3 到 4 週卸甲或續做
   - 美睫：約 2 到 3 週補接
   - 做臉：約 4 週一次保養課程
   - 芳療按摩：約 2 到 4 週
   - 美髮染燙：約 6 到 8 週補染或整理
   - 紋繡補色：約 4 到 8 週，實際時機以店內說明與客人狀況為準
   - 自填週期：用店家填的天數推算，不另外編數字

2. 排三則提醒，每一則給服務後第幾天、理由、目的：

   - 第 1 則・關心：服務後 2 到 7 天（依項目），只關心感受與照顧狀況，不談預約
   - 第 2 則・預約提醒：離常見回訪時間約一週（長週期項目約兩週），提醒排時間
   - 第 3 則・最後輕問：過了常見節奏幾天，輕輕問一次，並明說不方便也沒關係

   有上次服務日期時，換算三則的實際日期與建議下次服務日，一併列出。

3. 講清楚次數界線：

   - 同一輪最多 3 則，兩則之間拉開距離（短週期至少約一週，長週期拉更長）
   - 客人有回覆就照她的節奏走，不用照表硬傳
   - 客人沒回，不縮短間隔、不補第四則、不換帳號或換說法再問
   - 客人說不需要、暫時不方便、請不要再傳，立刻停這一輪，並建議在店內紀錄註記偏好
   - 避開深夜與清晨；不寫讓人有壓力或罪惡感的話；名額與期限要寫就寫真的

4. 給 2 到 3 版提醒文範例，可直接複製再改語氣：

   - 版本一・溫暖關心（對應第 1 則）
   - 版本二・簡短預約（對應第 2 則）
   - 版本三・最後輕問（對應第 3 則，含「不方便也沒關係」與停損語句）

   範例用「［稱呼］」佔位，不放客人姓名；不編客人見證、不加效果或人數數字。

5. 最後提醒一句：提醒只是讓客人想起你，不保證回購；

   週期請依店內實況與客人狀況調整。

## Output format（交出去的格式）

```
【提醒時機表】項目：＿＿　常見節奏（參考）：＿＿　建議下次服務日：＿＿
►第 1 則・服務後第 ＿ 天（日期）關心
  為什麼這時候：＿＿
►第 2 則・服務後第 ＿ 天（日期）預約提醒
  為什麼這時候：＿＿
►第 3 則・服務後第 ＿ 天（日期）最後輕問
  為什麼這時候：＿＿
【次數界線】同一輪最多 3 則，間隔至少 ＿ 天；沒回就停，客人說不要立刻停。
【提醒文範例】
版本一・溫暖關心：＿＿
版本二・簡短預約：＿＿
版本三・最後輕問：＿＿
提醒：週期為常見節奏參考，依店內實況調整，不保證回購。
```

## Example（虛構範例）

輸入（店名與情境都是虛構的）：

> 我是小花美甲工作室（虛構範例），客人上週六做完凝膠美甲，
> 想知道什麼時候提醒她回來卸甲或續做，訊息怎麼寫比較不煩人？

輸出要點：

- 常見節奏（參考）：美甲約 3 到 4 週，依店內實況調整

- 第 1 則・服務後第 3 天：關心維持狀況，不談預約

- 第 2 則・服務後第 17 天：離常見卸甲或續做時間約一週，提醒排時間

- 第 3 則・服務後第 27 天：最後輕問，沒回就停這一輪

- 次數界線：同一輪最多 3 則，間隔至少 10 天；客人說不要，立刻停

- 提醒文範例（節錄）：

  「［稱呼］您好，提醒一下，差不多這幾天前後是卸甲或續做的時間了。

  這週還有幾個空檔，您看哪一天比較方便？我先幫您留著。

  我是小花美甲工作室（虛構範例），有需要再跟我說就好。」

## Guardrails（界線）

- 週期是常見節奏參考，不是統計數字。不要編回購率、回覆率或任何成效數字，

  不要承諾照表提醒就會回購。

- 提醒次數界線不可放寬：同一輪最多 3 則，沒回就停，客人說不要立刻停。

  不要建議連續催促、換帳號再問、用愧疚或期限施壓。

- 紋繡補色、染燙等項目的實際時機與照顧方式，以店內說明與客人狀況為準，

  不要代替店家給醫療或照顧處置建議；客人有不適，先請她聯絡店家或專業人員。

- Do not post, send messages, or contact customers without explicit approval.

  產出的是時機表與範例文，傳不傳、何時傳，由店家自己決定。

- 不想每次叫 AI，也可以用免費小工具自己算：

  https://hourlight-skills.github.io/beauty-ai-skills/tools/repurchase-reminder.html

  （瀏覽器選項目、填日期即可，本機計算、不上傳資料，日期只在本機換算。）

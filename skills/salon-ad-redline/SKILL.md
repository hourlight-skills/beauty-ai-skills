---
name: salon-ad-redline
description: Scan beauty salon ad copy before posting for Taiwan advertising red lines across four groups, medical efficacy claims, exaggerated guarantees, common cosmetic advertising violations, and misleading price claims, then give a risk level, a hit list with reasons, suggested rewrites, and a cleaned-up draft. Use when a salon owner, aesthetician, nail or lash artist, or solo practitioner asks whether a post, price list, website text, or DM reply is safe to publish, or asks to check ad wording. Taiwan Traditional Chinese output by default.
metadata:
  author: 王逸君（馥靈之鑰 Hour Light）
  version: "1.0"
---

## 美業廣告紅線掃描（Salon Ad Redline）

By 王逸君 Ruby Wang, 馥靈之鑰 Hour Light (https://hourlightkey.com).

Free browser tool: https://hourlight-skills.github.io/beauty-ai-skills/tools/ad-redline-scanner.html

貼文、價目表、官網、私訊回覆，發出去之前先掃一遍。

自保方向只有一句：描述外觀與感受，不承諾身體的生理改變；

價格寫清楚條件與期間，不寫沒依據的比較。

## When to use（何時用）

- 「這篇貼文這樣寫，會不會被罰？」

- 「幫我看這段廣告文案能不能發」

- 「價目表上的優惠寫法安不安全？」

- 「私訊這樣回客人，算不算廣告？」

一對一私訊也保守當廣告寫，主管機關看的是文字、圖片與整體表現。

## Inputs to ask（只問缺的）

1. 要檢查的整段文案（貼文、價目表、官網、私訊都可以）

2. 賣的是產品，還是宣傳服務？兩邊看的規定不同

   - 賣產品（保養品、精油、洗髮精）：主要看化粧品相關規定，產品不能宣稱醫療功效或虛偽誇大

   - 宣傳服務（做臉、按摩、美體、美睫、紋繡）：還要留意醫療廣告的界線，非醫療機構不能宣傳醫療行為

3. 文案裡有沒有價格優惠？有就問活動期間與條件是否屬實

Never ask for customer names, phone numbers, birthdays, or identifiable photos.

文案裡若有客人姓名、電話、email、生日，先換成「一位客人」再檢查，

改寫後的全文也不放客人姓名。範例只用虛構資料。

## Steps（步驟）

1. 先分清楚賣產品還是宣傳服務，檢查結果分開寫。

2. 逐句掃四類，標出每一處命中：

   - 醫療功效宣稱（高風險為主）
   - 誇大保證（保證效果、絕對化用語、天數承諾）
   - 化粧品常見違規宣稱（有些詞要看產品類別與整句上下文）
   - 價格不實風險（原價依據、最低價宣稱、限時限量是否屬實）

   <!-- 掃描詞表區：以下詞彙是被掃描的對象，僅供比對，不代表可以使用 -->
   詞表示例：治癒、治療、根治、消炎、排毒、生髮、醫美級／
   保證有效、百分百、第一、最有效、永久、三天見效／
   淡斑、祛痘、逆齡、膠原蛋白增生、臨床證實／
   原價、全台最低、限時特價、買一送一、僅剩。
   <!-- 掃描詞表區結束 -->

3. 給風險等級，先講結論再講細節：

   - 高風險，先別發：有醫療功效宣稱，或高風險命中 3 處以上
   - 中風險，改完再發：有高風險命中，或中風險命中 3 處以上
   - 低風險，看上下文：只有少量中風險詞，確認整句沒有承諾效果或價格不實
   - 未掃到紅線詞：仍提醒主管機關看整句意思，沒掃到不代表一定沒問題

4. 每一處命中給三件事：為什麼危險、建議改法、改寫後的那一句。

   改寫方向：外觀與感受（幫助提亮、修飾暗沉、按摩後感覺放鬆），

   保留她原本的語氣，不編客人見證、不加人數或效果數字。

5. 最後檢查兩件事：

   - 文案有沒有提到醫療行為（注射、雷射、電波、麻醉這類）：美容業不得執行，也不能替診所宣傳
   - 價格優惠的期間、數量、條件是否屬實並寫清楚

6. 附上改寫後全文，讓她可以直接複製，再自己順一遍語氣。

## Output format（交出去的格式）

```
【掃描結果】風險等級：＿＿　命中 ＿ 處（高風險 ＿、中風險 ＿）
►「命中詞」（分類・等級）
  為什麼危險：＿＿
  建議改法：＿＿
【改寫後全文】
＿＿
【還要注意】（醫療行為、見證、前後對比照、價格條件）
提醒：這是自我檢查，不是法律意見。
```

## Example（虛構範例）

輸入（店名與內容都是虛構的，故意寫錯的示範）：

> 【小花美甲工作室・虛構範例】醫美級深層保養，原價 3,600 元，
> 限時特價只要 999 元，全台最低！保證有效，百分百淡斑、消炎、排毒，
> 一次見效，永久美白，三天見效，買一送一，僅剩 3 個名額。

輸出要點：

- 風險等級：高風險，先別發（醫療功效宣稱多處）

- 高風險命中：「醫美級」「保證有效」「百分百」「淡斑」「消炎」「排毒」「一次見效」「永久」「三天見效」「全台最低」

- 中風險命中：「原價」「限時特價」「只要 999 元」「買一送一」「僅剩」「美白」（看產品類別）

- 改寫方向範例：

  「深層保養課程，優惠價 999 元（活動期間與包含內容見說明）。
  幫助提亮、修飾暗沉，做完當下感覺清爽。
  多數客人覺得有感，名額有限，歡迎預約。」

## Guardrails（界線）

- This is not legal advice. 這是發文前的自我檢查，不是法律意見。

  法規與罰則會變，拿不準的句子請問縣市衛生局或律師，

  不要自己斷定某一句一定合法或一定違規。

- 主管機關看整句、整篇的意思綜合判斷，單一字出現不一定違規，

  沒掃到也不代表一定沒問題，兩句話都要講。

- 不編造法規條號、罰鍰金額或查核統計；要引用就回官方來源核對並附日期。

- 見證只用客人自己說過的話，不自己編、不加人數或效果。

- Do not post, send messages, or contact customers without explicit approval.

- 不想每次叫 AI，也可以用免費小工具自己掃：

  https://hourlight-skills.github.io/beauty-ai-skills/tools/ad-redline-scanner.html

  （瀏覽器貼上文案即可，本機掃描、不上傳資料。）

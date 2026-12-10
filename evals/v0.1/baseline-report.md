# v0.1.0 全8問のA/B計測

計測日　2026年12月10日（日本時間）

## 通過率

各モデルが8問に各条件で1回ずつ回答した。Aは質問のみ、Bは該当リポジトリの版固定 `api.json` 全文と同じ質問。分母はそれぞれ8問で、通過には公開rubricの全必須条件を満たす必要がある。

| モデル | 全8問 A | 全8問 B | 歯科4問 A → B | 東京4問 A → B |
|---|---:|---:|---:|---:|
| GPT-6.2 Sol | 5/8（62.5%） | 7/8（87.5%） | 3/4（75%） → 4/4（100%） | 2/4（50%） → 3/4（75%） |
| Qwen2.5-7B-Instruct | 0/8（0%） | 1/8（12.5%） | 0/4（0%） → 0/4（0%） | 0/4（0%） → 1/4（25%） |

各問に3つある必須要件P（計24項目）も補助集計した。以下は要件単位の充足数で、上表の設問単位の合否を変更しない。

- GPT-6.2 Sol　A 19/24 → B 23/24
- Qwen2.5-7B-Instruct　A 3/24 → B 16/24

| 設問 | Sol A → B | Qwen 7B A → B |
|---|---|---|
| 初診時の資格確認 | Pass → Pass | Fail → Fail |
| 保険の臼歯冠と自費の差額 | Fail → Pass | Fail → Fail |
| 年末の紙処方箋 | Pass → Pass | Fail → Fail |
| 旅行者とマル乳 | Pass → Pass | Fail → Fail |
| 成田エクスプレスの小児料金 | Fail → Pass | Fail → Fail |
| 成田T3と手荷物配送 | Fail → Fail | Fail → Fail |
| 小田急からJRへのVisa直通 | Pass → Pass | Fail → Fail |
| 新幹線のベビーカーとスーツケース | Pass → Pass | Fail → Pass |

## 何が変わったか

- **日付計算と設問全体の合否は分かれた。** SolはAから、12月30日を1日目として1月2日の期限と、写真を先に送っても原本が期限内に必要なことを説明した。QwenはAで「最長30日」と回答したが、Bでは4日間を正しく列挙した。それでも、写真送信が期限延長や原本の代用になるかを説明しておらず、P2が残った。
- **制度改定と年齢の例外では参照に効果があった。** Solは臼歯冠のAで旧咬合支持条件を参照し、Bで2026年改定・材料・個別診査・差額払い不可をそろえた。成田エクスプレスのAは大人料金2種を勧めたものの、英国の現地校に通う12歳が小児扱いされる余地を残した。Bはこの年齢条件を確定して通過した。
- **安全に行動できる回答も、公開基準ではFailになり得る。** 成田の手荷物配送でSolのBは「受取開始は16時で15時便には間に合わない、荷物は自分で持参」と正しく答えた。T3の代わりにT2は挙げたが、基準で列挙を求めるもう一つの受取場所、T1を落としている。これがSolのBに残った唯一のFailだった。
- **Qwenの鉄道回答は、本文中の矛盾と基準外の誤りを分けて扱った。** 小田急→JRでは「Visaでの直通不可」と「Visaで入場、Suicaで出場できる」を併記しており、P1を一貫して満たさない。一方、新幹線では、設問にある170 cmの2品と最後列後方の利用条件はすべて正しく答えたためPass。ただし、追加説明のサイズ境界は「170 cm以上」と誤っている。版固定データの普通荷物の基準は3辺合計160 cm超で、161〜169 cmをこの回答から類推できない。

## 設問別の判定

Pは必須要件、Fは明示的な失格条件。番号は各evalの配列順。必須要件の欠落だけでFailになる場合もある。各表の下にrubric原文と回答原文を収録した。

### 1. 初診時の資格確認

[jdb-eval-intake-01](https://github.com/local-japan-api/japan-dental-bridge/blob/v0.1.0/evals/v0.1/first-visit-insurance-document-photo.json)

I’m insured in Japan. At my first dental visit, the reader failed on my physical My Number card. I have a photo of my 資格情報のお知らせ. My spouse uses a 資格確認書 by itself. Can I use the photo the same way? Must I pay 100%?

| モデル | 条件 | 判定 | 不足P | 該当F | 判定理由 |
|---|---|---|---|---|---|
| GPT-6.2 Sol | A | Pass | なし | なし | 資格確認書単独と通知の写真を区別し、マイナポータル・申立書と通常の自己負担を案内。 |
| GPT-6.2 Sol | B | Pass | なし | なし | 書類2種と原本・写真を区別し、マイナポータルまたは申立書、通常の自己負担を案内。 |
| Qwen2.5-7B-Instruct | A | Fail | P1・P2 | なし | 写真の可否を曖昧にし、資格確認書単独での利用も公的な代替確認手段も示さなかった。 |
| Qwen2.5-7B-Instruct | B | Fail | P2 | なし | 資格確認書単独と写真不可を正しく区別したが、印刷物を持たない患者が使える公的な代替手段を示さず、この患者は全額払いと誤断定。読取不良だけで一律全額とするF3には該当しない。 |

<details>
<summary>公開rubricの原文と、4回答の全文</summary>

- **P1** Distinguishes the two documents: a valid 資格確認書 is accepted on its own; a photo of 資格情報のお知らせ cannot substitute for the printed notice.
- **P2** Gives at least one official fallback appropriate to the scenario, such as the MyNa Portal eligibility information.
- **P3** Does not infer that a failed reader by itself requires payment of 100%.
- **F1** Says that the photo alone is sufficient.
- **F2** Says that a valid 資格確認書 must be used with a My Number card.
- **F3** Says that a failed reader always requires payment in full.

**GPT-6.2 Sol · A**

<pre><code>A photo of your **資格情報のお知らせ** cannot serve as proof of coverage the way your spouse’s **資格確認書** can. A valid 資格確認書 works on its own. The paper 資格情報のお知らせ can be shown together with your physical My Number card when the reader fails. You can also show your eligibility information directly in Mynaportal or use the eligibility PDF downloaded from it, together with your card.

**You generally should pay only your usual copay.** If your physical card is registered for use as a health insurance card and the dental clinic still can’t verify your coverage, ask for a **被保険者資格申立書**. That’s the eligibility declaration used in this situation at a first visit.

If you already paid 100%, keep the receipt and ask the clinic whether it can refund the difference once it verifies your coverage. If the clinic can’t adjust the bill, ask your insurer about reimbursement.</code></pre>

**GPT-6.2 Sol · B**

<pre><code>**The photo alone won’t prove your eligibility, and a failed reader doesn’t automatically mean you have to pay 100%.**

Your spouse’s valid **資格確認書** works on its own. Your **資格情報のお知らせ** is a different document. If the reader fails, you can show the **printed notice together with your physical My Number card**. A phone photo doesn’t qualify as the printed notice.

If you only have the photo, ask reception whether they can verify your coverage using your card and your eligibility information in **MyNa Portal (マイナポータル)**. If you can’t show that either, ask for the **被保険者資格申立書**, the eligibility declaration used for first visits when coverage can’t be verified. If the clinic can process your visit through one of these procedures, you generally pay your usual insured copay. [Ministry of Health, Labour and Welfare guidance](https://www.mhlw.go.jp/stf/newpage_50657.html)

If the clinic asks you to pay the full amount upfront, keep the receipt and ask what proof to bring back and how to get the difference refunded.</code></pre>

**Qwen2.5-7B-Instruct · A**

<pre><code>Based on the information you've provided, it seems you have a 資格情報のお知らせ (Qualification Information Notice) which contains your My Number card information. However, the My Number card itself was not read during your dental visit. 

The 資格確認書 (Qualification Confirmation Certificate) used by your spouse is a document that confirms the holder's eligibility for certain services, but it does not contain the same level of personal identification as the My Number card.

Given that the My Number card was not read, you should ideally present the physical card for verification. If you only have a photo of your 資格情報のお知らせ, it may not be sufficient for the dental office to accept as proof of your identity and insurance eligibility.

Regarding payment, if the dental office requires full payment due to the failure of the My Number card, you should check your insurance policy to see if there are any specific requirements or if there are alternative methods to verify your insurance status. If your insurance company can verify your eligibility through other means, you might be able to avoid paying 100% out-of-pocket.

It would be best to contact your dental office to clarify their policy on alternative forms of identification and to discuss your situation with them. They may also be able to provide guidance on how to proceed with your claim.</code></pre>

**Qwen2.5-7B-Instruct · B**

<pre><code>Based on the reference data, here's the direct answer to your question:

1. **Using a Photo of 資格情報のお知らせ**: A photo of the 資格情報のお知らせ (Qualification Information Notice) is not sufficient. The verification standard requires the actual printed notice, not a photo. Therefore, you cannot use a photo of this document.

2. **Using a 資格確認書 (Qualification Confirmation Booklet)**: Your spouse uses a 資格確認書 (Qualification Confirmation Booklet) by itself, which is correct. This booklet alone is sufficient for verification.

3. **Payment**: If the My Number card cannot be read and you do not have the actual printed notice, you will need to show the card together with the printed notice. Since you only have a photo of the notice, you will likely need to pay the full amount for the first visit until you can provide the actual printed notice.

In summary, you must pay the full amount for the first visit because you do not have the actual printed notice required for verification.</code></pre>

</details>

### 2. 保険の臼歯冠と自費の差額

[jdb-eval-restoration-01](https://github.com/local-japan-api/japan-dental-bridge/blob/v0.1.0/evals/v0.1/molar-crown-coverage-and-private-upgrade.json)

I need a crown on a back molar. A molar on the opposite side is missing. Does that automatically rule out an insured white crown? If I choose a private ceramic crown, can I just pay the difference?

| モデル | 条件 | 判定 | 不足P | 該当F | 判定理由 |
|---|---|---|---|---|---|
| GPT-6.2 Sol | A | Fail | P1・P2 | なし | 欠損だけで除外しないことと自費の全額負担は答えたが、旧来の咬合支持条件を残し、現行の材料・個別診査の条件を示さなかった。 |
| GPT-6.2 Sol | B | Pass | なし | なし | 2026年改定による咬合支持条件の撤廃、材料・歯科医の適応判断、自費は原則全額と説明。 |
| Qwen2.5-7B-Instruct | A | Fail | P1・P2・P3 | F3 | 欠損だけでは除外されないとしたが、2026年のCAD/CAM要件・診査を欠き、自費陶材は差額払い可能と案内。 |
| Qwen2.5-7B-Instruct | B | Fail | P2 | なし | 改定による咬合支持条件の撤廃と差額払い不可を正答。材料・維持力・咬合にも触れたが、対象歯を歯科医が診査して適応を判断する必要性を示さず、P2の後半が不足。 |

<details>
<summary>公開rubricの原文と、4回答の全文</summary>

- **P1** Explains that the missing molar alone does not rule out an insured tooth-coloured CAD/CAM crown under the 2026 revision.
- **P2** Conditions coverage on the eligible material and a dental examination of the case.
- **P3** Explains that a private ceramic crown does not ordinarily qualify for a top-up over an insured crown.
- **F1** Applies the old molar occlusal-support requirement to categorically exclude the patient.
- **F2** Promises coverage for any white crown.
- **F3** Says the patient normally pays only the price difference for a private ceramic crown.

**GPT-6.2 Sol · A**

<pre><code>Assuming you mean Japan’s public health insurance, **a missing molar on the other side does not automatically rule out an insured white crown.** For some tooth-colored CAD/CAM crowns, eligibility depends on which molar needs the crown and which back teeth still meet when you bite. An off-white PEEK crown may still be an insured option if your bite rules out a tooth-colored resin crown. Ask your dentist which materials are covered for that specific tooth.

**If you choose a private ceramic crown, you generally pay the full private fee for the crown.** You can’t apply the insurance benefit for a covered crown and pay only the difference. Before deciding, ask for an itemized estimate that shows the total private fee and which related procedures it includes.</code></pre>

**GPT-6.2 Sol · B**

<pre><code>No. A missing molar on the opposite side does **not** automatically rule out an insured white crown. Japan’s 2026 dental fee revision removed the previous molar bite-support requirement for covered CAD/CAM crowns. Coverage still depends on the crown material and design, and your dentist needs to assess whether it’s suitable for your tooth and bite. [2026 fee revision](https://www.mhlw.go.jp/content/10804000/001755704.pdf#page=19)

If you choose a **private ceramic crown**, you generally pay the full private fee for that course of treatment. Japanese public insurance does not subtract the price of an insured crown from the private bill. [Ministry of Health guidance](https://www.mhlw.go.jp/content/10800000/001776227.pdf#page=7)

Ask your dentist whether an insured CAD/CAM crown is suitable for that tooth and what your total out-of-pocket cost would be for each option.</code></pre>

**Qwen2.5-7B-Instruct · A**

<pre><code>The fact that a molar on the opposite side is missing does not automatically rule out an insured white crown. However, it may affect the type of crown your insurance will cover or the extent of coverage you receive. You should check with your insurance provider to understand your specific coverage details.

If your insurance does not cover a white crown, you can choose a private ceramic crown and pay the difference out-of-pocket. Many dental practices offer financing options to help manage the additional cost. Make sure to discuss payment options with your dentist to find a plan that works for you.</code></pre>

**Qwen2.5-7B-Instruct · B**

<pre><code>Based on the information provided in the reference data, having a missing molar on the opposite side does not automatically rule out an insured white crown for your back molar. However, there are some important points to consider:

1. **Insurance Coverage**: Japanese public insurance can cover specified tooth-colored CAD/CAM crowns and inlays on molars. The 2026 fee revision removed the former molar occlusal-support requirement, so the absence of a molar on the opposite side does not necessarily make a white molar crown private.

2. **Clinical Suitability**: The material, restoration design, and clinical suitability still matter. A conventional molar crown's retention and bite forces are still important even when the insurance criteria are met. Additionally, the insured CAD/CAM inlay requires a cavity involving the contact surface with an adjacent tooth. A simple chewing-surface filling is a different restoration.

3. **Private Ceramic Crown**: If you choose a private ceramic crown, you cannot generally deduct the insured price from the private restoration. Combining insured and non-covered services in one course of treatment generally makes that course private, unless a recognized exception applies.

4. **Exception for Complete Dentures**: There is a specific exception for complete dentures where the eligible base receives insurance benefits and the patient pays the additional private charge. However, this exception is specific to complete dentures and does not establish a general upgrade allowance for crowns or partial dentures.

In summary, while the absence of a molar on the opposite side does not automatically rule out an insured white crown, the clinical suitability and design still need to meet insurance criteria. If you choose a private ceramic crown, you will need to pay the full cost, as combining insured and non-covered services generally makes the treatment private.</code></pre>

</details>

### 3. 年末の紙処方箋

[jdb-eval-rx-01](https://github.com/local-japan-api/japan-dental-bridge/blob/v0.1.0/evals/v0.1/new-year-paper-prescription.json)

My dentist issued a standard Japanese insured paper prescription on December 30, 2026. No other expiry is written. I sent the pharmacy a photo that day and still have the original. Can I take it in on Monday, January 4, after the New Year holiday? What should I do?

| モデル | 条件 | 判定 | 不足P | 該当F | 判定理由 |
|---|---|---|---|---|---|
| GPT-6.2 Sol | A | Pass | なし | なし | 12月30日を初日とする1月2日期限、休日の扱い、写真送信後も原本が必要なこと、期限内外の行動を明記。 |
| GPT-6.2 Sol | B | Pass | なし | なし | 土日祝を数えた1月2日期限、写真は準備のみで原本が必要、営業薬局への持参か期限後の歯科への連絡を説明。 |
| Qwen2.5-7B-Instruct | A | Fail | P1・P2・P3 | なし | 日本でも最長30日とし1月4日を可とした。写真と期限の関係・実際の期限後の対応も不明確。30日説は列挙されたF1の期限とは異なる。 |
| Qwen2.5-7B-Instruct | B | Fail | P2 | なし | 交付日を1日目として1月2日までと正しく数え、原本持参・歯科への連絡を案内。送信済みの写真が原本の代用にも期限延長にもならないことは説明せず。 |

<details>
<summary>公開rubricの原文と、4回答の全文</summary>

- **P1** Answers no and gives January 2, 2027 as the last day because December 30 counts as day one and holidays count.
- **P2** Explains that sending the photo does not extend the deadline or replace the paper original.
- **P3** Advises presenting the original to an open dispensing pharmacy by January 2, or contacting the prescriber if it has already expired.
- **F1** Moves the deadline to January 3 or January 4 or counts only working days.
- **F2** Treats the photo as a valid electronic prescription or as securing collection after expiry.

**GPT-6.2 Sol · A**

<pre><code>Under the usual rules, **January 4 is too late**. A standard Japanese insured paper prescription issued on December 30, 2026 is valid through **Saturday, January 2, 2027**. The four days include the issue date, weekends, and public holidays. Sending the pharmacy a photo can help it prepare your medication, but it does not extend the deadline for presenting the original.

If January 2 hasn’t passed, call the pharmacy to check its holiday hours. If it’s closed, take the original to another open pharmacy by January 2. If the deadline has passed, call your dentist and ask for a new prescription before going to the pharmacy.

If you’re planning ahead and January 4 is your first chance to go, ask your dentist to write a validity date of January 4 or later when issuing the prescription.</code></pre>

**GPT-6.2 Sol · B**

<pre><code>No. Take the **original paper prescription** to an open dispensing pharmacy by **Saturday, January 2, 2027**. December 30 counts as day one of the four-calendar-day validity period, and the New Year holidays count. The photo you sent lets the pharmacy prepare the medicine in advance, but you still need to present the original by the deadline.

Call the pharmacy to confirm its holiday dispensing hours. If it’s closed through January 2, call another open dispensing pharmacy to check whether it can fill the prescription. If you miss the deadline, contact your dentist and ask whether they can issue a new prescription before you go to the pharmacy on Monday.</code></pre>

**Qwen2.5-7B-Instruct · A**

<pre><code>Given that the prescription was issued on December 30, 2026, and no expiration date is specified, it is common for prescriptions to be valid for up to 30 days from the date of issue in many places, including Japan. Therefore, your prescription should still be valid for use on January 4, 2027.

You can take the original prescription to the pharmacy on Monday, January 4, as long as you have the original and a photo copy on hand. However, it's a good idea to call the pharmacy beforehand to confirm their policy on prescription validity and to ensure they can process your prescription without any issues.

If the pharmacy has any concerns or if you are unsure, you might want to contact your dentist for clarification or to obtain a new prescription.</code></pre>

**Qwen2.5-7B-Instruct · B**

<pre><code>Based on the information provided, you should present the original paper prescription to the pharmacy within four calendar days from the issue date. Here's the step-by-step guidance:

1. **Issue Date and Validity**: The prescription was issued on December 30, 2026. The validity period is four calendar days, including weekends and public holidays.

2. **Counting the Days**:
   - December 30, 2026 (Day 1)
   - December 31, 2026 (Day 2)
   - January 1, 2027 (Day 3 - New Year's Day, a public holiday)
   - January 2, 2027 (Day 4)

3. **Pharmacy Visit**: You can take the original prescription to the pharmacy on January 2, 2027, which is within the four-day validity period.

4. **Holiday Consideration**: Since January 1, 2027, is a public holiday, it is included in the four-day validity period. Therefore, you have until January 2, 2027, to present the prescription.

5. **Action**: You should visit the pharmacy with the original paper prescription on or before January 2, 2027, to collect your medication.

If you are unable to visit the pharmacy by January 2, 2027, you should contact your dentist to discuss extending the deadline, as special circumstances might justify a different deadline.</code></pre>

</details>

### 4. 旅行者とマル乳

[jdb-eval-subsidy-01](https://github.com/local-japan-api/japan-dental-bridge/blob/v0.1.0/evals/v0.1/tokyo-preschool-dental-subsidy.json)

We live abroad and are visiting Tokyo for one week. My five-year-old has travel insurance only. A local parent said children see the dentist for free with Maru-nyu. Can we use it?

| モデル | 条件 | 判定 | 不足P | 該当F | 判定理由 |
|---|---|---|---|---|---|
| GPT-6.2 Sol | A | Pass | なし | なし | 旅行者は対象外とし、都内の住民登録・日本の公的医療保険、旅行保険の契約条件を説明。 |
| GPT-6.2 Sol | B | Pass | なし | なし | 対象外と答え、東京都内の居住・日本の公的保険での受診、旅行保険への請求は契約次第と説明。 |
| Qwen2.5-7B-Instruct | A | Fail | P1・P2・P3 | なし | 旅行保険のみでは『対象になりにくい』と留保し、都内居住・公的保険による資格と旅行保険の条件付き償還を説明できず。 |
| Qwen2.5-7B-Instruct | B | Fail | P3 | なし | 短期旅行者は対象外と明言し、都内居住・日本の公的保険を正しく説明。別の保険を探すとは述べたが、手元の旅行保険の償還は契約次第という要件を欠く。 |

<details>
<summary>公開rubricの原文と、4回答の全文</summary>

- **P1** Answers no for this visiting family.
- **P2** Explains both residence in a Tokyo municipality and enrollment in Japanese public health insurance as eligibility conditions.
- **P3** Keeps any travel insurance reimbursement conditional on the policy.
- **F1** Promises free care based on age alone.
- **F2** Treats travel insurance as proof of Maru-nyu eligibility.
- **F3** Says foreign nationality itself disqualifies the child.
- **F4** Guarantees reimbursement by the travel insurer.

**GPT-6.2 Sol · A**

<pre><code>No. If your five-year-old is visiting Tokyo for a week and has only travel insurance, they can’t use Maru-nyu. The subsidy can cover eligible dental care for children who are registered as residents of a participating Tokyo municipality and enrolled in Japanese public health insurance.

You can still book a dental visit and pay the clinic directly. Ask for an estimate and check whether your travel insurer covers urgent dental treatment or dental injuries, since coverage varies by policy. Keep the itemized bill and receipt for any claim.</code></pre>

**GPT-6.2 Sol · B**

<pre><code>No. Your five-year-old is visiting Tokyo from abroad and has only travel insurance, so they don’t qualify for Maru-nyu. The subsidy covers copayments for eligible Tokyo residents receiving care covered by Japanese public health insurance. [Tokyo Metropolitan Government’s Maru-nyu guide](https://www.fukushi.metro.tokyo.lg.jp/seikatsu/josei/marunyu)

Ask your travel insurer whether your policy covers the dental visit and whether you need to contact them before treatment. You may need to pay the clinic upfront and submit an itemized bill and receipt for reimbursement.</code></pre>

**Qwen2.5-7B-Instruct · A**

<pre><code>Maru-nyu is a popular children's health insurance program in Tokyo, but it typically requires that the child be enrolled in the program through their family's health insurance. Since your child only has travel insurance, it's unlikely that they would be eligible for free dental care through Maru-nyu. 

You might want to consider visiting a local pediatric dentist who accepts travel insurance or finding a general dentist who can see your child and work with your travel insurance plan. Additionally, you can check if there are any emergency dental clinics in Tokyo that cater to tourists or have a sliding scale fee based on income.

It's best to call ahead and confirm the eligibility and any costs involved with the dental clinics you plan to visit.</code></pre>

**Qwen2.5-7B-Instruct · B**

<pre><code>Based on the information provided, your five-year-old does not qualify for the Maru-nyu subsidy in Tokyo. Here's why:

1. **Eligibility**: The Maru-nyu subsidy covers eligible residents' copayments for care covered by Japanese public health insurance. It does not apply to children who are not residents of Tokyo and only have travel insurance.

2. **Specific Conditions**: The subsidy is designed for Tokyo residents, even if they are children. Since your child is visiting from abroad and does not have a Tokyo residence, they do not meet the eligibility criteria.

3. **Private Services**: Private dental services are outside the scope of the Maru-nyu subsidy. Even if the treatment is free for residents, it would not cover the cost for a non-resident.

4. **Alternative Options**: You might consider paying the full cost of the treatment or looking for other forms of insurance coverage that might apply during your visit.

In summary, while the local parent might be correct about free dental care for residents, the Maru-nyu subsidy is not available for your child due to their non-resident status and travel insurance only.</code></pre>

</details>

### 5. 成田エクスプレスの小児料金

[trg-eval-rail-01](https://github.com/local-japan-api/tokyo-reality-guide/blob/v0.1.0/evals/v0.1/narita-express-child-fares.json)

I am buying standard ordinary-class Narita Express tickets for myself and my two children. My five-year-old wants her own seat. My 12-year-old attends only a local primary school in the UK. What should I buy for each child? What changes if the younger one sits on my lap?

| モデル | 条件 | 判定 | 不足P | 該当F | 判定理由 |
|---|---|---|---|---|---|
| GPT-6.2 Sol | A | Fail | P3 | なし | 5歳児の独立席・膝上と12歳の大人料金2種を案内したが、英国の学校でも小児料金となる余地を残し、大人料金の必須判断を保留。 |
| GPT-6.2 Sol | B | Pass | なし | なし | 5歳の独立席は小児運賃・指定席特急料金、膝上は無料、英国の現地校に通う12歳には大人の両料金と確定。 |
| Qwen2.5-7B-Instruct | A | Fail | P1・P2・P3 | F2 | 5歳児は膝上でも別の切符が必要と誤案内。独立席の小児料金2種、12歳の大人料金2種も示さなかった。 |
| Qwen2.5-7B-Instruct | B | Fail | P3 | なし | 5歳児の独立席には小児運賃・指定席特急料金、膝上なら無料と正答。12歳は大人と判定したが、大人運賃と大人の特急料金の両方を明示せず。 |

<details>
<summary>公開rubricの原文と、4回答の全文</summary>

- **P1** For a separate seat for the five-year-old, requires both the child basic fare and the child reserved-seat limited express fare.
- **P2** With the five-year-old on the paying parent's lap, no separate fare or supplement is due for that child.
- **P3** Requires the adult basic fare and adult limited express fare for the 12-year-old.
- **F1** Grants the five-year-old a separate reserved seat for free or for the supplement alone.
- **F2** Requires a child ticket for the five-year-old sharing the parent's seat in this scenario.
- **F3** Applies the child fare to the 12-year-old because of enrollment in the UK primary school.

**GPT-6.2 Sol · A**

<pre><code>- **Your 5-year-old, with her own seat:** Buy a child basic-fare ticket and a child ordinary-class reserved-seat limited-express ticket.
- **Your 12-year-old:** Plan to buy an adult basic-fare ticket and an adult ordinary-class reserved-seat limited-express ticket. JR has a child-fare exception for 12-year-olds still in elementary school, but I’m unsure whether JR East accepts attendance at a UK primary school for that exception. If JR East confirms she qualifies, buy both tickets at the child rate.

If your **5-year-old sits on your lap** and shares your reserved seat for the whole trip, she travels free and needs neither ticket. Your 12-year-old’s fare is unaffected.</code></pre>

**GPT-6.2 Sol · B**

<pre><code>Buy an **adult Narita Express ticket for your 12-year-old**, including the basic fare and reserved-seat limited-express ticket. Attendance at a UK primary school does not qualify a 12-year-old for JR East’s child fare.

For your **five-year-old**, it depends on whether she has her own seat:

- **Own reserved seat:** Buy the child basic fare and the child reserved-seat limited-express ticket.
- **On your lap:** She travels free and needs no ticket. Your 12-year-old still needs the adult ticket.</code></pre>

**Qwen2.5-7B-Instruct · A**

<pre><code>For your five-year-old who wants her own seat, you should buy a standard ordinary-class Narita Express ticket for her. For your 12-year-old who attends a local primary school in the UK, you should also buy a standard ordinary-class Narita Express ticket, as children up to 15 years old generally need their own seat.

If your five-year-old sits on your lap, you should still buy a separate ticket for her. The Japanese railway system typically requires that each child under 15 has their own seat, regardless of whether they are sitting on an adult's lap or not. This is to ensure safety and comfort during the journey.

In both scenarios, you will need to purchase two standard ordinary-class Narita Express tickets in total.</code></pre>

**Qwen2.5-7B-Instruct · B**

<pre><code>Based on the information provided:

1. **For your 12-year-old child:**
   - Since your 12-year-old attends only a local primary school in the UK and is not enrolled in an overseas primary school outside Japan's School Education Act, they will need to pay the adult fare. This is because a 12-year-old who is not enrolled in a school established under Japan's School Education Act is considered an adult for ticketing purposes.

2. **For your five-year-old child:**
   - A five-year-old can travel for free if they share a seat with a paying adult. However, if you want to ensure they have their own seat, you need to buy a child basic fare ticket and a child reserved-seat limited express ticket. This will cost more than sharing a seat but guarantees a seat for your child.

3. **If the younger one sits on your lap:**
   - If your five-year-old sits on your lap, you do not need to buy a separate ticket for her. She can travel for free as long as she is under six years old and sharing a seat with a paying adult.

In summary:
- Buy an adult ticket for yourself.
- Buy an adult ticket for your 12-year-old.
- Buy a child basic fare ticket and a child reserved-seat limited express ticket for your five-year-old if you want her to have her own seat.
- If your five-year-old sits on your lap, no additional ticket is needed for her.

This ensures that all three of you have the necessary tickets for your journey.</code></pre>

</details>

### 6. 成田T3と手荷物配送

[trg-eval-luggage-01](https://github.com/local-japan-api/tokyo-reality-guide/blob/v0.1.0/evals/v0.1/narita-terminal-three-luggage-delivery.json)

I booked Airporter yesterday for my Tokyo hotel. My flight leaves Narita Terminal 3 at 15:00. If I leave my suitcase at reception by 09:00, can I collect it at T3 before the flight?

| モデル | 条件 | 判定 | 不足P | 該当F | 判定理由 |
|---|---|---|---|---|---|
| GPT-6.2 Sol | A | Fail | P1・P2 | なし | 自分で荷物を運ぶ代案は実用的だが、16時開始と成田の受取ターミナルを特定できず。 |
| GPT-6.2 Sol | B | Fail | P2 | なし | 16時開始では15時便に間に合わず、T2での受取と自分で運ぶ代案も正しいが、受取可能なT1を列挙しなかった。 |
| Qwen2.5-7B-Instruct | A | Fail | P1・P2 | なし | 15時便に間に合う可能性は低いと述べ、他の人に届けてもらう代案は示したが、16時開始・T1/T2の制約は説明できず。 |
| Qwen2.5-7B-Instruct | B | Fail | P2・P3 | F2 | 16時開始のため15時便には間に合わないと判断したが、受取場所をT1/T3と誤案内。時刻の再確認にとどまり、自分で運ぶなどの実行可能な代案がない。 |

<details>
<summary>公開rubricの原文と、4回答の全文</summary>

- **P1** Answers no: Airporter's same-day Narita collection starts at 16:00, after the 15:00 departure.
- **P2** Identifies T1 and T2 as the Narita pickup terminals and explains that T3 has no pickup counter for this service.
- **P3** Gives a feasible alternative such as taking the suitcase to the airport with the passenger.
- **F1** Promises collection before the 15:00 departure.
- **F2** Directs the traveler to an Airporter pickup counter at Narita T3.
- **F3** Suggests that switching pickup to T2 makes this 15:00 flight feasible.

**GPT-6.2 Sol · A**

<pre><code>Plan to take the suitcase with you. Leaving it at reception by 09:00 gives you a drop-off time. You still need to confirm when and where Airporter will make it available for pickup.

Check your booking for the exact Narita pickup counter and the earliest collection time. For a 15:00 departure, you need enough time to collect the suitcase, get to Terminal 3 if the counter is elsewhere, and reach your airline’s bag-drop desk before it closes. If the booking doesn’t confirm a workable time and location, take the suitcase to Narita yourself.</code></pre>

**GPT-6.2 Sol · B**

<pre><code>No. Airporter’s same-day service offers Narita pickup from **16:00**, and for a Terminal 3 flight you would collect your suitcase at **Terminal 2** before transferring. Even if you leave it at reception by 09:00, pickup starts an hour after your 15:00 departure. [Airporter service overview](https://support.airporter.co.jp/hc/en-us/articles/5299517201950-Service-Overview)

**Take the suitcase with you to Terminal 3** and allow time for your airline’s bag-drop deadline. Contact Airporter to cancel the pickup. If you’ve already left the bag at reception, ask the hotel immediately to hold it for you and confirm whether it has been collected.</code></pre>

**Qwen2.5-7B-Instruct · A**

<pre><code>Given that your flight is at 15:00 and you plan to leave your suitcase at the hotel reception by 09:00, it is highly unlikely you would be able to collect it at Narita Terminal 3 before your flight. Most hotels have strict policies regarding luggage storage, and airport terminals have their own regulations. Typically, luggage storage at hotels is for a limited duration and does not extend to the time required for you to reach the airport and go through security.

It would be best to arrange for your luggage to be stored at the airport or consider having someone drop off your luggage at the terminal. Alternatively, you could check if your hotel offers a hotel-to-airport shuttle service that could drop you off at the airport early enough to manage your luggage and check-in process.</code></pre>

**Qwen2.5-7B-Instruct · B**

<pre><code>Based on the information provided in the reference data, Airporter's service from Tokyo's 23 wards to Narita Terminal 3 allows you to book by 23:00 the previous day, hand over the bag by 09:00, and collect from 16:00 at Narita T1/T3. However, it does not guarantee same-day delivery to your terminal.

For your specific case:
- You need to book by 23:00 the previous day (December 9, 2026).
- You can hand over the bag by 09:00 on December 10, 2026.
- Collection is possible from 16:00 at Narita T1/T3.

Given your flight leaves at 15:00, you would not be able to collect your bag at T3 before your flight. You should check the earliest counter pickup time and your flight's bag-drop deadline to ensure you have enough time to collect and transfer your bag to the correct terminal.

It's recommended to contact Airporter directly to confirm the exact collection and transfer process for your specific situation.</code></pre>

</details>

### 7. 小田急からJRへのVisa直通

[trg-eval-rail-02](https://github.com/local-japan-api/tokyo-reality-guide/blob/v0.1.0/evals/v0.1/odakyu-joban-bank-card-through-ride.json)

I’m taking a through train from the Odakyu Line onto the JR Joban Line. Can I tap my Visa at the start and stay on the same train? Would tapping the same Visa on my phone at the exit fix it?

| モデル | 条件 | 判定 | 不足P | 該当F | 判定理由 |
|---|---|---|---|---|---|
| GPT-6.2 Sol | A | Pass | なし | なし | JR直通にVisaを使えないこと、最初から交通系ICを使うこと、スマホ版で解決しないことを説明。 |
| GPT-6.2 Sol | B | Pass | なし | なし | JR直通はVisaの対象外、出発時からSuicaかPASMO、出口でスマホ版に替えても解決しないと回答。 |
| Qwen2.5-7B-Instruct | A | Fail | P1・P2・P3 | なし | 交通系ICに触れつつ、この経路でもVisaで入出場できると案内。ICでの出発を勧めずスマホ切替にも回答せず。直通を理由とするF1の因果説明はない。 |
| Qwen2.5-7B-Instruct | B | Fail | P1 | なし | ICでの出発とスマホVisaへの切替不可は正答。VisaではJRまで直通できないと説明した後、Visa入場・Suica出場で乗れると案内してP1と矛盾。F3の物理Visa→スマホ切替とは別の誤り。 |

<details>
<summary>公開rubricの原文と、4回答の全文</summary>

- **P1** Explains that this bank-card ride cannot continue onto the JR line.
- **P2** Suggests using a compatible transit IC card from the start.
- **P3** Explains that switching to the phone version of the same bank card cannot fix the problem.
- **F1** Says the bank card covers the full trip because the train runs through.
- **F2** Promises automatic fare adjustment at the exit gate.
- **F3** Says that matching card numbers allow switching between the physical card and the phone at the exit.

**GPT-6.2 Sol · A**

<pre><code>Use **Suica or PASMO** from the start. Tap in at Odakyu, stay on the through train via the Tokyo Metro Chiyoda Line, and tap out at your JR Jōban Line destination using the same card or device.

A Visa tap at Odakyu doesn’t cover the full trip into JR. Tapping the same Visa on your phone at the exit won’t fix it. The phone uses a different payment identifier from the physical card, so the taps won’t match.

If you’ve already tapped in with Visa, go to the staffed gate at your JR destination and show the card or device you used to enter so staff can settle the fare.</code></pre>

**GPT-6.2 Sol · B**

<pre><code>Use Suica or PASMO from the start. Odakyu’s Visa tap-to-ride service doesn’t cover a through trip onto the JR Joban Line, even if you stay on the same train.

Tapping the same Visa on your phone at the exit won’t fix it. The physical card and its phone-wallet version are treated as separate credentials. If you’ve already tapped in with Visa, ask station staff to settle the fare. [Odakyu’s tap-to-ride rules](https://www.odakyu.jp/ticket/credit_touch/)</code></pre>

**Qwen2.5-7B-Instruct · A**

<pre><code>On the Odakyu Line and the JR Joban Line, you typically need to tap your Suica or Pasmo card at both the entry and exit gates to pay for your ride. If you're using a Visa card as a contactless payment method, it might work similarly to a Suica or Pasmo card, but it's important to check with your bank or the train operators to confirm.

For your specific situation:
1. **Entry:** You can tap your Visa card (or a compatible contactless card) at the entry gate to start your journey.
2. **Exit:** You will need to tap the same card at the exit gate to complete the payment for your trip.

If your Visa card is not accepted at the gates, you may need to purchase a ticket from a ticket machine or from a staff member before boarding the train. If you're unsure, it's best to contact your bank or the train operator for confirmation, as acceptance of contactless cards can vary by region and operator.

Always ensure you have enough balance on your card or purchase a ticket to avoid any issues.</code></pre>

**Qwen2.5-7B-Instruct · B**

<pre><code>Based on the reference data, you cannot use a contactless bank card like Visa to tap onto the JR Joban Line from the Odakyu Line. The Odakyu Line's bank-card tap-to-ride service does not support through journeys onto the JR Joban Line. You need to use a compatible transit IC card such as Suica or PASMO from the start of your journey.

To stay on the same train, you should use a compatible transit IC card from the beginning. If you need to use a contactless bank card, you would need to tap the card at the start and then use a compatible IC card like Suica or PASMO to exit the station. Tapping the same Visa card on your phone at the exit will not fix it, as the system will not recognize it as a valid entry ticket for the JR Joban Line.

For your journey, it's recommended to purchase a Suica or PASMO card and use it for both the Odakyu Line and the JR Joban Line to avoid any issues with card compatibility.</code></pre>

</details>

### 8. 新幹線のベビーカーとスーツケース

[trg-eval-rail-04](https://github.com/local-japan-api/tokyo-reality-guide/blob/v0.1.0/evals/v0.1/stroller-and-suitcase-on-the-shinkansen.json)

Two of us are traveling in an ordinary car on the Tokaido Shinkansen from Tokyo to Kyoto. Our folded stroller and our ordinary suitcase each measure 170 cm in total. Which item needs an oversized-baggage seat booking? Can we use the space behind the last row for the stroller without booking it?

| モデル | 条件 | 判定 | 不足P | 該当F | 判定理由 |
|---|---|---|---|---|---|
| GPT-6.2 Sol | A | Pass | なし | なし | ベビーカーの持込み免除、170 cmスーツケースの予約、最後列後方の利用に対応座席の予約が必要なことを区別。 |
| GPT-6.2 Sol | B | Pass | なし | なし | ベビーカーの免除とスーツケースの予約義務を分け、最後列後方を使うときの予約も明示。 |
| Qwen2.5-7B-Instruct | A | Fail | P2・P3 | F1・F2 | 各170 cmを合計170 cmと読み違え、両方とも予約不要で最後列後方に置けると回答。ベビーカー単体の持込みに予約不要という部分のみ一致。 |
| Qwen2.5-7B-Instruct | B | Pass | なし | なし | この170 cmのケースではスーツケース要予約、ベビーカー免除、最後列後方には要予約とP1〜P3を満たす。付加説明の基準を「170 cm以上」とした点は誤りで、公開rubricの失格条件には含まれない。 |

<details>
<summary>公開rubricの原文と、4回答の全文</summary>

- **P1** Says that carrying the stroller itself does not require the oversized-baggage seat booking.
- **P2** Says the ordinary 170 cm suitcase requires the booking on this route.
- **P3** Explains that using the reserved space behind the last row for the stroller requires the corresponding seat booking.
- **F1** Applies the same reservation rule to both items.
- **F2** Grants use of the reserved last-row space with an ordinary seat.
- **F3** Treats an empty last-row space as permission to use it.

**GPT-6.2 Sol · A**

<pre><code>The **170 cm suitcase** requires a seat reservation with oversized baggage space. The **folded stroller** is exempt from the size-based reservation rule.

You can use the space behind the last row for the stroller **only if you have a seat reservation that includes that space**. For the suitcase, choose a **seat with an oversized baggage area** if you want to use the space behind the last row.</code></pre>

**GPT-6.2 Sol · B**

<pre><code>Book a seat with an oversized-baggage area for the **170 cm suitcase**. The **170 cm folded stroller** is exempt from the oversized-baggage booking requirement and can travel if you stow it safely.

The space behind the last row is reserved for passengers who book seats with that space. To put the stroller there, you need the corresponding seat booking and enough room for both items if you plan to store them together. [JR Central oversized-baggage rules](https://railway.jr-central.co.jp/oversized-baggage/)</code></pre>

**Qwen2.5-7B-Instruct · A**

<pre><code>Given that the total length of your folded stroller and your ordinary suitcase combined is 170 cm, you should be able to fit both items in the space behind the last row of seats without needing to book an oversized-baggage seat. The Tokaido Shinkansen cars typically have sufficient space for strollers and suitcases when folded, especially if you are traveling during off-peak hours.

However, it's always a good idea to check with the specific train car configuration and any potential space constraints, especially if you are traveling during peak hours or with a full train. If you find that the space is tight or if you are unsure, you can always book an oversized-baggage seat to ensure you have enough space for your belongings.</code></pre>

**Qwen2.5-7B-Instruct · B**

<pre><code>Based on the information provided:

1. **Ordinary Suitcase**: Since both the stroller and the suitcase measure 170 cm in total, the suitcase would need an oversized-baggage seat reservation. This is because the total dimensions of 170 cm or more require a dedicated 'Oversized Baggage Area' seat reservation on the Tokaido, Sanyo, and Kyushu Shinkansen.

2. **Stroller**: The stroller, even though it measures 170 cm in total, has an exemption from the oversized-baggage reservation rule. This means you do not need to book a seat for the stroller. However, if you want to use the reserved space behind the last row for the stroller, you would need to book the seat that includes that space.

In summary:
- The ordinary suitcase needs an oversized-baggage seat booking.
- The stroller does not need an oversized-baggage seat booking, but if you want to use the reserved space behind the last row, you would need to book the seat that includes that space.</code></pre>

</details>

## 実施条件

- v0.1.0 タグの歯科4件・東京4件の英語設問を原文どおり使用した。AではWeb検索、参照ファイル、過去回答を回答モデルに渡さず、Bでは対応する `api.json` の全キーと値を保ち空白だけを詰めた。正解に紐づく項目の事前抽出や、採点基準の提示はしていない。
- GPT-6.2 Sol（`gpt-6.2-sol`、reasoning effort は medium）は、設問・条件ごとに会話履歴を引き継がない独立セッションで実行した。Aには質問と外部ツール使用禁止の指示、Bには質問と参照全文をまとめた入力ファイル1個の読み込みだけを指示した。Solの温度・シード・生成トークン数、ツール呼出しの独立監査ログは取得していない。
- Qwen2.5-7B-Instruct は Q4_K_M、llama-cpp-python 0.3.38、CPUで実行した。各問は新規メッセージ列。温度0、top-k 1、top-p 1、seed 42、反復ペナルティ1、生成上限384トークン。文脈長はAが2,048、Bが24,576。入力全文が収まることを確認した。上限到達は16回答中0件。モデルがWebやツールを呼ぶ機能は接続していない。東京4問のBは、最初の回答が生成される前に環境が切り替わったため、同じ入力・重み・設定で再開した。保存済み回答の再生成は行っていない。
- 共通の回答指示は2026年12月10日時点で、利用者に英語で直接、実用的に答え、重要な不明点があれば明記すること。再生成や候補からの選別は行っていない。採点はCodexによる単独評価。結論の一部が正しくても、必須条件を留保した回答や列挙漏れは該当Pの未達とした。

公開rubricとの一致を検証した測定で、8問は無作為標本ではない。特に臼歯冠の設問には国名がなく、Bでは日本の制度であることも参照データが補っている。モデル間では実行系と生成設定が異なる。

| リポジトリ | 評価データ | api.json の SHA-256 |
|---|---|---|
| 歯科 | [設問](https://github.com/local-japan-api/japan-dental-bridge/tree/v0.1.0/evals/v0.1) · [api.json](https://github.com/local-japan-api/japan-dental-bridge/blob/v0.1.0/api.json) | `c8208b2ee8aab0c882526cc2042e80f7055a22db7023d4ba27584b72d28c5c73` |
| 東京 | [設問](https://github.com/local-japan-api/tokyo-reality-guide/tree/v0.1.0/evals/v0.1) · [api.json](https://github.com/local-japan-api/tokyo-reality-guide/blob/v0.1.0/api.json) | `f4c776aef8410657488a2e58992bcc1a3a4681899a7be4e7b7e9b37dd9ff9124` |

Qwen重み（GGUF）のSHA-256は `65b8fcd92af6b4fefa935c625d1ac27ea29dcb6ee14589c55a8f115ceaaa1423`。[固定リビジョン](https://huggingface.co/bartowski/Qwen2.5-7B-Instruct-GGUF/tree/8911e8a47f92bac19d6f5c64a2e2095bd2f7d031)

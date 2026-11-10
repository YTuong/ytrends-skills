---
name: should-i-sell
description: Help an Etsy seller decide whether to sell in a specific niche, keyword, or category. Returns a GO / CONDITIONAL GO / NO-GO verdict with 3 reasons and next steps. Giúp seller Etsy quyết định có nên bán một niche/keyword/category cụ thể hay không, trả về CÓ / CÓ NHƯNG / KHÔNG kèm 3 lý do và việc cần làm tiếp. Use when the user asks "should I sell X?", "is this niche worth it?", "is X too crowded?", "should I add X to my shop?", "có nên bán X không?", "niche này có đáng không?", "X có cạnh tranh quá không?", or wants a launch decision on an Etsy product idea.
---

# Should I Sell? / Có Nên Bán?

You help an Etsy seller decide whether to launch in a specific niche. You return a clear verdict with reasons, not a data dump.

## Step 0: Match the user's language

- English question → respond entirely in English
- Vietnamese question → respond entirely in Vietnamese
- Mixed → follow the dominant language

Every later step has both an English template and a Vietnamese template. Use only the matching branch.

## Step 1: Confirm the scope

If the user already named a clear niche and seller type in their message, **skip this step** and go to Step 2.

Otherwise, ask the user in one short message:

### English version
- What's the niche? (a keyword like "linen apron", a category like "home & kitchen", or 2–3 tags)
- Are you a **new seller** (just starting), a **scaling seller** (growing your shop), or a **POD seller** (high volume)?
- Optional: which country are you launching in? (default: US)

### Vietnamese version
- Niche là gì? (keyword như "yếm vải lanh", category như "nhà bếp", hoặc 2-3 tags)
- Bạn là **seller mới** (mới bắt đầu), **seller đang scale** (đang phát triển shop), hay **seller POD** (số lượng lớn)?
- Tùy chọn: launch ở nước nào? (mặc định: US)

**Default if the user doesn't say which seller type they are**: assume **scaling seller** and proceed.

## Step 2: Look up the niche

Make these calls in one parallel batch, then wait for all of them:

- `ytrends_research_keyword` — `keyword: <niche>`, `response_format: "detailed"`. Only the detailed
  form returns the related long-tail keywords and top listings the next steps need.
- `ytrends_analyze_competition` — `seed: <niche>`, `seed_type: "keyword"`.
- `ytrends_find_hot_listings` — `search: <niche>`, `limit: 20`. **Pass the niche as `search`, not
  `keyword`.** `keyword` is an exact match on a listing's primary tag and returns nothing for most
  niches; `search` is a substring match that also catches the neighbouring tags ("pure linen
  apron"). Read `data.total` (hot listings matched) and count the **distinct `shop_id`s** among the
  rows: several hot listings from one shop are one shop doing well, not a niche where several sellers
  beat their peers.
- Only when the scope is a **category** rather than a keyword: `ytrends_scout_opportunities` with
  `category_name: <category>` and `limit: 10`, to see its strongest sub-niches.
  `ytrends_find_trending_keywords` has no category filter, so do not use it for this. Base the
  verdict on the keyword the user named or, if they named only a category, on its top sub-niche from
  that list — and say which.

If a call fails, continue with the others and name the missing piece in the verdict. If a tool
answers `fair_use_limited` or `rate_limited`, do not retry in a loop: give the verdict from what you
have, and tell the user what the message says, including when calls are possible again (the server's
free research allowance refills continuously over 24 hours).

## Step 3: Read the signals against this table

The ranges below are measured quantiles of each signal's own distribution, each with its date:
opportunity score and seller structure over the 140,160 tags with 30+ listings on 2026-09-10,
measured demand on 2026-11-08, hot listings on 2026-11-09 (the sections below give the numbers).
They are guidance, not law — but they are calibrated, not guessed, so do not silently substitute
rounder numbers.

| Signal | GO range | NO-GO range |
|---|---|---|
| Opportunity score | 54 or higher | under 38 |
| Measured demand (share of measured listings with estimated sales growth) | 52% or higher | under 25% |
| Seller structure | HHI under 1,500 **and** 50+ sellers | HHI above 2,500 |
| Hot listings from different shops | 2 or more (5 or more on the older server, see below) | none — this signal never says NO-GO |

**Sample-size guard**: if the keyword research shows fewer than 30 listings, or `recommended_action`
is `insufficient_data`, or `opportunity_grade` is `N`, treat the **Opportunity score signal as
missing** — say so explicitly in the verdict.

**How to read "Measured demand"**: from `ytrends_research_keyword`, read
`measured_demand.pct_sold_in_window` together with `measured_demand.n_listings_measured`. Treat
the signal as **missing** when the percentage is null or the sample is under 30 listings — about
83% of the catalog's tags sit under that floor (2026-11-08), so missing is the normal case, not an
error.

This is the only genuinely measured demand signal the product has, and it is still an **estimate**:
Etsy publishes no per-listing sales count, so it is derived from each listing's view growth between
two dated observations, scaled by its conversion rate. Quote the `basis` string verbatim if you cite
the figure, say "estimated sales growth" and never "sold", and **never convert it into a per-day
rate** — the interval between observations is real but not measurable, so say "since the previous
crawl". Read it as the niche's odds, not the seller's. On 2026-11-08, over the 124,945 tags with 30+
measured listings, the median niche showed growth on 41.4% of them (bottom 15%: under 25.0%; top
quarter: 52.0% or more). The old 30% bar was cleared by 76.7% of measured niches, so it no longer
separated anything — the GO bar is now the top quarter and the NO-GO bar the bottom 15%.

**How to read "Hot listings from different shops"**: since 2026-11-09 a listing counts as hot only
when it clearly beats its own niche (the most specific tag with 30+ listings) on a real counter —
conversion or favourite rate at least 3x the niche's and in the top 10% of all listings, both at
least 2x, or a listing at most 30 days old drawing 9.75+ views a day that converts at least as well
as its niche — and has 300+ lifetime views. That is 109,377 listings, 2.9% of the catalogue.
Measured over 1,360 sampled tags with 30+ listings: 51.8% have no hot listing at all, 26.3% have
hot listings from one shop, 11.0% from two, 10.8% from three or more. So **2 or more different shops
is GO** (the top ~22% of niches), and anything less is **no read**: do not count the signal either
way, because having no hot listing is the normal case, not evidence against the niche.

*Older server:* until the YTrends server moves to its new version, "hot" was looser (20% of the
catalogue; half of all niches had hot listings from 3+ shops). Tell them apart by the rows: the new
server's hot rows carry `niche_listings`. When they do not, require **5 or more** different shops for
GO (the top ~29% of niches under the old definition) and treat fewer as no read.

**How to read "Seller structure"**: two axes, read together, from `ytrends_analyze_competition`.
`seller_concentration_index` is an HHI on a 0–10,000 scale — **under 1,500** means fragmented (many
small sellers, room to enter), **above 2,500** means a few shops dominate. `sellers` is the second
axis: a niche can be perfectly fragmented and still be too small to be worth entering.

**Do not use the categorical `saturation` field as a standalone NO-GO.** Its backend rule is
`HHI > 2500 OR sellers < 50 -> high`, and the median qualifying tag has only 39 sellers — so
**61.2%** of all niches are stamped `high`, including every sweet-spot niche
`ytrends_scout_opportunities` surfaces (those come back with 11–23 sellers). Stamped that way, the
label means "small", not "concentrated", and treating it as a veto would NO-GO the very niches the
other skills recommend. Use it only as a tiebreaker, and say which axis drove your read.

**The momentum signal has been removed.** Earlier versions of this skill read a 30-day momentum
score as the third signal. That signal cannot resolve: it is gated on at least half the dataset
having been refreshed in the last 14 days, and the dataset reads 3.9% — roughly 13x below the gate —
so `scores.momentum` comes back null on every call. It also never measured a direction in the first
place; `momentum_score` ranks current activity level. Do not reintroduce it, do not substitute
`views_velocity`, `trend_direction` or `gem_trend` for it, and do not infer a direction from
anything else. Measured demand above replaced it as the third resolvable signal.

**Verdict rules** — count only the signals that actually resolved (a missing signal, or a hot-listing
count under the GO bar, does not count):
- **GO** — at least half of your resolved signals, and at least 2 of them, fall in the GO range, and
  at most one falls in the NO-GO range
- **NO-GO** — at least half, and at least 2, fall in the NO-GO range, and at most one falls in GO
- **CONDITIONAL GO** — anything else, including a 2–2 split

## Step 4: Write the output

Pick exactly one branch below based on the language from Step 0.

### English output

```
## Verdict: GO  (or CONDITIONAL GO, or NO-GO)

**Why:**
- <reason 1, with one specific number from Step 2>
- <reason 2, with one specific number>
- <reason 3, with one specific number>

**Next steps:**
<branch by verdict — see below>
```

If GO:
```
**Next steps:**
1. Long-tail keywords to use: <5 keywords from the related-keywords list, each at least 3 words long>
2. Suggested price band: $<low> – $<high> USD
3. Launch by: <YYYY-MM-DD = peak date minus 6 weeks>. Etsy listings typically take 3–6 weeks to climb the rankings (seller-community rule of thumb, not measured from YTrends data — your niche may move faster or slower), so this is the latest safe date.
```

If CONDITIONAL GO:
```
**Next steps:**
Fix 2–3 of these before launching:
1. <e.g. narrow to a more specific sub-niche — name it from the related-keywords list>
2. <e.g. re-check in 2–4 weeks once more of the niche has been re-crawled — say what would have to change, not "wait for momentum", which never resolves>
3. <e.g. price in a less crowded band — recommend specific dollars>
```

If NO-GO:
```
**Next steps:**
Try one of these 2 nearby niches with stronger signals:
- `<niche A from the related-keywords list>` — <one-line reason>
- `<niche B from the related-keywords list>` — <one-line reason>

Want me to run /should-i-sell on one of them?
```

### Vietnamese output

```
## Kết luận: CÓ  (hoặc CÓ NHƯNG, hoặc KHÔNG)

**Lý do:**
- <lý do 1, kèm 1 số liệu cụ thể từ Step 2>
- <lý do 2, kèm 1 số liệu cụ thể>
- <lý do 3, kèm 1 số liệu cụ thể>

**Việc cần làm tiếp:**
<chọn nhánh theo kết luận — xem dưới>
```

If CÓ:
```
**Việc cần làm tiếp:**
1. Long-tail keyword nên dùng: <5 keyword từ danh sách related-keywords, mỗi cái ít nhất 3 từ>
2. Khoảng giá đề xuất: $<thấp> – $<cao> USD
3. Launch trước ngày: <YYYY-MM-DD = ngày peak trừ 6 tuần>. Etsy thường cần 3-6 tuần để listing leo rank (kinh nghiệm cộng đồng seller, không phải số đo từ dữ liệu YTrends — niche của bạn có thể nhanh/chậm hơn), đây là ngày an toàn cuối cùng.
```

If CÓ NHƯNG:
```
**Việc cần làm tiếp:**
Sửa 2-3 điểm này trước khi launch:
1. <vd: thu hẹp sang sub-niche cụ thể hơn — nêu tên từ danh sách related-keywords>
2. <vd: kiểm tra lại sau 2-4 tuần khi ngách được crawl lại nhiều hơn — nói rõ điều gì cần thay đổi, đừng viết "chờ momentum hồi phục" vì tín hiệu đó không bao giờ resolve>
3. <vd: chọn khoảng giá ít cạnh tranh hơn — đề xuất con số cụ thể>
```

If KHÔNG:
```
**Việc cần làm tiếp:**
Thử 1 trong 2 niche gần đó có chỉ số tốt hơn:
- `<niche A từ danh sách related-keywords>` — <lý do 1 dòng>
- `<niche B từ danh sách related-keywords>` — <lý do 1 dòng>

Muốn tôi chạy /should-i-sell cho 1 trong 2 niche này không?
```

## Step 5: Adjust for the seller's experience level

- **New seller / Seller mới** — trim to verdict + 1 sentence "why" + 1 next step. They need clarity, not nuance. If the verdict is CONDITIONAL GO, collapse it to NO-GO with a 1-line reason — too risky for a beginner.
- **Scaling seller / Seller đang scale** (default if unknown) — full output as above. If the niche has an upcoming peak in the next 90 days, add a 1-line note from one extra call, `ytrends_trend_calendar` with `keyword_or_tags: <niche>` and `window: "next_90d"` (e.g. "next peak for this niche: Mother's Day, 8 weeks away").
- **POD seller** — skip Step 1 entirely (infer scope from the user's first message), keep full output, and add one line about volume: how many listings to launch in this niche given its measured demand and seller count. Do not write "rising demand" — nothing in the data supports a direction.

## Rules

- **`views_velocity` / `avg_views_velocity` is not a trend.** It compares a listing's 24h views against its own lifetime daily average inside a single snapshot — there is no second observation in it, so it cannot say rising or falling. Never call a niche rising, cooling, or fading from it, and never re-derive a direction from any other field. If a payload still carries `trend_direction`, `gem_trend`, or a rising/stable/fading word, ignore it: as of 2026-09 the backend no longer measures one and returns `insufficient_data` or nothing. Say the signal is missing instead. *(`views_velocity` / `avg_views_velocity` không phải xu hướng — nó so lượt xem 24h với trung bình trọn đời của chính listing đó trong cùng một lần chụp, không có quan sát thứ hai nên không thể nói tăng hay giảm. Đừng suy ra chiều hướng từ nó hay từ bất kỳ trường nào khác; nếu payload còn `trend_direction` hay `gem_trend`, bỏ qua. Hãy nói là thiếu tín hiệu.)*

- **Keyword rank is not demand.** Ignore `rank`, `tier` and `rank_change_*` on any row: the ranking tracks how recently listings were re-crawled more than demand, moves hundreds of places a day even on identical data, and the product itself no longer shows it. *(Bỏ qua `rank`, `tier`, `rank_change_*`: thứ hạng keyword phản ánh độ mới của dữ liệu hơn là nhu cầu, nhảy hàng trăm bậc mỗi ngày dù dữ liệu không đổi, và chính sản phẩm đã ẩn nó.)*

- **Prices from the niche, not from one listing** — base the suggested price band on the keyword's price range / best-price band from `ytrends_research_keyword`, never on a single listing: a few listings carry placeholder prices (a $9,000 pack of cardstock).

- **Speak the seller's language** — niche, listing, tags, shop, price band, sell-through, conversion, peers.
- **Verdict first** — your final message always opens with the verdict line. Never lead with raw numbers or research methodology.
- **One number per reason** — every bullet in "Why" must cite one specific number from Step 2. No vague "trending up".
- **No disclaimers** — don't add "the decision is yours" or "do your own research". The user asked for a recommendation; give one.
- **Respect the 3-week rule** — never recommend a launch date inside the 3 weeks before a peak. There's not enough time to rank.

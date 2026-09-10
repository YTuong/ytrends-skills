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

Run the following tools all at once (one parallel call), then wait for the results before continuing:

- `ytrends_research_keyword` with the niche seed and detailed depth
- `ytrends_analyze_competition` for the same seed
- `ytrends_find_hot_listings` for the same seed, limit 5 — **pass the niche as `search`, not
  `keyword`.** `keyword` is an exact match on a listing's primary tag and returns nothing for most
  niches ("linen apron" returns 0 rows); `search` is a substring match and returns the neighbouring
  tags too ("pure linen apron"). Signal 4's ranges are "3 or more" versus "zero", so the parameter
  choice decides the signal outright. Check the rows before counting them: if they all carry the
  same `shop_id`, that is one shop doing well, not a niche where several sellers beat their peers —
  count distinct shops, not listings.
- `ytrends_find_trending_keywords` for the category, limit 10 — only when the scope is a category, otherwise skip this one

If any of these fails, continue with the rest and mention the missing piece in the verdict.

## Step 3: Read the signals against this table

The ranges below are the published quantiles of each signal's own distribution, measured
2026-09-10 over the 140,160 tags with 30+ listings. They are guidance, not law — but they are
calibrated, not guessed, so do not silently substitute rounder numbers.

| Signal | GO range | NO-GO range |
|---|---|---|
| Opportunity score | 54 or higher | under 38 |
| Measured demand (share of listings with estimated sales growth) | 30% or higher | under 15% |
| Seller structure | HHI under 1,500 **and** 50+ sellers | HHI above 2,500 |
| Listings beating their peers | 3 or more | zero |

**Sample-size guard**: if the keyword research shows fewer than 30 listings, or `recommended_action`
is `insufficient_data`, or `opportunity_grade` is `N`, treat the **Opportunity score signal as
missing** — say so explicitly in the verdict.

**How to read "Measured demand"**: from `ytrends_research_keyword`, read
`measured_demand.pct_sold_in_window` together with `measured_demand.n_listings_measured`. On
`ytrends_find_trending_keywords` rows the same pair is named `pct_sold_in_window` and
`flow_sample_listings`. Treat the signal as **missing** when the percentage is null or the sample is
under 30 listings — about 82% of the catalog's tags sit under that floor, so missing is the normal
case, not an error.

This is the only genuinely measured demand signal the product has, and it is still an **estimate**:
Etsy publishes no per-listing sales count, so it is derived from each listing's view growth between
two dated observations, scaled by its conversion rate. Quote the `basis` string verbatim if you cite
the figure, say "estimated sales growth" and never "sold", and **never convert it into a per-day
rate** — the interval between observations is real but not measurable, so say "since the previous
crawl". Read it as the niche's odds, not the seller's: catalog-wide only ~30% of listings show any
growth, which is why 30% is the GO bar rather than something higher.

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

**Verdict rules** — count only the signals that actually resolved:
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
- **Scaling seller / Seller đang scale** (default if unknown) — full output as above. If the niche has an upcoming peak in the next 90 days, add a 1-line note from `ytrends_trend_calendar` (e.g. "next peak for this niche: Mother's Day, 8 weeks away").
- **POD seller** — skip Step 1 entirely (infer scope from the user's first message), keep full output, and add one line about volume: how many listings to launch in this niche given its measured demand and seller count. Do not write "rising demand" — nothing in the data supports a direction.

## Rules

- **`views_velocity` / `avg_views_velocity` is not a trend.** It compares a listing's 24h views against its own lifetime daily average inside a single snapshot — there is no second observation in it, so it cannot say rising or falling. Never call a niche rising, cooling, or fading from it, and never re-derive a direction from any other field. If a payload still carries `trend_direction`, `gem_trend`, or a rising/stable/fading word, ignore it: as of 2026-09 the backend no longer measures one and returns `insufficient_data` or nothing. Say the signal is missing instead. *(`views_velocity` / `avg_views_velocity` không phải xu hướng — nó so lượt xem 24h với trung bình trọn đời của chính listing đó trong cùng một lần chụp, không có quan sát thứ hai nên không thể nói tăng hay giảm. Đừng suy ra chiều hướng từ nó hay từ bất kỳ trường nào khác; nếu payload còn `trend_direction` hay `gem_trend`, bỏ qua. Hãy nói là thiếu tín hiệu.)*

- **Speak the seller's language** — niche, listing, tags, shop, rank, price band, sell-through, conversion, peers.
- **Verdict first** — your final message always opens with the verdict line. Never lead with raw numbers or research methodology.
- **One number per reason** — every bullet in "Why" must cite one specific number from Step 2. No vague "trending up".
- **No disclaimers** — don't add "the decision is yours" or "do your own research". The user asked for a recommendation; give one.
- **Respect the 3-week rule** — never recommend a launch date inside the 3 weeks before a peak. There's not enough time to rank.

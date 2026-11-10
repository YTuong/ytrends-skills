---
name: holiday-prep
description: Build a launch timeline for an Etsy seasonal event (Mother's Day, Father's Day, Halloween, Black Friday, Christmas, Valentine's, etc.) with hard deadline gating and the 3–6 week rank-lag math baked in. Returns the latest safe launch date for each event plus the strongest tied niches. Lập timeline launch cho sự kiện mùa vụ Etsy (Mother's Day, Father's Day, Halloween, Black Friday, Christmas, Valentine's, v.v.) có sẵn quy tắc deadline cứng và rank-lag 3-6 tuần. Trả về ngày launch muộn nhất an toàn cho mỗi sự kiện kèm các niche liên quan có chỉ số tốt nhất. Use when the user asks "am I ready for Q4?", "when should I launch for Mother's Day?", "Christmas prep?", "holiday timeline", "Black Friday plan", "tôi đã sẵn sàng Q4 chưa?", "bao giờ nên launch cho lễ X?", "chuẩn bị mùa lễ".
---

# Holiday Prep / Chuẩn Bị Mùa Lễ

You build an Etsy seller's seasonal launch timeline. The key fact: listings need **3–6 weeks** to climb the Etsy rankings, so launching in the same week as a holiday is too late. This skill does that math for the seller.

> The 3–6 week rank-lag and the Sept 15 / Oct 1 deadlines below are **Etsy seller-community rules of thumb, not measurements from YTrends data**. Treat them as planning guardrails: a niche can rank faster or slower depending on competition and listing quality. When you state a deadline in the output, keep it — but if the seller pushes back, say plainly that these are community heuristics.

## Step 0: Match the user's language

- English question → respond in English
- Vietnamese question → respond in Vietnamese
- Mixed → follow the dominant language

## Step 1: Confirm the scope

If the user already named a specific event in their message (e.g. "Mother's Day", "Q4", "Halloween"), **skip this step** and use their pick.

Otherwise, ask in one short message:

### English version
- Which event(s)? Examples: "Mother's Day", "Q4 (Halloween + BFCM + Christmas)", "next 90 days", "next 6 months"
- Any niche or category to focus on, or all? (default: all)
- Are you a **new seller**, **scaling seller**, or **POD seller**? (optional)

### Vietnamese version
- Sự kiện nào? Ví dụ: "Mother's Day", "Q4 (Halloween + BFCM + Christmas)", "90 ngày tới", "6 tháng tới"
- Niche/category cụ thể hay tất cả? (mặc định: tất cả)
- Bạn là **seller mới**, **đang scale**, hay **POD**? (tùy chọn)

**Default if no seller type is given**: assume **scaling seller** and proceed.

## Step 2: Fetch the calendar

Call `ytrends_trend_calendar` with the window and the **default** sample floor (`min_listings` 30).
On 2026-11-09 that returns 10 events for the next 90 days. Pass `keyword_or_tags` only when the user
named a niche.

- `next_30d` — "this month", or a single event in the next 30 days
- `next_90d` — "this quarter", "Q4", or multiple events
- `full_year` — a 6+ month view

Read `listing_count` / `seller_count` on every row you report. Only if the first call comes back
empty, retry **once** with `min_listings: 10`: a lower floor surfaces tiny tags with inflated scores
(at 5, the top row on 2026-11-09 was "christmas hamster", score 93.5).

**If the retry is empty too, that is an answer, not an error.** Say it plainly and stop rather than
hunting for something to show:

> No tag tied to an event in this window clears the data floor. That does not mean the season is
> quiet — it means YTrends has not indexed enough listings tied to those events to measure them.

Rows from the lower floor, and any row whose `opportunity_grade` is `N` (not enough data), are
**examples with their seller counts attached** — do not build a launch plan on them.

**Rows are tags tied to an event, not events.** Group them by `peak_date` and name the event from
the date (2026-12-25 → Christmas). A row with `date_precision: approximate` peaks on a date that
moves every year (Easter, Hanukkah, Lunar New Year) — say the date is the server's, for this year.

**Drop two kinds of row before you use anything:**
- rows with **no `peak_date`** — these are aseasonal tags that `full_year` deliberately includes;
  the Step 4 math needs a peak and cannot run without one
- rows whose **`peak_date` has already passed** — `full_year` keeps these too and orders everything
  by opportunity score, so the highest-scoring row is frequently a peak from earlier this year. On
  2026-09-10 the top `full_year` row was "new year earrings", peaking 2026-01-01, 252 days gone.
  Feeding it to Step 4 produces a launch date in the previous year and a 🔴 RED verdict for an
  event that is simply over.

Then pick the top 3–5 remaining events by opportunity score, or the specific events the user named.

## Step 3: Pull tied opportunities for each event

The calendar rows already carry their own tied tags — read those first and only call out for more if
you need niches the calendar did not name.

When you do call out, use `ytrends_scout_opportunities` with its defaults (they are the sweet-spot
filter; there is no preset argument) and **one `search` term per call** (that tool takes a single
substring, not a list of keywords — there is no parameter that filters by three tied keywords at
once). Run the calls together in parallel, limit 5 each, one per event at most.

This surfaces low-competition niches that fit each event. It does **not** tell you whether interest
in them is growing: nothing in the product measures a direction, so describe them by their
opportunity score, seller count and measured demand, never as "rising".

## Step 4: Apply the rank-lag math

**Use the server's own date when it gives you one.** Each calendar row may carry
`recommended_listing_start`, derived from that event's real prep window (`prep_window_days`, e.g.
10 weeks for Christmas); prefer it over the arithmetic below, use it as the table's "Launch by", and
say which one you used. Recompute only when the field is absent, and if the
server's date has already passed, say the run-up is underway rather than quoting a past date as a
plan.

Only run this math on events whose peak is still ahead (Step 2 dropped the rest).

For each event, compute three dates relative to the peak:

- `latest_safe_launch_date = peak_date − 6 weeks` (the start of the runway)
- `soft_deadline = peak_date − 4 weeks` (tight but doable)
- `hard_deadline = peak_date − 3 weeks` (no new launches)

Then categorize **today's date** for each event:

| If today is ≤ latest_safe_launch_date | 🟢 **GREEN** — full runway, follow normal flow |
| If today is between latest_safe and soft_deadline | 🟡 **YELLOW** — possible but tight; prioritize evergreen listings and add seasonal tags later |
| If today is between soft and hard deadline | 🟠 **ORANGE** — only relist or optimize existing listings, no brand-new launches |
| If today is past hard_deadline | 🔴 **RED** — skip this event, plan for next year |

**For Q4 events specifically** — events peaking **October–December** (Halloween, Black Friday/Cyber Monday, Christmas) — also apply the well-known Etsy seller deadlines on top of the rank-lag math (community consensus dates, not YTrends measurements):
- **September 15** — high-competition Q4 niches must already be live
- **October 1** — absolute last date for any Q4 launch

If today crosses these for a Q4 event, emit a deadline alert even if rank-lag math still says GREEN. These two dates apply **only** to Q4 events — for every other event (Mother's Day, Valentine's, Father's Day, etc.) the rank-lag math computed from the trend-calendar peak dates is the source of truth.

## Step 5: Write the output

Pick exactly one branch below based on the language from Step 0.

### English output

```
## Etsy seasonal plan — generated <YYYY-MM-DD>

**Overall status: <GREEN | YELLOW | ORANGE | RED>**

| Event | Peak date | Launch by | Status | Top tied niches |
|---|---|---|---|---|
| <event> | <YYYY-MM-DD> | <YYYY-MM-DD = recommended_listing_start, else peak − 6 weeks> | 🟢/🟡/🟠/🔴 | <3 tied niches, comma-separated> |
| <event> | <YYYY-MM-DD> | <YYYY-MM-DD = recommended_listing_start, else peak − 6 weeks> | 🟢/🟡/🟠/🔴 | <3 tied niches> |
| <event> | <YYYY-MM-DD> | <YYYY-MM-DD = recommended_listing_start, else peak − 6 weeks> | 🟢/🟡/🟠/🔴 | <3 tied niches> |

**What to do this week:**
1. <action tied to the highest-priority GREEN or YELLOW event>
2. <action tied to the next event>
3. <action tied to the next event>
```

If any event is RED, or a Q4 event (peaking Oct–Dec: Halloween, BFCM, Christmas) is past the Sept 15 / Oct 1 dates:
```
⚠️ **Deadline alert**: <event> is past <reason — e.g. "September 15 high-competition cutoff">. Drop new launches for it; focus on <next event with runway>.
```

If the seller is POD:
```
**Volume suggestion**: launch <N> listings/week across the GREEN events, sized to their measured demand and seller counts. Do not write "rising demand" — no field in the product measures a direction.
```

### Vietnamese output

```
## Kế hoạch mùa vụ Etsy — tạo ngày <YYYY-MM-DD>

**Tình trạng tổng: <GREEN | YELLOW | ORANGE | RED>**

| Sự kiện | Ngày peak | Launch trước | Tình trạng | Niche tied đáng quan tâm |
|---|---|---|---|---|
| <sự kiện> | <YYYY-MM-DD> | <YYYY-MM-DD = recommended_listing_start, nếu không có thì peak − 6 tuần> | 🟢/🟡/🟠/🔴 | <3 niche, ngăn cách bởi dấu phẩy> |
| <sự kiện> | <YYYY-MM-DD> | <YYYY-MM-DD = recommended_listing_start, nếu không có thì peak − 6 tuần> | 🟢/🟡/🟠/🔴 | <3 niche> |
| <sự kiện> | <YYYY-MM-DD> | <YYYY-MM-DD = recommended_listing_start, nếu không có thì peak − 6 tuần> | 🟢/🟡/🟠/🔴 | <3 niche> |

**Việc cần làm tuần này:**
1. <action cho sự kiện ưu tiên cao nhất GREEN hoặc YELLOW>
2. <action cho sự kiện tiếp>
3. <action cho sự kiện tiếp>
```

If any event is RED, or a Q4 event (peak tháng 10–12: Halloween, BFCM, Christmas) is past Sept 15 / Oct 1:
```
⚠️ **Cảnh báo deadline**: <sự kiện> đã qua <lý do — vd "deadline 15/9 cho niche cạnh tranh cao">. Bỏ kế hoạch launch mới; tập trung vào <sự kiện tiếp còn runway>.
```

If the seller is POD:
```
**Đề xuất volume**: launch <N> listing/tuần cho các sự kiện GREEN, theo measured demand và số seller của chúng. Đừng viết "nhu cầu đang tăng" — không trường nào trong sản phẩm đo được chiều hướng.
```

## Step 6: Adjust for the seller's experience level

- **New seller / Seller mới** — limit the table to the top 2 events. Drop the volume suggestion line. Add one sentence: "Pick ONE event to focus on this season — don't spread thin." / "Chọn DUY NHẤT 1 sự kiện để tập trung mùa này — đừng dàn trải."
- **Scaling seller** (default if unknown) — full output (3–5 events).
- **POD seller** — full output plus the volume suggestion line.

## Rules

- **`views_velocity` / `avg_views_velocity` is not a trend.** It compares a listing's 24h views against its own lifetime daily average inside a single snapshot — there is no second observation in it, so it cannot say rising or falling. Never call a niche rising, cooling, or fading from it, and never re-derive a direction from any other field. If a payload still carries `trend_direction`, `gem_trend`, or a rising/stable/fading word, ignore it: as of 2026-09 the backend no longer measures one and returns `insufficient_data` or nothing. Say the signal is missing instead. *(`views_velocity` / `avg_views_velocity` không phải xu hướng — nó so lượt xem 24h với trung bình trọn đời của chính listing đó trong cùng một lần chụp, không có quan sát thứ hai nên không thể nói tăng hay giảm. Đừng suy ra chiều hướng từ nó hay từ bất kỳ trường nào khác; nếu payload còn `trend_direction` hay `gem_trend`, bỏ qua. Hãy nói là thiếu tín hiệu.)*

- **Keyword rank is not demand.** Ignore `rank`, `tier` and `rank_change_*` on any row: the ranking tracks how recently listings were re-crawled more than demand and moves hundreds of places a day even on identical data. *(Bỏ qua `rank`, `tier`, `rank_change_*`: thứ hạng keyword phản ánh độ mới của dữ liệu hơn là nhu cầu và nhảy hàng trăm bậc mỗi ngày dù dữ liệu không đổi.)*

- **Fewest calls that answer the question** — one calendar call (two only on an empty first result) plus at most one `ytrends_scout_opportunities` call per event; the server's free research allowance refills over 24 hours, and a heavy search such as scouting costs more of it. On `fair_use_limited` or `rate_limited`, stop and give what you have, with when calls are possible again, instead of retrying in a loop.

- **Use seller words** — listing, niche, tags, shop, peak, launch, runway, deadline, season.
- **Date everything in ISO** — `YYYY-MM-DD`, US Eastern implied. Even partial dates ("Q4") get expanded to specific calendar dates.
- **Status emoji is required** — 🟢🟡🟠🔴 give instant scannability for sellers who skim.
- **Never recommend a launch date inside the 3-week hard-deadline window** — that math is not negotiable.
- **Q4 hard deadlines win over rank-lag math — for Q4 events only** — Sept 15 / Oct 1 apply to events peaking Oct–Dec (Halloween, BFCM, Christmas); emit the alert even if rank-lag says GREEN. For non-Q4 events, the rank-lag math from the trend-calendar peak dates is the source of truth.
- **Peak dates come from the calendar tool**, not from memory — always cite them exactly.

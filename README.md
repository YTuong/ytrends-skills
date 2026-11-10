# ytrends-skills

Claude Code skills for Etsy sellers — market scans, seasonal launch timelines, and launch decisions. Powered by the [YTrends MCP](https://trends.ytuong.ai/) server.

Claude Code skills cho seller Etsy — quét thị trường, timeline launch mùa vụ, và quyết định launch niche. Dùng dữ liệu từ MCP server [YTrends MCP](https://trends.ytuong.ai/).

---

## Skills

| Skill | English | Tiếng Việt |
|---|---|---|
| `whats-hot` | Weekly Etsy market scan — which niches draw the most attention, which are crowded, what seasonal events are coming up. Returns 5 bullets + 3 niches to investigate. | Quét thị trường Etsy hàng tuần — ngách nào được chú ý nhiều nhất, ngách nào đông đúc, sự kiện mùa vụ sắp tới. Trả 5 bullet + 3 niche đáng đào sâu. |
| `holiday-prep` | Build a launch timeline for any Etsy seasonal event with hard-deadline gating and 3–6 week rank-lag math baked in. | Lập timeline launch sự kiện mùa vụ Etsy có sẵn quy tắc deadline cứng và rank-lag 3-6 tuần. |
| `should-i-sell` | GO / CONDITIONAL GO / NO-GO verdict for a specific niche, with 3 reasons and next steps. | Kết luận CÓ / CÓ NHƯNG / KHÔNG cho 1 niche cụ thể, kèm 3 lý do và việc cần làm tiếp. |

Each skill auto-detects the user's language (English / Vietnamese) and responds in the same language.

Mỗi skill tự nhận diện ngôn ngữ (Anh / Việt) và trả lời cùng ngôn ngữ.

---

## Prerequisites / Điều kiện tiên quyết

These skills call MCP tools provided by the **YTrends MCP** server, so you must connect that server to Claude Code first.

Các skill này gọi MCP tool từ server **YTrends MCP**, nên bạn cần kết nối server đó vào Claude Code trước.

**MCP tools used / Tool MCP được dùng:**
- `ytrends_research_keyword`
- `ytrends_analyze_competition`
- `ytrends_find_hot_listings`
- `ytrends_find_trending_keywords`
- `ytrends_scout_opportunities`
- `ytrends_trend_calendar`

**Add the MCP server / Thêm MCP server:**

```bash
claude mcp add --transport http ytrends https://mcp.trends.ytuong.ai/mcp
```

---

## Install / Cài đặt

### Via Claude Code marketplace (recommended)

```
/plugin marketplace add YTuong/ytrends-skills
/plugin install ytrends-skills
```

### Local / Cài local

```bash
git clone https://github.com/YTuong/ytrends-skills.git
```

Then point Claude Code at the local plugin folder via `/plugin marketplace add ./ytrends-skills`.

Sau đó trỏ Claude Code vào folder plugin local: `/plugin marketplace add ./ytrends-skills`.

---

## Usage / Cách dùng

After install, just ask Claude in natural language — skills trigger automatically by description match:

Sau khi cài, bạn chỉ cần hỏi Claude bằng ngôn ngữ tự nhiên — skill sẽ tự kích hoạt theo mô tả:

| Ask in English | Hỏi bằng tiếng Việt | Triggers |
|---|---|---|
| "what's hot this week?" | "tuần này có gì hot?" | `whats-hot` |
| "should I sell linen aprons?" | "có nên bán yếm vải lanh không?" | `should-i-sell` |
| "am I ready for Q4?" | "tôi đã sẵn sàng Q4 chưa?" | `holiday-prep` |

Or invoke directly with the slash form: `/whats-hot`, `/should-i-sell`, `/holiday-prep`.

Hoặc gọi trực tiếp bằng slash command: `/whats-hot`, `/should-i-sell`, `/holiday-prep`.

---

## What's new in 0.2.1 / Có gì mới trong 0.2.1

- All three — when the server refuses a call (`fair_use_limited` or `rate_limited`), they pass on what its message says, including when calls are possible again, instead of "try again in a minute": the server's free research allowance now refills continuously over 24 hours.

Tiếng Việt:

- Cả ba skill — khi server từ chối một lần gọi (`fair_use_limited` hoặc `rate_limited`), skill chuyển lại đúng nội dung thông báo, kể cả khi nào gọi tiếp được, thay vì "thử lại sau một phút": hạn mức nghiên cứu miễn phí của server giờ hồi dần liên tục trong 24 giờ.

## What's new in 0.2.0 / Có gì mới trong 0.2.0

- **should-i-sell** — re-calibrated against today's data:
  - Hot listings now mean a listing clearly beating its own niche (2.9% of the catalogue, was 20%); 2+ different shops with hot listings is the GO bar, and none is no longer a NO-GO (half of all niches have none). On the older server it still asks for 5+ shops.
  - Measured demand GO / NO-GO moved to 52% / 25% (top quarter / bottom 15% of measured niches, 2026-11-08); the old 30% bar was met by 77% of them.
  - Category scope uses the category's own sub-niches; the trending-keywords tool has no category filter.
- **whats-hot** — no longer reports keyword rank gainers as market news (rank follows data freshness more than demand), and calls each tool with arguments it actually takes.
- **holiday-prep** — keeps the calendar's sample floor (events come back at the default again), uses the server's own listing-start date in the table, groups tag rows by peak date, and no longer calls tied niches "rising".
- All three — ignore keyword rank fields, and stop instead of retrying in a loop when the server limits calls.

Tiếng Việt:

- **should-i-sell** — chỉnh lại theo dữ liệu hiện tại:
  - "Hot" giờ là listing vượt rõ ngách của chính nó (2,9% catalogue, trước là 20%); có hot listing từ 2 shop trở lên là mức CÓ, còn không có hot listing nào không còn là KHÔNG (một nửa số ngách như vậy). Với server cũ vẫn cần từ 5 shop.
  - Ngưỡng nhu cầu đo được CÓ / KHÔNG thành 52% / 25% (top 25% / đáy 15% các ngách đo được, 08/11/2026); mức 30% cũ thì 77% ngách đều đạt.
  - Phạm vi category dùng các sub-niche của chính category đó; tool trending keyword không lọc được theo category.
- **whats-hot** — không còn đưa "keyword tăng hạng" thành tin thị trường (thứ hạng phản ánh độ mới dữ liệu hơn là nhu cầu), và gọi tool đúng tham số tool nhận.
- **holiday-prep** — giữ ngưỡng mẫu mặc định của calendar (giờ đã có sự kiện ở mức mặc định), dùng ngày bắt đầu đăng của server trong bảng, gom các dòng tag theo ngày peak, và không gọi niche liên quan là "đang lên".
- Cả ba — bỏ qua các trường thứ hạng keyword, và dừng thay vì gọi lại liên tục khi server giới hạn lượt gọi.

---

## Layout / Cấu trúc thư mục

```
ytrends-skills/
├── .claude-plugin/
│   └── plugin.json
└── skills/
    ├── whats-hot/SKILL.md
    ├── holiday-prep/SKILL.md
    └── should-i-sell/SKILL.md
```

---

## License

MIT — see [LICENSE](./LICENSE).

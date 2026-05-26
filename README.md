# ytrends-skills

Claude Code skills for Etsy sellers — market scans, seasonal launch timelines, and launch decisions. Powered by the [ytrends-mcp](https://github.com/YTuong/ytrends-mcp) server.

Claude Code skills cho seller Etsy — quét thị trường, timeline launch mùa vụ, và quyết định launch niche. Dùng dữ liệu từ MCP server [ytrends-mcp](https://github.com/YTuong/ytrends-mcp).

---

## Skills

| Skill | English | Tiếng Việt |
|---|---|---|
| `whats-hot` | Weekly Etsy market scan — what's rising, cooling, what seasonal events are coming up. Returns 5 bullets + 3 niches to investigate. | Quét thị trường Etsy hàng tuần — niche đang lên/hạ nhiệt, sự kiện mùa vụ sắp tới. Trả 5 bullet + 3 niche đáng đào sâu. |
| `holiday-prep` | Build a launch timeline for any Etsy seasonal event with hard-deadline gating and 3–6 week rank-lag math baked in. | Lập timeline launch sự kiện mùa vụ Etsy có sẵn quy tắc deadline cứng và rank-lag 3-6 tuần. |
| `should-i-sell` | GO / CONDITIONAL GO / NO-GO verdict for a specific niche, with 3 reasons and next steps. | Kết luận CÓ / CÓ NHƯNG / KHÔNG cho 1 niche cụ thể, kèm 3 lý do và việc cần làm tiếp. |

Each skill auto-detects the user's language (English / Vietnamese) and responds in the same language.

Mỗi skill tự nhận diện ngôn ngữ (Anh / Việt) và trả lời cùng ngôn ngữ.

---

## Prerequisites / Điều kiện tiên quyết

These skills call MCP tools provided by the `ytrends-mcp` server, so you must connect that server to Claude Code first.

Các skill này gọi MCP tool từ server `ytrends-mcp`, nên bạn cần kết nối server đó vào Claude Code trước.

**MCP tools used / Tool MCP được dùng:**
- `ytrends_research_keyword`
- `ytrends_analyze_competition`
- `ytrends_find_hot_listings`
- `ytrends_find_trending_keywords`
- `ytrends_scout_opportunities`
- `ytrends_browse_rankings`
- `ytrends_trend_calendar`

**Add the MCP server / Thêm MCP server:**

```bash
claude mcp add --transport http ytrends https://mcp.ytrends.ytuong.ai/mcp
```

Or use the SSE/Streamable HTTP endpoint of your self-hosted `ytrends-mcp` worker.

Hoặc dùng endpoint SSE/Streamable HTTP của worker `ytrends-mcp` bạn tự host.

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

# tools-site

Free Traditional Chinese (zh-TW) calculator/converter site for Taiwan users, monetized later by ads.
Live at https://ash2700.github.io/tools-site/ — deployed by `.github/workflows/deploy.yml` on every push to `main`.

## Adding a tool
1. Create `src/tools/<slug>.html`: a `<!--meta {...} -->` JSON block (title, description, category, order), then body HTML + inline `<script>`.
   Copy an existing tool (e.g. `discount.html`) for structure and CSS classes: `.panel`, `.row`, `.result`, `.big`, `.explain`.
2. Helpers from `src/static/common.js`: `fmt(n, digits)`, `num(id)`, `bindAll(fn)`.
3. Every tool needs an `.explain` section with the formula/basis — this is what makes pages rank and pass ad review.
4. `python3 build.py` → outputs `_site/` with index, sitemap.xml, robots.txt. Never commit `_site/`.

## Rules
- All text in Traditional Chinese, Taiwan usage (坪、台斤、民國年、元).
- Pure client-side; no external requests, no tracking, no user data leaves the browser.
- Prefer tools whose rules are stable. Avoid tools that depend on rates or laws that change yearly (tax brackets, electricity prices,
  labor insurance) unless you verify current official numbers with a web search and cite the source year on the page.
- No duplicate tools: check `src/tools/` first. Don't change existing slugs (URLs are indexed by Google).
- Before pushing: build, then load every new page in Playwright at 390px width, confirm results render and there are no page errors.
- Do not touch `src/static/google*.html` (Search Console verification).

## Tool backlog (pick from the top, remove when done)
- 定存利息試算（整存整付／存本取息，單利與複利）
- 油耗換算（公里/公升 ↔ 公升/百公里 ↔ 英里/加侖）
- 加權平均／成績平均計算（學分加權、GPA 換算）
- 百分比計算機（A 是 B 的幾 %、加減成數、反推原價）
- 信用卡分期利率換算（手續費制分期 → 實際年利率 APR）
- 圓形/矩形面積與體積計算（地坪、水桶容量、混凝土方數）
- 世界時區換算（台灣時間 ↔ 各國城市時間，含日光節約）
- 油漆用量估算（牆面坪數/平方公尺 → 需要幾加侖油漆）
- 數字轉國字大寫金額（支票、收據用 壹貳參…萬億元整）
- 生肖星座查詢（出生年月日／民國年 → 生肖、星座）
- 坪效／房價單價計算（總價 ÷ 坪數、公設比換算實際使用坪數）
- 咖啡／手沖粉水比計算（粉量 ↔ 水量、比例 1:15 等）

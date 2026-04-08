# JSON Query Tool - 推广文案

## Product Hunt 发布文案

**Tagline**: Query any JSON with intuitive paths — like JMESPath but simpler and runs in your browser.

**Description**:
JSON Query Tool lets you extract data from any JSON using familiar path syntax. No API keys, no signup, no server uploads.

**Features to highlight**:
- 🛤️ Intuitive path syntax: `$.store.book[*].author`
- 📊 Table output mode (great for API responses)
- 🔄 Auto-detection of data types
- ⚡ Works offline once loaded
- 📱 Mobile-friendly
- 💡 Built-in examples to get started instantly

**Maker's comment (optional)**:
Tired of writing one-off scripts to explore JSON data from APIs? This is the browser-based tool I always wished existed.

---

## Hacker News 发布

**Title**: Show HN: JSON Query Tool — JMESPath-like path queries in the browser, no backend

**Body**:
Hey HN,

Built a JSON query tool that runs entirely in the browser. If you've used JMESPath or JSONPath, you'll feel right at home.

Why I built it: I frequently inspect JSON responses from APIs and got tired of writing throwaway Python scripts or using clunky online validators.

Features:
- Path queries: `$.key`, `$.arr[0]`, `$.data[*].name`
- Table view for array results (like a mini data explorer)
- 100% client-side, no data leaves your browser
- Works offline after first load
- Built-in example data so you can try it instantly

Would love feedback — especially on whether the path syntax feels intuitive.

Link: https://shenghoo.github.io/json-query-tool-web/

---

## Reddit r/programming

**Title**: Built a free JSON query tool that runs entirely in your browser — supports JMESPath-like syntax

**Body**:
**[Link Post]**

Hey r/programming,

Sharing a JSON query tool I built. You can query any JSON using dot notation and array filters, right from the browser.

Examples:
- `$.users[0].name` → First user's name
- `$.books[*].title` → All book titles
- `$.products[?price>100]` → Products over $100

Features:
- Pure HTML + JS, no build step, single file < 35KB
- No server — data stays on your machine
- Table view for exploring arrays
- Pre-loaded with example data
- Mobile responsive

Try it: [URL]

Feedback and feature requests welcome!

---

## Reddit r/webdev

**Title**: Open source JSON query tool I've been using — no backend, no signup, just works

**Body**:
Hey r/webdev,

Built this JSON query tool to quickly explore JSON data without spinning up a Python shell or writing a parser.

It's a single HTML file that you can also host yourself. Useful for:
- Debugging API responses
- Exploring JSON exports
- Quickly extracting data from nested structures

Supports paths like `$.config.database.host`, `$.items[0]`, `$.data[*].id`

Demo: [URL]
GitHub: [URL]

---

## 掘金文章标题建议

### 选项1（工具对比向）:
「比 Postman 更轻量的 JSON 查询工具，支持路径语法和表格视图」

### 选项2（效率导向）:
「告别手动查找 JSON 数据！3分钟上手在线 JSON 查询工具」

### 选项3（组合推荐向）:
「程序员必备：JSON 查询 + JSON 对比工具组合，彻底告别数据调试烦恼」

### 推荐掘金正文结构：
1. 痛点（解析 JSON 数据的麻烦）
2. 解决方案介绍
3. 核心功能展示（截图 + 路径语法示例）
4. 使用场景（API调试、配置文件分析、数据导出）
5. 技术实现（纯前端）
6. 结尾互动

---

## 部署检查清单

- [ ] 创建 GitHub 仓库
- [ ] 启用 GitHub Pages
- [ ] 验证 https://shenghoo.github.io/json-query-tool-web/ 可访问
- [ ] 提交 sitemap.xml 到 Google Search Console
- [ ] 发布掘金文章
- [ ] 发布 Product Hunt
- [ ] 发布 Hacker News
- [ ] 发布 Reddit

---

## AdSense 接入状态

- **状态**: 待接入
- **ca-pub**: 待填写（从 Google AdSense 获取）
- **ad-slot**: 待填写（从 Google AdSense 获取）
- **占位标记已存在于 index.html 中**，搜索 `adsbygoogle` 可快速定位

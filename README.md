# JSON Query Tool Web

在线 JSON 查询工具，纯前端实现，数据不上传服务器。

## 功能特性

- ✅ 纯前端 HTML/CSS/JS，无后端依赖
- ✅ 支持路径查询 `$.store.book[*].author`
- ✅ 支持数组索引 `users[0].email`
- ✅ 支持通配符 `[*]` 和 `.*`
- ✅ 支持深层嵌套查询
- ✅ JSON / 表格 / 原始三种输出格式
- ✅ 响应式设计，移动端可用
- ✅ 预置示例数据，即开即用
- ✅ 广告位（Google AdSense / 百度广告联盟）

## SEO 信息

- **标题**: JSON Query Tool - 在线JSON查询工具
- **描述**: 免费的在线JSON查询工具，支持路径查询 $.key、数组索引 [0]、通配符 [*]、类型过滤、表格输出。无须注册，直接使用。
- **关键词**: JSON查询, JSON路径, JSON查询工具, JMESPath替代, 在线JSON, 程序员工具

## 正式部署 URL（GitHub Pages）

**https://shenghoo.github.io/json-query-tool-web/**

> ⚠️ 部署待完成，需申先生授权 GitHub PAT `repo` 权限

## 文件结构

```
json-query-tool-web/
├── index.html      # 完整单页应用（含 SEO meta、OG tags）
├── sitemap.xml     # SEO sitemap
├── robots.txt      # 搜索引擎爬虫规则
├── DEPLOY.md       # 详细部署指南
└── README.md
```

## 快速部署

### 方式一：GitHub Pages（推荐，免费）

1. 将代码推送到 GitHub 仓库 `json-query-tool-web`
2. 进入仓库 Settings → Pages
3. Source 选择 `main` 分支，`/ (root)`
4. 访问 `https://[username].github.io/json-query-tool-web/`

### 方式二：Vercel（免费，需要 token）

```bash
npm i -g vercel
vercel login
cd json-query-tool-web
vercel --prod
```

### 方式三：Cloudflare Pages（免费，需要 token）

```bash
npm i -g wrangler
wrangler login
cd json-query-tool-web
wrangler pages deploy . --project-name json-query-tool
```

## 广告接入

### Google AdSense
在 `index.html` 中找到占位标记替换为：
```html
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXX" crossorigin="anonymous"></script>
<ins class="adsbygoogle" style="display:block" data-ad-client="ca-pub-XXXXXXXXXX" data-ad-slot="XXXXXXXXXX"></ins>
```

### 百度广告联盟
替换为百度广告代码即可。

## 技术栈

- HTML5 + CSS3 + Vanilla JavaScript
- 无框架依赖，文件大小 < 35KB
- 首屏加载 < 100ms

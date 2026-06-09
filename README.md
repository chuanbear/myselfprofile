# Personal Portfolio · 林某某

一个轻量、零依赖的个人作品集网站。暖卡其 × 亮黄 × 米白配色，单页结构，
可以直接推到 GitHub Pages 上访问。

> 在线预览：部署到 GitHub Pages 后，访问 `https://<你的用户名>.github.io/<仓库名>/`

---

## 文件结构

```
.
├── index.html      # 唯一页面（HTML + 内联 CSS + 少量 JS）
├── README.md       # 本文件
└── .gitignore      # 忽略 macOS / Windows 系统文件
```

## 本地预览

直接双击 `index.html` 在浏览器里打开即可，无需任何构建。

或者想用本地服务器（更接近线上环境）：

```bash
# Python 3
python -m http.server 8000

# Node.js (任选其一)
npx serve .
```

然后访问 http://localhost:8000

## 部署到 GitHub Pages

1. 在 GitHub 上新建一个公开仓库，例如 `portfolio`。
2. 把本地代码推上去：

   ```bash
   git init
   git add .
   git commit -m "init: personal portfolio"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/portfolio.git
   git push -u origin main
   ```

3. 打开仓库的 **Settings → Pages**：
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `(root)`
   - 保存。几分钟后会生成 `https://<你的用户名>.github.io/portfolio/`

4. 后续每次 `git push` 会自动重新部署。

## 替换成你自己的内容

打开 `index.html`，搜索 `TODO` 或对应字段，常见的替换点：

| 位置 | 替换内容 |
| --- | --- |
| `<title>` 标签 | 你的名字 / 网站标题 |
| `// ABOUT` 三张卡片 | 三个核心能力维度 |
| `// WORKS` 四个作品卡 | 换成你的项目（标题 / 描述 / 统计数字） |
| `// JOURNEY` 时间线 | 你的工作经历（按时间倒序） |
| `// CAPABILITIES` 进度条 | 各项能力的自评百分比 |
| `#contact` 邮箱 / 链接 | 你的邮箱、GitHub、LinkedIn、微信二维码 |
| `.hero-card` SVG 头像 | 替换为你自己的照片：` <img src="your-photo.jpg" /> ` |

> 推荐放真人照片的尺寸：≥ 800×1000 px，竖向。文件放在同目录下并写相对路径。

## 设计说明

- **配色**：底色 `#f7f1e3`（暖米白），主色 `#c9a96e`（卡其），强调色 `#f5b800`（亮黄），AI 感辅色 `#7c5e3c`。
- **字体**：`DM Serif Display`（标题） + `Outfit`（正文） + `JetBrains Mono`（标签 / 数字），全部从 Google Fonts 加载。
- **AI 感**：在 hero 区用 SVG 画了一个抽象头像 + 网格 + 神经节点；浮动卡片用「数据 + 业务结果」的方式呈现项目。
- **零依赖**：没有 React / Vue / Tailwind，只有 ~600 行代码，单文件可直接打开。
- **响应式**：桌面 4 列 / 3 列布局，移动端单列。

## 想加什么？

- **暗色模式**：在 `:root` 旁边加 `.dark` 覆盖变量，加一个切换按钮即可。
- **博客**：把 `index.html` 拆成主页 + `posts/*.html`，主页用 `<a>` 链过去就行。
- **多语言**：复制一份 `index.en.html`，加个语言切换。
- **访问统计**：推荐 Plausible / Umami（隐私友好）；不要用百度统计这种重脚本。

---

MIT License · 你可以随便 fork / 魔改 / 商用。

# NEFS Website — 修改清单

基于 HTML5UP Massively 模板，改造为 **Nomash Electrical Engineering Fellows Society (NEFS)** 网站。

---

## 1. index.html（主页）

| 位置 | 修改内容 |
|------|----------|
| `<html>` | 添加 `lang="en"` |
| `<title>` | 改为 `NEFS — Nomash Electrical Engineering Fellows Society` |
| `<meta viewport>` | 移除 `user-scalable=no` |
| `<head>` | 添加 `<link rel="preload" as="image" href="images/bg-main.jpg">` 预加载背景图 |
| `#intro h1` | 标题：`Nomash Electrical Engineering Fellows Society Seminar 2026` |
| `#intro p` | 副标题：介绍 NEFS 的宗旨 |
| `#intro .actions` | 两个按钮：`Join Us`（primary，跳转到 #about-club）+ `Continue`（下箭头，跳转到 #header） |
| `#header .logo` | 文字：`NEFS` |
| `#nav .links` | 导航：`Upcoming Events` / `About the Society` / `Club Info` |
| `#nav .icons` | 社交图标：Twitter, GitHub, YouTube |
| `#main featured` | 精选活动卡片：`Engineering Industry Networking Night`（Career 标签） |
| `#event-filter` | **新增** 分类过滤按钮栏：All Events / Career / Workshop / Social |
| 事件网格 ×6 | 6 个活动卡片，标题统一 2 行（`<br>` 对齐），图片：event01–event06.jpg |
| 分页 | 保留模板分页（1–5 页占位） |
| `#about-club` | **新增** 关于社团板块：使命、做什么、如何加入 |
| `#footer form` | 联系表单：Name / Email / Message |
| `#footer .contact` | 地址、会议时间（Thursdays 4PM）、邮箱 nefs@example.edu、社交链接 |
| `#copyright` | `© 2026 NEFS`，链接：Privacy Policy / Code of Conduct / HTML5 UP |
| `#back-to-top` | 返回顶部按钮，目标 `#intro` |
| 脚本 | jquery + scrollex + scrolly + browser + breakpoints + util + main.js（**无 custom.js**） |
| Void 元素 | 全部移除尾部斜杠（`<br>` 而非 `<br />`） |

---

## 2. generic.html（关于页面）

| 位置 | 修改内容 |
|------|----------|
| `<head>` | 同 index.html（字体、预加载、viewport） |
| `#nav` | 导航 `About the Society` 设为 active，Club Info 链接到 `index.html#about-club` |
| `#main` | 完整关于页面：使命、历史（2019 年成立）、四大板块（Career Events / Workshops / Social Events / Innovation Challenges）、委员会名单（President Alex Tran, VP Mei Lin Wong, Secretary James O'Connor）、信息架构说明 |
| `#footer` | 同 index.html 的联系表单和联系信息 |
| `#copyright` | 同 index.html |
| `#back-to-top` | 返回顶部，目标 `#header` |
| 脚本 | 同 index.html（**无 custom.js**） |

---

## 3. assets/css/main.css（样式表）

### 字体
```css
@import url("https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,300;0,14..32,600;1,14..32,300&family=Montserrat:wght@700;900&display=swap");
```
- 正文字体：`"Inter", Helvetica, sans-serif`
- 标题字体：`"Montserrat", Helvetica, sans-serif`

### 配色方案
| 用途 | 颜色 |
|------|------|
| 强调色（全局） | `#006DAE`（Nomash 蓝） |
| body 背景 | `#0D0D0D`（近黑） |
| 主内容区背景 | `#FAFBFC` |
| 文字色 | `#212931` |
| Footer 背景 | `#F0F3F8` |
| Footer 文字 | `#4B5563` / `#6B7280` |
| 边框 | `#E0E4E8` / `#D1D5DB` |
| Wrapper 遮罩背景 | `#0B1D2C` |
| Nav 激活状态 | `background-color: #111111; color: #ffffff` |
| Nav 悬停 | `color: #ffffff` |

### 背景图片
- body：`background-image: url("../../images/bg-main.jpg"); background-size: 100% 100%; background-attachment: fixed;`
- `.bg` div（视差层）：`filter: saturate(0.4) brightness(0.85)` 降低饱和度并压暗

### 布局调整
- `#intro`：`justify-content: center`（内容垂直居中）
- `#intro .actions`：`flex-direction: column; align-items: center; margin-left: 0;`（按钮上下堆叠）

### 底部样式
- `#copyright`：`color: #ffffff`（纯白）
- `#copyright a`：`color: #ffffff`（链接纯白）
- `#back-to-top .button`：`box-shadow: inset 0 0 0 2px #ffffff; color: #ffffff !important; border-color: #ffffff !important;`

### 新增动画
```css
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
}
```

### 过滤栏样式
- `#event-filter` 按钮样式：默认透明背景，激活状态 `#006DAE` 背景 + 白色文字

---

## 4. assets/css/noscript.css

- Wrapper 遮罩背景色从 `#212931` 改为 `#0B1D2C`

---

## 5. assets/sass/libs/_vars.scss（Sass 变量）

- 字体：Inter（正文） + Montserrat（标题）
- `wrapper-bg: #0B1D2C`
- `accent: #006DAE`
- `alt` 调色板：bg `#F0F3F8`，fg `#4B5563`
- `invert` 调色板：bg `#0B1D2C`，fg `#ffffff`

---

## 6. assets/sass/layout/_intro.scss

- `justify-content: center`（原为 `flex-end`）

---

## 7. 图片资源（images/）

| 文件 | 用途 | 大小 |
|------|------|------|
| `bg-main.jpg` | 网站背景图 | 243K |
| `event01.jpg` | 活动 1 — Industry Networking Night | ~120–188K |
| `event02.jpg` | 活动 2 — Graduate Pathways Panel | ~120–188K |
| `event03.jpg` | 活动 3 — Beginner Project Workshop | ~120–188K |
| `event04.jpg` | 活动 4 — Resume & LinkedIn Clinic | ~120–188K |
| `event05.jpg` | 活动 5 — Meet & Connect Lunch | ~120–188K |
| `event06.jpg` | 活动 6 — Innovation Challenge Day | ~120–188K |
| `overlay.png` | 纹理遮罩（模板自带） | 2.8K |

---

## 8. 已删除文件

- `elements.html` — 模板参考页
- `assets/js/custom.js` — 自定义 JavaScript（已移除）
- 旧的模板占位图片（pic01–pic09.jpg, bg.jpg 等）

---

## 9. JavaScript 功能说明

自定义 JavaScript（`custom.js`）已删除。当前页面仅依赖模板自带的 jQuery 插件：
- **jquery.min.js** — jQuery 库
- **jquery.scrollex.min.js** — 视差滚动效果
- **jquery.scrolly.min.js** — 平滑滚动（.scrolly 链接）
- **browser.min.js** — 浏览器检测
- **breakpoints.min.js** — 响应式断点管理
- **util.js** — 工具函数
- **main.js** — 模板主逻辑（导航、加载动画、视差背景等）

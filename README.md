# 史瑞祺 · 个人简历网页

参考 Lando Norris 官网风格的纯静态个人简历页：深色主题、超大标题、分区大写标签、滚动编排动效、中英文一键切换。线上地址：[www.laolv.xyz](https://www.laolv.xyz)

## 特性

- **工卡照片**：磨砂玻璃工卡 + 鼠标聚光灯 + 3D 倾斜，悬停/触摸 X 光透视切换常服与学士服照片
- **滚动编排**：GSAP + ScrollTrigger 驱动 Hero 入场序列、卡片 stagger 入场、数据数字滚动
- **微交互**：全站自定义 ease-out 曲线、按钮按压回弹，只动画 transform/opacity
- **全设备适配**：流式排版（clamp），320px 折叠屏外屏到 4K 超宽屏、平板横竖屏、横屏手机逐档适配；触屏设备触摸目标 ≥44px
- **双语切换**：中英文一键切换，选择记在 localStorage
- **无障碍兜底**：`prefers-reduced-motion` 或 CDN 加载失败时直接显示全部内容

## 项目结构

```
laolv_home/
├── index.html        # 页面结构（双语标记 data-i18n）
├── css/
│   └── style.css     # 深色主题样式（设计 token / 响应式 / 动效）
├── js/
│   └── main.js       # 双语词典 I18N / GSAP 编排 / 工卡交互 / 导航高亮 / 移动端菜单
├── img/              # 工卡照片（casual.jpg / graduation.jpg）
├── CNAME             # 自定义域名 www.laolv.xyz
└── README.md
```

## 本地预览

直接用浏览器打开 `index.html` 即可（无需安装任何东西）。

也可以起一个本地服务器，模拟线上环境：

```bash
cd laolv_home
python -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## 修改文案

- **双语内容**：所有文案在 `js/main.js` 顶部的 `I18N` 对象里，`zh` 和 `en` 两套对应修改。新增可翻译文本时，给元素加 `data-i18n="键名"` 并在两套词典里各加一条。
- **默认语言**：默认中文。用户切换后的选择会记住（localStorage）。如果想默认英文，把 `js/main.js` 里 `currentLang()` 的返回值 `"zh"` 改成 `"en"`。
- **换照片**：同名覆盖 `img/casual.jpg` 和 `img/graduation.jpg`，并同步改 `index.html` 里两张 img 的 width/height。

## 修改样式

设计 token 全在 `css/style.css` 顶部 `:root`：

- **配色**：主色 `--accent`（#ff8000），色阶 `--accent-deep / --accent-bright / --accent-pale`，透明度三档 `--accent-subtle / --accent-soft / --accent-strong`；背景灰阶 `--bg / --bg-2 / --panel / --panel-2 / --line`。
- **动效**：统一曲线 `--ease-out`，时长三档 `--dur-press`（140ms 按压）/ `--dur-fast`（200ms hover）/ `--dur-med`（280ms 卡片）。
- **流式排版**：`--fs-hero / --fs-title / --fs-lead / --fs-sub` 字号与 `--space-section / --pad-x` 间距均为 clamp()，随屏幕平滑缩放。
- **字体**：标题 `Anton`（英文）+ `Noto Sans SC`（中文），正文 `Space Grotesk`；Google Fonts 加载，断网回退系统字体。

## 部署

GitHub Pages 托管，push 到 `main` 分支自动更新 www.laolv.xyz。

## 更新记录

- **2027-01-01**：设计大升级（微交互 / 配色 token 化 / 背景减法 / GSAP 滚动编排）+ 手机端专项 + 全设备响应式适配

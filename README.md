# 朝代时间轴 · 初一历史暑假作业（PWA）

陈涵润/初一（1）班 的朝代时间轴作业交互版，部署为 PWA 静态站点，手机可直接打开网址、可添加到主屏离线使用。

- **网址**：https://Covertaker.github.io/dynasty-timeline/
- 主页面：`index.html`（交互版）
- 附件：`朝代时间轴-海报.html` / `.pdf`（A2 单页海报，可打印/投屏）

## 更新部署

1. 改数据单一源 `web/朝代时间轴.html` → 跑 `build/` 重建 dist
2. 把 `dist/朝代时间轴.html` 复制覆盖本目录 `index.html`
3. `git add -A && git commit && git push origin main` → Pages 自动构建上线

## 目录结构

- `index.html` — 交互版主页面（自包含单文件）
- `manifest.json` / `sw.js` — PWA 清单与离线缓存
- `icons/` — 应用图标（朱砂底 + "朝"字 + 时间轴线）
- `.nojekyll` — 禁用 Jekyll 处理

# 星迹 · Xingji

单页 PWA（`index.html` + `js/` 模块），一个「单 TA」的梦向 / 灵性字卡交流站；可装成手机 App，Android 包由 GitHub Actions 云端构建后回写仓库。

- 线上：https://ww73qaq.github.io/xingji/
- 当前版本：**v4.2.5**（`version.json`；APP 在线更新通道见 `apk/xingji-latest.apk`，当前下载包为 4.2.4 / code 40）

## 目录结构

| 路径 | 说明 |
|---|---|
| `index.html` | 唯一的页面壳：全部 `#app-*` 页面 div + 按顺序加载 `js/` 脚本（全部 `defer`） |
| `sw.js` | Service Worker：install 缓存壳，activate 清旧缓存后按 `index.html` 的 `src/href` 预热；带 `?v=` 的资源命中缓存不回源 |
| `version.json` | 版本源：网页版版本 + APK 下载通道（`version / code / url / sizeMB / notes`）；`config.js` 与 `sw.js` 的版本号需与它一致 |
| `js/` | 业务模块：`app.js` 路由、`engine.js` 字卡引擎、`scheduler.js` 心跳调度、`state.js` 状态、`db.js`（IndexedDB `xingji` v6）；`js/data/` 备份与 mochi 导入；`js/features/` 各功能（音乐、占卜、五子棋、此间、寻踪、选择器、表情包、书架…）；`js/ui/` 各页面渲染 |
| `css/` | `styles.css`（原始样式）+ `polish.css`（全站视觉统一层：圆角 / 间距 / 字号 / 主题令牌，新样式优先写这里） |
| `apk/` | 在线更新用的 APK 产物（由 CI 回写，不要手改） |
| `app-project/` | Capacitor Android 壳工程（版本号统一读 `version.json`） |
| `.github/workflows/build-apk.yml` | 云端构建 APK：push main 且命中 `js/**`、`css/**`、`index.html`、`manifest.webmanifest`、`version.json`、`app-project/**` 时触发，产物自动提交回 `apk/xingji-latest.apk`（提交信息 `ci: cloud build apk (...)` 会跳过自身） |
| `docs/` | 交接与方案文档（见下） |

## 文档（`docs/`）

- **`星迹_代码功能交接文档.md`** —— 主交接文档，按序号逐章记版本改动；**路径已从根目录移到 `docs/`**，每次大改动后在此追加一章并推送（当前到 `## 179`）。
- `星迹_4.0大版本详细指导意见方案.md` —— 4.0 对标 mochi 的规格书，§十四 有 4.1 实施状态表。
- `星迹_4.2体验重构方案.md` —— 4.2 五节点的执行规格（含未落地项说明）。
- `优化说明_4.2.5.md` —— 4.2.5 性能优化的 8 条改动、风险与回滚。
- `星迹_缺陷清单_全量版.md` —— v3.27.6 修复的缺陷清单（状态未回写，以交接 ##173 为准）。
- `星迹_vs_mochi_对比与优化报告.md`、`星迹_模块交互体检报告_v3.6.14.md`、`音乐阅读观影模块需求开发.md`（观影组件尚未实现）。

## 本地预览

```bash
python3 -m http.server 8900 --bind 127.0.0.1   # 然后打开 http://127.0.0.1:8900/
```

不改运行时代码、只动文档的提交不会触发 APK 重建。
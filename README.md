# plugin-coolma-wujie-react18-tldraw

Coolma 的 Wujie 微应用：tldraw v3 无限白板。React 18 子应用，白板本体是上游原版
`tldraw@3.15.6`，不套 Vue 外壳。

## 许可：带水印使用，不改造

tldraw 不是开源许可。`LICENSE.md` 的 7 条条件里，与本插件直接相关的是：

- 不得禁用、隐藏、移除或改动 Watermark；
- 不得禁用、改变或干扰水印的 license key 校验流程；
- 分发须附许可逐字副本（`dist/LICENSE.md`，构建时从 `public/LICENSE.md` 带过去）；
- 不得作为独立产品分发——这里的形态是 Coolma 内的一个插件视图，符合「作为其他应用的一部分」。

因此本插件**不设 licenseKey、不 patch `LicenseManager`、不动水印 DOM**。未授权状态下
tldraw 会请求 `https://cdn.tldraw.com/watermarks/watermark-track.svg` 做校验，这个请求被
明确保留：拦它等于干扰校验流程。`scripts/check-dist.mjs` 会正向检查水印类名
`tl-watermark_SEE-LICENSE` 还在、许可副本条款齐全，缺一条就构建失败。

## 跑起来

```bash
pnpm --filter @melt-js/plugin-coolma-wujie-react18-tldraw dev      # http://localhost:5194
pnpm --filter @melt-js/plugin-coolma-wujie-react18-tldraw build
pnpm --filter @melt-js/plugin-coolma-wujie-react18-tldraw check:dist
pnpm --filter @melt-js/plugin-coolma-wujie-react18-tldraw test:browser
pnpm --filter @melt-js/plugin-coolma-wujie-react18-tldraw test:host
```

`predev` / `prebuild` 把 `@tldraw/assets` 的 fonts/icons/translations/embed-icons 拷到
`public/assets/tldraw`（约 2.5 MB，不进仓库）。资产基址在 `TldrawBoardShell` 里按模块地址算：
wujie 会把 `index.html` 的内联脚本换成注释，HTML 里设的全局变量在宿主里根本不生效。

## 和 Coolma 的边界

- `iframe` 装载 + `displayMode: fullscreen` + `entryMode: takeover`，与 Excalidraw 插件同构。
- **没有文件保存通道**（宿主白名单只有 7 个只读 IPC），保存/导出走浏览器下载，打开走文件选择框。
- 宿主 `alive:false`，切走即销毁：草稿节流写 IndexedDB（库名 `coolma-wb-tld`），
  卸载时先 `flushDraftNow()` 再卸 React——wujie 销毁阶段文档已失效，React 清理跑不完。
- 草稿与「保存」都是 `getSnapshot(store)` 的 `TLEditorSnapshot`，同源同格式。

## 数据与导出

| 动作 | 实现 |
| --- | --- |
| 新建 | `selectAll` + `deleteShapes` + 清草稿 |
| 打开 | 文件选择框 → `editor.loadSnapshot(json)` |
| 保存 | `getSnapshot(store)` → `.tldraw.json` |
| 导出 | `exportAs(editor, ids, { format: 'svg' \| 'png' })` |

## 已知限制

- 只做当前页形状导出；多页白板导出需先切页（P2）。
- `.tldraw.json` 是本插件的快照格式，不等于 tldraw dotcom 的 `.tldr` 文件。
- 水印位置与样式由上游控制，Coolma 侧不一致的暗色主题需要单独验。

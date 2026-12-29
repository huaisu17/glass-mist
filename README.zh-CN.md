# 琉光壁纸工坊

[English](README.md) | 中文

主打**动态壁纸**的 Mira 纯外观与调图插件包：**1.4.2** 版本完整保留全部 **6 套**动态主题（2 套实拍无缝循环动态 WebP 壁纸 + 4 套 GPU `liquid` 液态光效主题）、原创 **极光灵狐桌宠「岚狐（Lumi）」**，并新增零权限纯沙箱 **「壁纸工坊」** 页面，支持拖入自定义本地图片实时预览并一键导出 Mira v6 主题 JSON。

![琉光实拍动态壁纸与岚狐桌宠预览](pro.mira/cover.png)

## 包含内容

| 主题 | 深浅 | 背景类型 | 运行光效 | 面板不透明度 |
|---|---|---|---|---|
| **Glass Mist · Cyan Mist**（晴雾） | 浅色 | GPU `liquid` 液态背景 | `ring` | `0.80` |
| **Glass Mist · Pearl Glaze**（琉璃） | 浅色 | GPU `liquid` 液态背景 | `ring` | `0.80` |
| **Glass Mist · Mist Ripple**（晴雾涟漪） | 浅色 | **实拍动态 WebP 壁纸**（`wall-ripple-live.webp`，约 930 KB） | `ring` | `0.68` |
| **Glass Mist · Deep Tide**（玄潮） | 深色 | GPU `liquid` 液态背景 | `beam` | `0.74` |
| **Glass Mist · Aurora Glass**（极光） | 深色 | GPU `liquid` 液态背景 | `beam` | `0.74` |
| **Glass Mist · Aurora Drift**（极光流影） | 深色 | **实拍动态 WebP 壁纸**（`wall-aurora-live.webp`，约 540 KB） | `beam` | `0.62` |

六套主题均完整覆盖工作台表层、侧栏、顶栏、对话气泡、按钮、状态点、代码高亮与 16 色 ANSI 终端调色板；全部核心文本配色均通过 WCAG AA 对比度校验（>= 4.5:1），且图标栏保持不透明以保证角标切边清晰。

### 实拍动态 WebP 壁纸

- **极光流影（深色）**：基于实拍极光星湖风景，叠加青绿极光呼吸闪烁、星光微闪、湖面水平波光反射与浮游光尘。
- **晴雾涟漪（浅色）**：基于实拍晨雾山谷风景，调亮并叠加柔和青白雾纱，伴随谷间薄雾漂移、水面微澜与微光浮尘。
- 严格遵循 Mira v6 规范：**`960 × 540`、`12 fps`、36 帧无缝循环**；配备 `1600 × 900` 静态 WebP 兜底图（`still`），并通过 `mobile.source` 让手机端自动回退为静态底图省电。
- 搭配 `64 × 64` 无缝微霜点阵（`conversation`）、新建对话右下角半透明 **岚狐** 水印（`welcome`，手机端自动隐藏），以及 `pointer: "light"`、`select: "liquid"`、`message: "rise"`、`switch: "reveal"` 动效。

### 壁纸工坊（v1.4.0 新增）

在 Mira 中打开 **壁纸工坊**（`contributes.apps`，支持 `desktop` 与 `web`），不用手写 JSON 就能制作自己的壁纸主题：
- **纯本地预览**：拖入或选择 PNG / JPEG / WebP / 动态 WebP 图片，仅通过浏览器 `FileReader` 预览，**不上传、不联网**。
- **拟真 Mira 工作台预览**：可实时切换 **对话界面 / 新对话欢迎页 / 终端配色**（含完整 16 色 ANSI 色带）、切换 **桌面端 / 手机端**（直观测试 `mobile.hidden`）、点击侧栏会话、展开全宽预览，并在窗口内实时体验 `pointer: light` 鼠标光效和 `beam` / `ring` 输入框光束动效。
- **全量 Mira v6 参数**：支持「自定义图片 / GPU 液态」双模式切换，实时调节 `surfaceOpacity`、模糊 `blur`、亮度、透明度、定位 `X/Y`、叠色遮罩、圆角/层次/气泡风格，以及 `beam`/`ring`、`pointer: light`、`select: liquid`、`message: rise`、`switch: reveal` 动效。
- **实时 WCAG 对比度自检 & 预设存储**：通过 `space.storage` 在本地保存最多 12 套预设。
- **一键导出 / 复制 JSON**：导出 `<id>.json` 后放入 `~/.mirasim/themes/`，并把原图放进 `~/.mirasim/themes/assets/` 即可在 Mira 中热重载生效（纯沙箱无权代写磁盘，零高风险权限）。

### 桌面宠物：岚狐（Lumi，v1.3.x 全新重绘）

雪白珍珠色圆滚身体、青绿至靛蓝极光渐变耳尖与蓬松卷尾、额头微光星印与暖桃色颊红——与极光星湖的冷青暖金地平线、晨雾山谷的青白霞光自然融为一体，且深浅背景都清晰可爱。

- 精灵图：`pro.mira/pets/lumi.webp`（`1536 × 2288`，`8 × 11` 网格，`sheetVersion: 2`）
- 状态动画：待机（6）、向右跑（8）、向左跑（8）、招手（4）、跳跃（5）、失败（8）、等待（6）、干活（6）、检查（6）
- 眼神追踪：16 向光标注视（第 9、10 行，从正上方起顺时针每 22.5° 一帧）

## 安装与使用

1. 打开 Mira 的 **设置 → 插件**，搜索 **Glass Mist Studio / 琉光壁纸工坊** 并安装或更新到 **1.4.2**（也可通过 **手动添加 → 从本地目录添加** 试用）。
2. 在 **设置 → 外观与语言** 中选择 GPU 液态光效主题，或直接选用 **Glass Mist · Mist Ripple**（浅色动态晨雾山谷）/ **Glass Mist · Aurora Drift**（深色动态极光星湖）。
3. 如需切换回静态背景，可在外观设置中关闭「主题动效」。
4. 在桌宠选择中启用 **岚狐**。

## 权限与素材来源

- 零权限（`permissions: []`）、无本机服务、不联网、不增加任何模型 token 开销。**壁纸工坊** 完全运行在 Mira 沙箱中，仅使用 `space.storage` 保存你的调色预设。
- 两套动态壁纸的底图摄影作品来自 Unsplash（[Unsplash License](https://unsplash.com/license)）：
  - 晨雾山谷（`still-ripple-live.webp` / `wall-ripple-live.webp`）：**Bailey Zindel**（`photo-1506744038136-46273834b3fb`）。
  - 极光星湖（`still-aurora-live.webp` / `wall-aurora-live.webp`）：`images.unsplash.com/photo-1513786704796-b35842f0dca6`（Unsplash License）。
- 主题配置、动效处理、纹理、图标、封面与 **岚狐（Lumi）** 精灵图均为原创，采用 [MIT 许可](LICENSE)。

## 许可证

[MIT](LICENSE)

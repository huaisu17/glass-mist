# 琉光 · 液态玻璃动态壁纸与桌宠

[English](README.md) | 中文

受液态玻璃与青雾色调启发的 Mira 纯外观插件包。**1.2.0** 版本共提供 **6 套**主题：保留 4 套轻量 GPU `liquid` 液态流动主题，同时新增 **2 套基于实拍风景照片制作的无缝循环动态 WebP 壁纸主题**（`960 × 540`、`12 fps`、自动静帧兜底与手机端省电回退），并附带原创水滴桌宠 **露露（Lulu）**。

![琉光配色与桌宠露露预览](pro.mira/cover.png)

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

### 实拍动态 WebP 壁纸说明（v1.2.0 新增）

- **极光流影（深色）**：基于实拍极光星湖风景，叠加青绿极光呼吸闪烁、真实感星光微闪、湖面水平波光反射与浮游光尘。
- **晴雾涟漪（浅色）**：基于实拍晨雾山谷风景，调亮并叠加柔和青白雾纱，伴随谷间薄雾漂移、水面微澜与微光浮尘。
- 严格遵循 Mira v6 规范：**`960 × 540`、`12 fps`、36 帧无缝循环**；配备 `1600 × 900` 静态 WebP 兜底图（`still`），并通过 `mobile.source` 让手机端自动回退为静态底图省电。
- 搭配 `64 × 64` 无缝微霜点阵（`conversation`）、新建对话右下角半透明 **露露** 水印（`welcome`，手机端自动隐藏），以及 `pointer: "light"`、`select: "liquid"`、`message: "rise"`、`switch: "reveal"` 动效。

### 桌面宠物：露露（Lulu）

- 精灵图：`pro.mira/pets/lulu.webp`（`1536 × 2288`，`8 × 11` 网格，`sheetVersion: 2`）
- 状态动画：待机（6）、向右跑（8）、向左跑（8）、招手（4）、跳跃（5）、失败（8）、等待（6）、干活（6）、检查（6）
- 眼神追踪：16 向光标注视（第 9、10 行，从正上方起顺时针每 22.5° 一帧）

## 安装与使用

1. 打开 Mira 的 **设置 → 插件**，搜索 **Glass Mist / 琉光** 并安装或更新到 **1.2.0**（也可通过 **手动添加 → 从本地目录添加** 试用）。
2. 在 **设置 → 外观与语言** 中选择 GPU 液态主题，或直接选用 **Glass Mist · Mist Ripple**（浅色动态晨雾山谷）/ **Glass Mist · Aurora Drift**（深色动态极光星湖）。
3. 如需切换回静态背景，可在外观设置中关闭「主题动效」。
4. 在桌宠选择中启用 **露露**。

## 权限与素材来源

- 纯外观数据（`themes`、`pets` 与静态/动态图片资源），**零权限**、不执行脚本、不联网、不增加任何模型 token 开销。
- 两套动态壁纸的底图摄影作品来自 Unsplash（[Unsplash License](https://unsplash.com/license)）：
  - 晨雾山谷（`still-ripple-live.webp` / `wall-ripple-live.webp`）：**Bailey Zindel**（`photo-1506744038136-46273834b3fb`）。
  - 极光星湖（`still-aurora-live.webp` / `wall-aurora-live.webp`）：`images.unsplash.com/photo-1513786704796-b35842f0dca6`（Unsplash License）。
- 主题配置、动效处理、纹理、图标、封面与 **露露** 精灵图均为原创，采用 [MIT 许可](LICENSE)。

## 许可证

[MIT](LICENSE)

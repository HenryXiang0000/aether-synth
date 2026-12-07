# AETHER // Rhythm Synth & Drum Matrix

> 一款专为**手机竖屏多点触控**设计的赛博音游风 Web 电子音乐合成器与打击矩阵（纯静态单页应用，零构建依赖，开箱即用）。

[![License: MIT](https://img.shields.io/badge/License-MIT-00f0ff.svg)](./LICENSE)
[![Powered by Tone.js](https://img.shields.io/badge/Audio-Tone.js%2014.8.49-ff00aa.svg)](https://tonejs.github.io/)

---

## ✨ 核心特性

- **三区垂直音游布局**
  - **顶部（20%）靶心镲片区** (`CRASH` / `RIDE` / `SPLASH`)：越靠近靶心音色越清脆明亮，边缘柔和暗沉；融合指针压感，长按 `220ms` 自动触发 BPM 同步的 16 分音符滚奏。
  - **中部（52%）6 轨复音和弦矩阵**：左右滑奏无缝切换和弦，上下滑动实时调节低通滤波亮度；按住超过 `300ms` 自动**锁弦（LATCH）**（再点一次释放）；双指张开叠加高八度泛音，双指旋转调制磁带失谐（Tape Detune）。
  - **底部（28%）节奏鼓组区** (`KICK` / `SNARE` / `HAT`)：支持划动连击与长按 `220ms` 16 分音符滚奏。
- **15% 边缘曲线陀螺仪调制**
  - 在和弦区顶部与底部各 **15%** 区域内划有独立渐变分界线（`▲ GYRO 15% CURVE` / `▼ GYRO 15% CURVE`），中部 70% 保持音高稳定防误触。
  - 进入 15% 区域后，空间权重（余弦 S 型曲线）与机身倾角响应（幂次曲线）均呈**非线性平滑曲线变化**，自然控制弯音与滤波呼吸。
- **AETHER STUDIO（多音色 + 自定义和弦）**
  - **4 套和弦合成器音色**：`WARM SAW`、`RHODES EP`、`CYBER PLUCK`、`DREAM PAD`
  - **3 套鼓组套件**：`CYBER KIT`、`LO-FI TAPE`、`808 BASS`
  - **6 轨自定义和弦编辑器**：支持 12 个根音 × 3 个八度 × 13 种和弦色彩（`Maj7` / `Maj9` / `m7` / `m9` / `m11` / `7` / `9` / `7alt` / `13` / `sus4` / `13sus` / `add9` / `dim7`），支持从内置进行导入、一键调式随机生成与即时试听。
- **4 套极简主题 & 分享同步**
  - `CYBER` / `VAPORWAVE` / `MONO` / `PAPER` 四套主题。
  - BPM、主题、和弦进行、自定义和弦与音色自动保存至 `localStorage` 并编码到 URL Hash，一键复制分享链接。
- **移动端性能优化与 PWA 支持**
  - 直接内嵌 `Tone.js v14.8.49`（单文件离线/弱网发给手机也能稳定发声）、共享单混响总线与 Canvas 渐变缓存。
  - 支持手机浏览器「添加到主屏幕」全屏沉浸体验。

---

## 🎮 手势操作速查

| 区域 / 控件 | 操作方式 | 功能 |
| :--- | :--- | :--- |
| **左上胶囊**（和弦进行） | 轻点 / 摇一摇手机 | 切换 4 套内置进行 + `CUSTOM` 自定义进行 |
| **左上胶囊** | 长按（> 450ms） | 切换 4 套界面主题 |
| **居中 `⌂ MENU` 胶囊** | 轻点 | 返回开始界面（查看 4 步交互式教程或进入 Studio） |
| **居中 `⌂ MENU` 胶囊** | 长按（> 380ms） | 演奏途中直接呼出 **AETHER STUDIO** 实时换音色/改和弦 |
| **右上 `BPM` 胶囊** | 轻点 / 连续轻点 | 启停节拍器 / Tap-Tempo 测速 |
| **右上 `BPM` 胶囊** | 上下拖曳 | 调节速度（`60` – `180 BPM`） |
| **右上 `BPM` 胶囊** | 双击 | 复制包含当前配置的分享链接 |
| **屏幕最右侧边缘** | 向左划入 | 触发 Riser Sweeping 上升音效 |

---

## 📁 目录结构

```text
.
├── index.html                           # GitHub Pages 默认入口（内嵌 Tone.js，离线/单文件均可直接发声）
├── aether_rhythm_synth_drum_matrix.html # 独立单文件版（内嵌 Tone.js，可直接发给手机打开）
├── icon.svg                             # 应用矢量图标
├── manifest.webmanifest                 # PWA 清单配置
├── LICENSE                              # MIT 开源协议
└── README.md                            # 项目说明文档
```

---

## 🚀 部署到 GitHub Pages（推荐）

> 💡 **提示**：手机浏览器的陀螺仪与加速度传感器（`DeviceOrientationEvent` / `DeviceMotionEvent`）要求页面运行在 **HTTPS** 环境下。部署到 GitHub Pages 后即可天然获得 HTTPS，用手机扫码即可体验全部体感功能。

1. 将本目录文件推送到你的 GitHub 仓库（如 `aether-rhythm-synth`）。
2. 打开仓库的 **Settings → Pages**。
3. 在 **Build and deployment** 中选择 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，保存。
4. 等待约 1 分钟后，用手机浏览器打开 `https://<你的用户名>.github.io/<仓库名>/` 即可开始演奏。

---

## 💻 本地调试

如需在本地电脑通过手机局域网测试，可使用任意静态服务器（例如 Node.js 或 Python）：

```bash
# Python 3
python -m http.server 8080

# 或 Node.js
npx serve .
```

*(注：若在本地测试手机陀螺仪，建议使用带 HTTPS 的隧道或直接发布至 GitHub Pages 测试。)*

---

## 🙏 致谢

- 音频合成引擎基于 [Tone.js](https://tonejs.github.io/) (`v14.8.49`) 构建。
- 本项目采用 [MIT License](./LICENSE) 开源。

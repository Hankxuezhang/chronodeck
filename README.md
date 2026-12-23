# CHRONODECK · 本地专注工作台

> **CW-01 · LOCAL FOCUS UNIT** — 一款工业硬件风格的零依赖、纯离线单文件番茄钟专注工作台。

[![Live Demo](https://img.shields.io/badge/Live%20Demo-在线直接使用-0B63E6?style=for-the-badge)](https://hankxuezhang.github.io/chronodeck/)
[![Single File](https://img.shields.io/badge/Zero%20Dependency-100%25%20纯离线单文件-147A4E?style=for-the-badge)](#离线使用与二次开发)
[![License: MIT](https://img.shields.io/badge/License-MIT-E04B16?style=for-the-badge)](LICENSE)

---

## 在线体验

👉 **直接打开网页即可使用**：[https://hankxuezhang.github.io/chronodeck/](https://hankxuezhang.github.io/chronodeck/)

- 无需注册、无需登录、无需后端服务器；
- 所有任务、速记与统计数据仅存储在你自己的浏览器 `localStorage` 中，**100% 本地隐私安全**；
- 如果需要离线永久保存，直接下载本仓库的 [`index.html`](index.html) 即可双击使用。

---

## 界面预览

### 阳极氧化铝 · 浅色工作台（写代码模式）

![ChronoDeck 浅色工作台预览](docs/preview-light.png)

### 深炭黑控制台 · 暗色工作台（剪视频模式）

![ChronoDeck 深色工作台预览](docs/preview-dark.png)

---

## 核心特性

- **双材质工业硬件主题**：一键在「阳极氧化铝（浅色）」与「深炭黑控制台（深色）」间切换，支持纯净专注视图（Zen Mode）。
- **双场景工作流预设**：
  - **写代码模式（CODE）**：默认 `50 / 10` 深度节奏，支持自由调整专注、短休、长休时长与长休间隔；
  - **剪视频模式（VIDEO）**：默认 `45 / 10` 节奏，切换后自动静音环境白噪音，避免干扰音轨监听（可手动恢复）。
- **心流超额计时**：倒计时归零后默认不强制打断思路，自动转入正计时记录心流超额时长，按 `Enter` 一键结算并进入休息；也可在设置中开启「归零自动切入下一阶段」。
- **任务队列与流程模板**：支持预估番茄数、子步骤拆解、绑定当前焦点任务，内置「剪辑全流程 / 功能开发 / Bug 排查」一键流程模板。
- **灵感 / 剪辑时间码速记条（Scratchpad）**：按 `Q` 随时展开速记，可一键填入当前已计时时间戳，并支持将任意速记一键转为正式任务。
- **纯本地 Web Audio 合成音频**：零外部音频文件，纯代码实时合成「和弦钟声 / 轻叩单声」提醒音与「棕噪音 / 细雨声 / 轻风」环境白噪音。
- **专注遥测与 JSON 备份**：提供今日番茄数、专注时长、心流超额、双场景占比条、近 7 天趋势图与今日流水，支持 **JSON 导出备份** 与 **合并 / 覆盖导入**。

---

## 快捷键速查

| 快捷键 | 功能说明 |
| :--- | :--- |
| `Space` | 开始 / 暂停计时 |
| `R` | 重置当前计时 |
| `Enter` | 心流超额态下结算并进入休息 |
| `1` / `2` / `3` | 切换「写代码 / 剪视频 / 全部」场景视图 |
| `Z` | 切换纯净专注视图（Zen Mode） |
| `T` | 切换铝灰浅色 / 深炭黑主题 |
| `N` | 聚焦新建任务输入框 |
| `Q` | 展开并聚焦灵感 / 时间码速记条 |
| `M` | 静音 / 恢复环境白噪音 |
| `S` | 打开硬件参数设置与 JSON 备份窗口 |
| `?` | 打开快捷键速查面板 |
| `Esc` | 退出专注视图、关闭弹窗或取消输入聚焦 |

> 在任意输入框打字时，单键快捷键会自动暂停拦截，按 `Esc` 即可退出输入。

---

## 离线使用与二次开发

本项目全部代码（HTML + CSS + JS + SVG）均封装在单个 [`index.html`](index.html) 文件中，没有任何外部依赖。

### 方式一：单文件直接下载使用（推荐非开发者）

1. 打开 [`index.html`](https://raw.githubusercontent.com/Hankxuezhang/chronodeck/main/index.html) 页面；
2. 右键选择 **「另存为」** 保存到本地桌面（文件名保持 `.html` 后缀）；
3. 双击使用电脑浏览器（Chrome / Edge / Safari）打开即可离线运行。

### 方式二：Git 克隆 / 二次开发

```bash
git clone https://github.com/Hankxuezhang/chronodeck.git
cd chronodeck
```

直接用浏览器打开 `index.html`，或者起一个本地静态服务（推荐，浏览器桌面通知权限在 `http://localhost` 下完整可用）：

```bash
python -m http.server 8080
```

然后访问 `http://localhost:8080`。

---

## 使用说明与常见问题

- **数据保存在哪里？**  
  所有任务、设置和专注记录保存在当前浏览器的 `localStorage`（键名 `chronodeck_workbench_v1`）。清理浏览器缓存或更换设备前，请先点右上角设置图标 → **「导出 JSON 备份」**。
- **本地双击打开时收不到系统桌面通知？**  
  部分浏览器会限制本地 `file://` 协议申请系统通知权限。本工具已内置 **网页标题闪烁 + Web Audio 音效提示** 兜底；如需完整系统桌面弹窗，建议直接使用 [GitHub Pages 在线版](https://hankxuezhang.github.io/chronodeck/) 或通过 `http://localhost` 打开。

---

## 目录结构

```text
chronodeck/
├── index.html          # 主程序（完整单文件离线版 & GitHub Pages 入口）
├── README.md           # 项目说明文档
├── CONTRIBUTING.md     # 贡献与二次开发指南
├── LICENSE             # MIT 开源协议
├── .nojekyll           # 禁用 Jekyll 构建，直接发布静态页面
└── docs/
    ├── preview-light.png   # 浅色主题预览图
    └── preview-dark.png    # 深色主题预览图
```

---

## License

本项目采用 [MIT License](LICENSE) 开源，欢迎自由使用、修改与二次开发。

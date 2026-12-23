# 参与贡献 · Contributing to ChronoDeck

欢迎提交 Issue、功能建议或 Pull Request 来改进 **ChronoDeck**！

## 项目原则

ChronoDeck 的核心定位是**零依赖、纯离线、单文件即开即用**的桌面硬件风专注工作台。提交改动时请尽量遵循以下约定：

1. **保持单文件自包含**：全部 HTML、CSS、JavaScript 及 SVG 图标内联在根目录的 `index.html` 中，不引入外部 CDN、远程字体或第三方构建依赖。
2. **保护本地隐私**：所有用户数据均保存在浏览器 `localStorage` 中，不发起任何第三方统计、上报或外网请求。
3. **兼顾浅色与深色对比度**：新增或修改 UI 组件时，请同时检查「阳极氧化铝（`aluminum`）」与「深炭黑（`charcoal`）」两套主题的可读性。
4. **兼容双击离线打开**：确保修改后的 `index.html` 在 `https://`（GitHub Pages）与本地 `file://` 双击打开场景下均可正常工作。

## 本地开发与验证

无需安装 Node.js 或任何打包工具：

```bash
git clone https://github.com/Hankxuezhang/chronodeck.git
cd chronodeck
```

直接用浏览器打开 `index.html`，或使用任意静态服务器预览：

```bash
python -m http.server 8080
# 访问 http://localhost:8080
```

提交 PR 前建议自测以下路径：
- 开始 / 暂停 / 重置 / 跳过计时，以及归零后的心流超额计时与结算；
- 写代码 / 剪视频场景切换、自定义时长保存、浅色 / 深色主题切换；
- 新建任务、子步骤勾选、绑定焦点任务、速记条转任务；
- Web Audio 提醒音效试听与环境白噪音音量调节；
- JSON 备份导出与合并/覆盖导入；
- 桌面端宽屏与窄屏响应式布局。

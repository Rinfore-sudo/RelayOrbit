<div align="center">

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120" width="88" height="88" role="img" aria-label="RelayOrbit">
  <defs>
    <linearGradient id="rp-bg" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0" stop-color="#221D5C"/>
      <stop offset="1" stop-color="#0B0A1F"/>
    </linearGradient>
    <radialGradient id="rp-aurora" cx="0.3" cy="0.2" r="0.8">
      <stop offset="0" stop-color="#8B7CFF" stop-opacity="0.45"/>
      <stop offset="0.55" stop-color="#FF7AC6" stop-opacity="0.12"/>
      <stop offset="1" stop-color="#0B0A1F" stop-opacity="0"/>
    </radialGradient>
    <linearGradient id="rp-claude" gradientUnits="userSpaceOnUse" x1="69.68" y1="21.19" x2="98.45" y2="71.03">
      <stop offset="0" stop-color="#FF8A5B" stop-opacity="0.25"/>
      <stop offset="1" stop-color="#FF8A5B"/>
    </linearGradient>
    <linearGradient id="rp-gemini" gradientUnits="userSpaceOnUse" x1="69.68" y1="21.19" x2="98.45" y2="71.03">
      <stop offset="0" stop-color="#4FB3FF" stop-opacity="0.25"/>
      <stop offset="1" stop-color="#4FB3FF"/>
    </linearGradient>
    <linearGradient id="rp-gpt" gradientUnits="userSpaceOnUse" x1="69.68" y1="21.19" x2="98.45" y2="71.03">
      <stop offset="0" stop-color="#2EE6A8" stop-opacity="0.25"/>
      <stop offset="1" stop-color="#2EE6A8"/>
    </linearGradient>
  </defs>
  <rect x="0" y="0" width="120" height="120" rx="28" fill="url(#rp-bg)"/>
  <rect x="0" y="0" width="120" height="120" rx="28" fill="url(#rp-aurora)"/>
  <rect x="0.75" y="0.75" width="118.5" height="118.5" rx="27.25" fill="none" stroke="#FFFFFF" stroke-opacity="0.12" stroke-width="1.5"/>
  <g>
    <path d="M69.68 21.19 A40 40 0 0 1 98.45 71.03" fill="none" stroke="url(#rp-claude)" stroke-width="12" stroke-linecap="round"/>
    <circle cx="98.45" cy="71.03" r="8" fill="#FF8A5B"/>
  </g>
  <g transform="rotate(120 60 60)">
    <path d="M69.68 21.19 A40 40 0 0 1 98.45 71.03" fill="none" stroke="url(#rp-gemini)" stroke-width="12" stroke-linecap="round"/>
    <circle cx="98.45" cy="71.03" r="8" fill="#4FB3FF"/>
  </g>
  <g transform="rotate(240 60 60)">
    <path d="M69.68 21.19 A40 40 0 0 1 98.45 71.03" fill="none" stroke="url(#rp-gpt)" stroke-width="12" stroke-linecap="round"/>
    <circle cx="98.45" cy="71.03" r="8" fill="#2EE6A8"/>
  </g>
  <g fill="#FFFFFF">
    <circle cx="94.64" cy="80" r="3.2"/>
    <circle cx="25.36" cy="80" r="3.2"/>
    <circle cx="60" cy="20" r="3.2"/>
  </g>
  <path d="M60 49 L69.53 65.5 L50.47 65.5 Z" fill="#FFD86B" stroke="#FFD86B" stroke-width="6" stroke-linejoin="round"/>
</svg>

# RelayOrbit

**Any AI. Clear roles. Fewer blind spots.**
任何 AI，按角色接力，都能跑出更优解。

[![Model Agnostic](https://img.shields.io/badge/Models-1_or_2_or_3_Any_AI-8B7CFF?style=flat-square)](#-模型无关的五席位接力)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero_CDN-3EE8FF?style=flat-square)](#-30-秒快速上手)
[![Release](https://img.shields.io/badge/Release-v9.1-2EE6A8?style=flat-square)](./CHANGELOG.md)

<p>
  <img src="./assets/mascots/web/v8/claude-idle.webp" alt="小克（Claude 娘）" width="128"/>
  &nbsp;&nbsp;
  <img src="./assets/mascots/web/v8/gemini-idle.webp" alt="哈基米（Gemini 猫娘）" width="128"/>
  &nbsp;&nbsp;
  <img src="./assets/mascots/web/v8/gpt-idle.webp" alt="龙龙（GPT 龙娘）" width="128"/>
</p>

👉 直接打开 [**`index.html`**](./index.html) 体验完整交互工作台（纯本地单文件 · 零外部依赖 · 深浅双主题）
📜 直接带走 [**`relayorbit-skill.md`**](./relayorbit-skill.md) 放进你常用的任意 AI 工具

</div>

---

## 👀 预览

<p align="center">
  <img src="./docs/preview/home-dark.jpg" alt="首页 · 深色主题" width="100%"/>
</p>
<p align="center">
  <img src="./docs/preview/panorama-light.jpg" alt="全程脉络 · 全景画布 · 浅色主题" width="70%"/>
  <img src="./docs/preview/home-mobile.jpg" alt="手机上的首页" width="20%"/>
</p>

---

## ✨ 为什么是 RelayOrbit v9.0？

把所有讨论、试错、改稿都塞进同一个对话窗口，往往会遇到三个老问题：**越聊越忘最初底线、让作者自己批卷只会自夸、一次大改把原本好的部分一起弄坏。**

**RelayOrbit v9.0** 彻底解耦「方法论」与「具体模型」——真正带来质变的不是凑齐几家模型，而是**角色分离**与**净室挑刺**：
- **哪怕只有 1 个 AI**：新开窗口换角色（1 号窗规划与复盘 → 新开 2 号窗执行 → 新开空白挑刺窗只看目标和成品），就能拿到大部分接力收益；
- **有 2–3 个 AI**：把规划、资料、执行、挑刺、复盘分配给不同模型（工作台默认用 Claude · Gemini · GPT 做推荐示范，随时可自定义为 DeepSeek、Kimi、通义千问、豆包或本地 Ollama 模型），跨模型互补盲区更省心；
- **你始终在圆心拍板**：定目标、批动手、做验收、选经验。

---

## 🌌 v9.0 Carbon Polish 核心升级

- **`CodeFrame` 星轨结构化代码与交接单框**：全站交接单、`SKILL.md` 预览、Python 决策模拟脚本、Bash 安装指令与 Git Diff 审校模板全面升级为结构化代码框；支持深浅双主题 WCAG AA（`>= 4.5:1`）词法分色、伪元素不可选中行号（零复制行号污染）、说明注释一键折叠微条、6 大场景实时联动预览以及 `{{...}}` 槽位点击就地微调。
- **`TaskContext` 全局当前任务速填**：点击顶栏「🎯 速填任务」一次填入当前目标、硬约束与期望交付物（内置代码重构 / 方案调研 / 深度写作 3 套示范预设），全站五步、17 节点与 6 大场景交接单槽位实时带入并高亮。
- **深浅双主题语义天体背景与 9 星接力星座**：深色主题星轨环随 `1 / 2 / 3 AI` 阵容平滑切换构型，浅色主题呈现清雅天文星盘手稿/蓝图同心分度细线（中央阅读区自动柔化减淡，确保正文清晰锐利）；宽屏右上 9 颗「接力星座」随探索勋章进度逐颗点亮连线。
- **语义星轨连线、跨视图传送胶囊与双向 Hash 路由**：首页五步星轨升级为 5 类分段语义轨道（主干流光、`1↷3` 简单直达、`3⇢4` 净室隔离双轨切口、`4↺3` 局部返工、`5↺1` 经验回流闭环）；全程脉络 6 类有向边补齐起点门禁锚点、图例过滤芯片与 130ms 平滑跟随说明浮卡；支持 `#home`、`#think`、`#scenes:code`、`#map:panorama` 等双向 URL Hash 深链。
- **效率工具链与空间衔接动效**：新增 `Ctrl/⌘ + K` 全局快捷指令秒跳面板、`?` 键盘快捷键速查表、纯本地无 BOM 工作台配置快照 JSON 导出与恢复；侧窗与浮层支持方向感知微滑入与柔顺退场，动画终态回归 `transform: none` 确保文字零模糊。

---

## 🪄 v9.1 打磨版：美术 · 手感 · 特效

不加新功能，只把已有的体验磨细（完整清单见 [**`CHANGELOG.md`**](./CHANGELOG.md)）：

- **手感**：
  - 顶栏导航在任何宽度都不会被挤出，手机上下沉为第二行分段控件。
  - 桌宠只停在不压正文的贴边位置，放不下就收成右下角胶囊。
  - 弹层关闭后焦点回到原处；复制成功时按钮上方就地冒出「✓ 已复制」。
  - 全程脉络全景画布初始即可读（55%），并支持横向平移。
- **美术**：
  - 浅色大标题渐变去掉土黄尾段。
  - 调试感的深链胶囊改为低调的「🔗 复制本页链接」。
  - 自定义模型改用字母光球头像。
  - 标题均衡换行、正文不留孤字；全景连线静息降噪。
- **特效**：
  - 回弹不再过冲；交错入场更早、更轻。
  - 主题切换从按钮位置圆形扩散揭示。
  - 提示条上浮淡入、淡出离场；桌宠浮游交给合成层，保持锐利。
- **性能**：
  - 桌宠空闲时动画循环停下，不再每帧运行。
  - 首屏图片从 31 张 1.6MB 降到 7 张 0.26MB（1440 宽、DPR 1）。
  - 背景星轨旋转进独立合成层，高 DPR 屏幕不再每帧重算样式。

---

## 🧩 模型无关的五席位接力

| 席位 | 核心职责 | 3 个 AI（推荐示范） | 2 个 AI（互补搭档） | 1 个 AI（分身接力） |
| :--- | :--- | :--- | :--- | :--- |
| **🧭 规划席** | 对齐目标、拆小步、写《开工交接单》 | A（默认 Claude） | A | 新开 **1 号窗** |
| **🔭 资料席** | 配工具、读长资料、事实查证（可跳过） | B（默认 Gemini） | B | 1 号窗顺手做 |
| **🛠️ 执行席** | 只带交接单按范围小步交付 | A（默认 Claude） | A | **新开 2 号窗** |
| **🔍 挑刺席** | 净室只看目标和成品找硬伤 | C（默认 GPT） | B（与执行席分离） | **新开独立挑刺窗** |
| **📌 复盘席** | 提炼 1–3 条可复用经验模板 | B（默认 Gemini） | A | 回到 **1 号窗** |
| **▲ 拍板席** | 定底线、批动手、验收、挑选存档 | **你本人** | **你本人** | **你本人** |

---

## 📜 导出与使用 `SKILL.md`

仓库根目录自带通用的 [**`relayorbit-skill.md`**](./relayorbit-skill.md)（严格无 UTF-8 BOM、标准 YAML frontmatter），也可在 `index.html` 中按你自定义的阵容一键复制或下载：

| 使用平台 | 接入方式 |
| :--- | :--- |
| **Claude Code / Cursor / Antigravity / Codex / Gemini CLI** | 重命名为 `SKILL.md`，放到 `.agents/skills/relayorbit-workflow/SKILL.md`（或 `.claude/skills/`、`.cursor/skills/` 同名目录） |
| **ChatGPT Projects / Claude Projects / Gemini Gems** | 在工作台点「⬇ 导出 SKILL.md → 复制全文」，粘贴进项目说明或 Gem 指令 |
| **DeepSeek（含 R1）/ Kimi / 豆包 / 本地 Ollama** | 粘贴在**第一轮消息最前面**，随后描述你的任务（推理模型不建议放入系统提示） |
| **任意聊天窗口** | 新对话首条粘贴全文后，可随时使用 `/plan`、`/build`、`/critic`、`/distill` 切换席位 |

---

## ⚡ 30 秒快速上手

1. **双击即用**：下载后直接用浏览器打开 [**`index.html`**](./index.html)，断网也能完整运行。
2. **先选你的阵容**：在首屏右侧「阵容舞台」或顶栏「阵容胶囊」一键切换 `1 个 AI` / `2 个 AI` / `3 个 AI`，也可填入任意自定义模型名，全站交接单与席位胶囊瞬间自适应。
3. **四个清爽主视图**：
   - **星轨总览**：新主张 Hero + 阵容舞台 + 五步双向流光星轨 + 六大横排场景工坊 +「一个窗口一锅炖 vs 按角色接力」前后对比；
   - **意图校准**：四种陪伴方式（追问澄清 / 路线导览 / 直言纠偏 / 小步推进）+ 前提清单 + 防盲目点头练习；
   - **场景工坊**：6 套互动工作板（自学导师 / 视频图文 / 代码架构 / 决策剖析 / 文本精修 / 杂活速通），支持全屏聚焦舞台与本地自动存档；
   - **全程脉络**：**17 节点 × 26 条有类型连线**的交互式拓扑图，支持「阶段聚焦视图」与「全景画布（viewBox 缩放平移 + 原生不缩放清晰 HTML 节点 + 3 档信息密度）」，悬停/点击通过 BFS 高亮完整上下游因果链与返工/熔断/经验回流闭环。

---

## 🐾 MotionCore 锐利 2D 桌宠与三角色全量 25 态焕新（v8.2）

- **全员 25 态 768px 主图 + 150 张 4:4:4 无损多倍率阶梯图（`hd/`）**：按 `156 / 184 / 232 / 280 / 368 / 464px` 预乘 Lanczos3 + 微锐化偶像素宽导出，自动按 `devicePixelRatio` 1:1 匹配物理像素；常态纯 2D 像素对齐微浮（0 呼吸 `scale`、0 3D `perspective()` 降采样、0 常驻 `will-change`），彻底消除缩小模糊与 4:2:0 色度损失；尺寸支持 **S 152px / M 184px（默认）/ L 224px**。
- **零震动、零模糊原子切换协议**：固定偶像素稳态槽宽解耦图片宽高比、全量 `img.decode()` 预解码热缓存、真·170ms 纯透明对称交叉淡入淡出，切角与换表情全程 0 位移抖动、0 糊帧。
- **克制舒适交互冷却体系**：鼠标快速掠过 0 触发（`hoverIntent >= 400ms` + 全局 18 秒冷却 + 往返抚摸校验 + 齿轮 220ms 优雅显现），150px 温和 2D 微倾且静止 1.2s 自动归零，打盹绝不被路过光标惊醒；主动点击、连击彩蛋与齿轮菜单「🎭 换个表情」保持 0ms 及时响应。
- **ZoneGuard 零遮挡硬避让与气泡防盖加固**：保护所有可交互控件、阵容切换与输入框，空间紧张时自动临时降档或收纳为 48×48 恢复胶囊；气泡全面升级 8 候选位 + 副轴避障微移，确保 `bubble ∩ petRect === 0` 且绝不遮挡关键按钮。
- **三角色多样动作与原版回归**：
  - **小克（11 态）× 8-bit 方块蟹 Clawd 忠实原画精修**：保留经典 `idle / think / eureka / sleepy / oops / cheer`，新增抱资料小跑 `carry`、放大镜审卷轴 `inspect`、叉腰鼓腮 `pout`，以及忠实于原画的**正面骑 8-bit 方块蟹举拳欢呼 `salute`** 与**半蹲与蟹击掌 `hifive`**（仅在特别表情、互动与 5 连击彩蛋中惊喜登场）；
  - **哈基米（8 态）× 正统原版本体回归 + 三元素变装表情**：恢复正统蓝紫粉双丸子猫娘为默认本体（补齐原版 `idle / cheer / think / oops / sleepy` 5 态与原版头像）；**1 H Hydrogen**、**10 Ne Neon**、**6 C Carbon** 三套变发换装归位为特色变装表情，在切换页面、点击轮换与待机微动作中自然演绎后淡回原版，也可在齿轮菜单「表情与变装」锁定常驻；
  - **龙龙（6 态）× 清亮纯雪白统一配色**：彻底移除浅色重暗黑阴影雾与绿通道偏色，全套 6 态（`idle` 待机 / `think` 看手机审阅 / `critic` 清亮雷云挑刺 / `cheer` 弯眼鼓掌 / `oops` 鼓腮傲娇 / `sleepy` 抱云安睡）统一对齐官方清亮纯雪白 + 薰衣草冰银色板，搭配清透薰衣草紫微光晕。

---

## 🚀 本地启动与 GitHub Pages 一键部署

```bash
# Python 3 本地预览
python -m http.server 8765
# 浏览器访问 http://127.0.0.1:8765/index.html
```

或将目录直接推送至 GitHub 仓库并在 **Settings → Pages** 启用静态发布，零构建、零外部 CDN 依赖。

---

## 📂 目录结构说明

```text
.
├── index.html                  # RelayOrbit v9.1 单文件交互工作台（离线可用）
├── relayorbit-skill.md         # 通用模型无关 SKILL.md（无 BOM，直接可用）
├── README.md                   # 项目说明与快速上手指南
├── CHANGELOG.md                # 版本更新日志
├── LICENSE                     # MIT 许可证
├── docs/preview/               # README 里的预览截图
└── assets/mascots/web/v8/      # 25 张 768px 无白边主立绘 + 9 枚头像 + hd/ 150 张 4:4:4 无损多倍率阶梯图
```

---

## 🔒 隐私与声明

- **隐私承诺**：RelayOrbit 为纯本地单文件网页应用，**不联网、不埋点、不收集任何用户数据**；你的阵容配置、前提清单、工作板内容、桌宠偏好与 9 枚探索勋章均仅保存在本机浏览器的 `localStorage` 中（键名：`relayorbit-v6-state`、`relayorbit-pet-v2`、`relayorbit-badges-v1`、`ro_task_ctx_v9`；旧版的 `relayorbit-v5-state`、`relayorbit-pet-v1` 会在首次打开时自动迁移并删除）。
- **商标与角色声明**：Claude、GPT、Gemini、DeepSeek 等分别为各自所属公司的商标。本项目的 Q 版角色为粉丝向原创吉祥物形象，与上述公司无任何关联，亦未获得其官方背书。
- **开源许可**：代码和 `relayorbit-skill.md` 采用 [MIT License](./LICENSE)；文档与提示词模板采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。角色图片为同人创作，不在上述许可范围内，未经作者许可请勿另作他用。

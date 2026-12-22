# 圣诞雪夜合集 · Christmas Collection

<p align="center">
  <img src="assets/logo.svg" alt="圣诞雪夜合集 Logo" width="88" />
</p>

> 一套专为 **Google Antigravity** 打造的圣诞三风格合集主题插件：在一个插件内完整收录 **极光雪夜**、**北欧暖冬**、**复古绘本** 三套截然不同的圣诞美学，每套均提供 **浅色 + 深色** 双模式配色（共 6 套预设、12 张专属动态 SVG 壁纸），在设置里即可随心一键切换。
>
> A rich Christmas theme collection plugin for **Google Antigravity** bundling 3 distinct festive aesthetics (**Aurora Snow Night**, **Nordic Cozy Winter**, **Vintage Storybook**), each with paired Light & Dark modes (6 presets & 12 animated SVG wallpapers total).

---

## 视觉预览 · Preview

### 1. 圣诞 · 极光雪夜（Aurora Snow Night）
三层流动极光幕布、圣诞老人与鲁道夫驯鹿雪橇划过夜空、流星与星尘尾迹、六层盛装圣诞树与礼盒、拉普兰雪村暖窗与冰湖倒影。

| 浅色版（Light） | 深色版（Dark） |
| :---: | :---: |
| ![极光雪夜浅色](assets/aurora-home-light.svg) | ![极光雪夜深色](assets/aurora-home-dark.svg) |

### 2. 圣诞 · 北欧暖冬（Nordic Cozy Winter）
常青松枝花环、丝绒红蝴蝶结与轻晃双金铃、冬青浆果与拐杖糖、三相位暖光串灯、黄铜三枝烛台摇曳烛火、糖霜姜饼屋与氤氲肉桂热可可。

| 浅色版（Light） | 深色版（Dark） |
| :---: | :---: |
| ![北欧暖冬浅色](assets/nordic-home-light.svg) | ![北欧暖冬深色](assets/nordic-home-dark.svg) |

### 3. 圣诞 · 复古绘本（Vintage Storybook）
维多利亚巴洛克烫金画框与卷草角饰、旋转十二芒伯利恒之星、八枚对称悬垂彩绘玻璃球与雪花挂件、哥特双尖塔大教堂玫瑰窗与欧洲圣诞彩灯老街，搭配远景雾镇、精装书微细纸纹与柔暗角。

| 浅色版（Light） | 深色版（Dark） |
| :---: | :---: |
| ![复古绘本浅色](assets/vintage-home-light.svg) | ![复古绘本深色](assets/vintage-home-dark.svg) |

---

## 包含预设 · Presets

| 预设名称 (`label`) | 模式 | 背景 / 文字 / 主色 | 风格定位 |
| :--- | :--- | :--- | :--- |
| **圣诞 · 极光雪夜** | `light` | `#EFF5F8` / `#142434` / `#14666B` | 清透冰蓝晨雪 + 极光青绿点缀 |
| **圣诞 · 极光雪夜** | `dark` | `#0B1422` / `#ECF2F8` / `#58D1AA` | 深邃极地夜空 + 翡翠极光与星尘 |
| **圣诞 · 北欧暖冬** | `light` | `#F7F2E8` / `#24211C` / `#265947` | 暖奶油羊皮纸 + 冷杉松绿与浆果红 |
| **圣诞 · 北欧暖冬** | `dark` | `#141C18` / `#EFEAE0` / `#6CB896` | 壁炉松林暮色 + 暖烛琥珀与薄荷绿 |
| **圣诞 · 复古绘本** | `light` | `#F6EFE1` / `#2A1F1B` / `#8C2C32` | 复古书页米白 + 勃艮第红与烫金边饰 |
| **圣诞 · 复古绘本** | `dark` | `#1A1416` / `#F2EAE0` / `#DC7278` | 丝绒酒红夜色 + 复古金箔与玫瑰红 |

- 全部 6 套预设均经过 **WCAG AA** 文字与语法高亮对比度校验。
- 全部 12 张壁纸为纯向量 SVG，零外部依赖，支持 `@media (prefers-reduced-motion: reduce)` 无障碍减动效模式。

---

## 安装方式 · Installation

### 方式一：直接克隆到 Antigravity 全局插件目录（推荐）

**macOS / Linux:**
```bash
git clone https://github.com/DreamOnly-Kell/agy-theme_christmas-collection.git ~/.gemini/config/plugins/christmas-collection
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/DreamOnly-Kell/agy-theme_christmas-collection.git "$env:USERPROFILE\.gemini\config\plugins\christmas-collection"
```

### 方式二：通过 `agy` CLI 安装

```bash
git clone https://github.com/DreamOnly-Kell/agy-theme_christmas-collection.git
agy plugin install ./agy-theme_christmas-collection
```

---

## 如何启用 · How to Apply

1. 安装后重启或刷新 Antigravity App（若未自动刷出）；
2. 打开 **Customizations > Plugins > 圣诞雪夜合集 · Christmas**，在 **Themes** 中选择喜欢的风格点击 **Apply**；
3. 或在 **Settings > Appearance > Preset** 中自由切换 **圣诞 · 极光雪夜** / **圣诞 · 北欧暖冬** / **圣诞 · 复古绘本**（配合 Light / Dark 外观模式自动适配，随时可恢复 `Default`）。

---

## 目录结构 · Structure

```text
christmas-collection/
├── plugin.json                     # 插件清单
├── README.md                       # 说明文档
├── LICENSE                         # Apache-2.0 协议
├── assets/
│   ├── logo.svg                    # 插件图标
│   ├── aurora-home-{light,dark}.svg
│   ├── aurora-chat-{light,dark}.svg
│   ├── nordic-home-{light,dark}.svg
│   ├── nordic-chat-{light,dark}.svg
│   ├── vintage-home-{light,dark}.svg
│   └── vintage-chat-{light,dark}.svg
└── themes/
    ├── aurora-{light,dark}.json
    ├── nordic-{light,dark}.json
    └── vintage-{light,dark}.json
```

---

## 二次定制与共创 · Customization & Contributing

- 在 Antigravity 对话中使用 `/theme`，可以让 AI 直接基于本合集微调配色、调整动效或新增你喜欢的圣诞子风格。
- 欢迎提 Issue 或 Pull Request 一起丰富这套节日主题合集！

## License

[Apache License 2.0](LICENSE)

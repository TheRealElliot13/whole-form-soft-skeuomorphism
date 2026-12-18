# Whole-Form Soft Skeuomorphism (WFSS)

> **Distinctive simplicity. Real structure. Controlled materiality.**

An open-source design methodology and **Agent Skill** for crafting distinctive, semantically accurate, whole-form soft-skeuomorphic app icons for macOS and iOS.

[English](#-english) | [中文](#-中文说明)

![WFSS Showcase Banner](assets/showcase-banner.png)

---

## English

### Why WFSS?

Most AI-generated app icons fall into predictable traps: generic metaphors (music → note, notes → notebook), floating symbols inside plain rounded squares, overly glossy 3D plastic textures, or cluttered miniature scenes.

**WFSS** fixes this by treating the entire squircle as one coherent physical object, surface, or structure—combining product-semantic accuracy, restrained tactile rendering, and strict iconographic reduction.

### Three Rendering Intensities

![WFSS Three Rendering Intensities](assets/levels-compare.png)

### Key Features

- **Product-First Semantics:** Separate *Subject*, *Activity*, and *Function* before choosing any visual style.
- **Familiar Archetype + Specific Twist:** Keep emotional warmth and instant legibility while anchoring the icon exclusively to one product.
- **5 Whole-Form Spatial Archetypes:** Monolithic Hardware Slab, Aperture / Tight Crop, Top-Down Cavity / Container, Modular Faceplate, and High-Contrast Standalone Exception.
- **3 Rendering Intensities:** From clean **Level 1 (Vector)** to **Level 2 (Structural & Tactile)** and **Level 3 (Expressive Material)**.
- **85/15 Color Rule & Anti-Slop Guardrails:** Built-in negative constraints to avoid generic AI tropes (stars, gold coins, neon halos, glossy tech bezels).
- **Prompt Construction & Critique Gate:** Structured 9-step prompt formula and diagnostic checklist for small-size recognition (down to 64 × 64 px).

### Repository Structure

```text
whole-form-soft-skeuomorphism/
├── SKILL.md                 # Core methodology & agent skill definition (v2.2.0)
├── README.md                # Project overview & installation guide
├── LICENSE                  # MIT License
└── assets/
    ├── showcase-banner.png  # Header banner showcase
    └── levels-compare.png   # Level 1 / 2 / 3 rendering intensity comparison
```

### Installation & Usage

#### Claude Code / Agent Skills
Copy `SKILL.md` into your local skills directory:
```bash
mkdir -p ~/.claude/skills/whole-form-soft-skeuomorphism
cp SKILL.md ~/.claude/skills/whole-form-soft-skeuomorphism/SKILL.md
```

#### Cursor / Codex / General LLM Workflows
Attach `SKILL.md` to your project context, system prompt, or custom instructions, then ask the model to:
- Brainstorm 3 distinct icon concepts for your app.
- Write a **Design Thesis** and an image-generation prompt.
- Critique an existing icon draft and suggest structural refinements.

---

## 中文说明

### 为什么需要 WFSS？

大多数 AI 生成的应用图标容易陷入几个常见问题：廉价的关键词隐喻（音乐=音符、笔记=本子）、在普通圆角矩形里塞一个悬浮符号、过度油腻的 3D 塑料质感，或者塞满细节的微型插画。

**WFSS（Whole-Form Soft Skeuomorphism）** 将整个 Squircle（圆角矩形）本身视为一个连贯的物理对象、表面或结构，结合精准的产品语义、克制的材质表现和严格的图标化减法，帮助你稳定产出有辨识度、经得起 64×64 小尺寸考验的 macOS / iOS 应用图标。

### 核心亮点

- **语义优先：** 先拆解产品的 *Subject（主题）× Activity（行为）× Function（功能）*，避免从单个关键词直接套模板。
- **熟悉原型 + 专属变体：** 保留日常物件的情感温度与一眼可读性，只通过一个关键特征锚定专属品牌身份。
- **五大整体构成原型：** 单体硬件块、取景框/紧裁切、俯视容器/凹槽、模块化面板、高对比独立物件。
- **三级渲染强度：** 涵盖 **Level 1（矢量轻拟物）**、**Level 2（结构与触感）** 与 **Level 3（表现性材质）**，按需选择最低有效强度。
- **85/15 配色与反 AI 俗套护栏：** 内置避坑清单，拒绝通用星星徽章、金币、霓虹光晕与无意义的高光塑料壳。
- **完整工作流：** 从概念发散、Design Thesis 撰写、9 步 Prompt 构建，到评审质检门禁与参考图语言提取。

### 如何使用

1. 将本仓库中的 `SKILL.md` 放入你的 Agent Skills 目录（如 `~/.claude/skills/whole-form-soft-skeuomorphism/`），或直接作为上下文附加给任意大模型。
2. 描述你的产品定位、核心功能与目标用户。
3. 让 AI 按照 WFSS 流程输出差异化概念、Design Thesis 或直接生成用于生图模型的提示词。

---

## License

This project is licensed under the [MIT License](LICENSE).
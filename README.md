<div align="center">

# Whole-Form Soft Skeuomorphism

**A design methodology for distinctive macOS and iOS app icons.**

`v2.2.0` &nbsp;·&nbsp; `MIT License` &nbsp;·&nbsp; `Standalone SKILL.md`

<br />

<img src="assets/showcase-banner.png" alt="WFSS App Icon Showcase" width="100%" />

</div>

<br />

## Overview

AI-generated app icons frequently default to visual clichés—a musical note for audio, a clapperboard for film—rendered as generic symbols floating inside glossy plastic bevels.

**Whole-Form Soft Skeuomorphism (WFSS)** is a standalone, dependency-free design specification written for LLMs and Agent Skills workflows. It replaces surface-level prompting with a structured decision pipeline: start from product semantics, treat the entire squircle as a unified physical object, and apply only the minimum rendering intensity required to communicate the idea.

---

## Core Architecture

WFSS organizes icon design into four sequential stages, prioritizing concept clarity over surface rendering.

| Stage | Focus | Key Mechanisms |
| :--- | :--- | :--- |
| **1. Semantics** | Define what the icon means before how it looks. | Subject × Activity × Function decomposition, *Familiar Archetype + Specific Twist*, and six metaphor families (A–F). |
| **2. Composition** | Make the squircle itself the object, not a frame. | Five whole-form spatial archetypes—hardware face, cropped window, top-down vessel, modular panel, and deliberate exceptions. |
| **3. Materiality** | Control tactile depth and visual restraint. | Three rendering intensities (L1–L3), the 85/15 functional accent rule, and strict anti-slop guardrails. |
| **4. Production** | Validate legibility and execution before delivery. | 9-step prompt structure, critique-before-render quality gate, 64 × 64 px legibility check, and Track A (Vector) / Track B (Composite) paths. |

---

## Three Rendering Intensities

WFSS does not treat higher rendering detail as higher quality. Always select the lowest level that expresses the concept clearly.

<div align="center">
  <img src="assets/levels-compare.png" alt="WFSS Three Rendering Intensities" width="100%" />
</div>

<br />

- **Level 1 — Vector**  
  Clean geometric forms, flat color planes, and minimal layering. Best for utility tools, stark brand systems, and icons that rely on silhouette alone. Maps to Track A (Vector-Native).

- **Level 2 — Structural & Tactile**  
  The default sweet spot. Introduces physical construction—recesses, seams, bevels, and subtle depth—without distracting surface textures.

- **Level 3 — Expressive Material**  
  Reserved for concepts where a specific real-world material (optics, woven textile, brushed metal, velvet) directly reinforces product identity. Maps to Track B (Layered Composite).

---

## Getting Started

WFSS requires no scripts, build steps, or external dependencies. The entire methodology lives in [`SKILL.md`](SKILL.md).

### Direct Chat Use

Copy the contents of [`SKILL.md`](SKILL.md) and paste it into any LLM conversation (Claude, ChatGPT, Gemini, etc.), or provide the direct file link if your client supports URL reading.

### Agent Skills Installation

Clone the repository into your tool's skills directory. For example, in Claude Code:

```bash
git clone https://github.com/TheRealElliot13/whole-form-soft-skeuomorphism.git ~/.claude/skills/whole-form-soft-skeuomorphism
```

For project-level usage, clone into `.claude/skills/whole-form-soft-skeuomorphism` or reference `SKILL.md` directly in your workspace rules (Codex, Cursor, and other compatible agents).

---

## Usage Examples

Once `SKILL.md` is loaded, guide the model step by step rather than jumping straight to image generation.

**Explore Concepts**
```text
Using WFSS, propose 3 distinct icon directions for a macOS local audio recorder.
Break down product semantics first, avoid clichés, and recommend a rendering level
for each direction. Do not write image prompts yet.
```

**Generate a Prompt**
```text
Proceed with Direction 2 at Level 2 (Structural & Tactile). Output the full
9-step image-generation prompt and run a 64×64 legibility check.
```

**Critique an Existing Icon**
```text
Review this icon draft against WFSS. Evaluate concept and whole-form composition
first, then check rendering intensity, 85/15 color discipline, and unnecessary details.
```

---

## Repository Structure

```text
whole-form-soft-skeuomorphism/
├── SKILL.md                    # Complete WFSS v2.2.0 methodology & YAML frontmatter
├── README.md                   # Project overview and quick start
├── LICENSE                     # MIT License
└── assets/
    ├── showcase-banner.png     # Whole-form icon showcase
    └── levels-compare.png      # Level 1–3 rendering intensity comparison
```

---

## Context & License

WFSS builds upon contemporary soft skeuomorphism, industrial design restraint, and established small-size icon legibility practices, synthesized into a repeatable workflow for AI-assisted design.

Released under the [MIT License](LICENSE).
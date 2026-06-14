# Zhudian Illustrations

`zhudian-illustrations` is a Codex skill for generating Chinese article body illustrations in the user's “竹点” panda IP style.

It turns Chinese articles, tutorials, product notes, workflows, methods, and conceptual explanations into quiet hand-drawn 16:9 illustrations with a clean white background, black-and-white panda character, sparse bamboo-green accents, and short Chinese handwritten labels.

## What It Does

- Creates illustration shot lists for Chinese articles and tutorials.
- Generates standalone 16:9 body illustrations.
- Keeps the recurring “竹点” panda character involved in the core action.
- Uses a warm, sparse, hand-drawn article-illustration style instead of PPT diagrams or commercial mascot art.
- Provides prompt templates and QA rules for iteration.

## Install

Clone this repository into your Codex skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone git@github.com:logyxiao/zhudian-illustrations.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/zhudian-illustrations"
```

Restart Codex or reload skills after installation.

## Usage

Invoke the skill explicitly:

```text
Use $zhudian-illustrations 为这篇中文文章设计并生成 4 张竹点手绘正文配图。
```

Typical requests:

```text
Use $zhudian-illustrations 给这篇软件教程生成正文配图 shot list。
```

```text
Use $zhudian-illustrations 为 AeroSpace 入门教程生成 4 张正文插图。
```

```text
Use $zhudian-illustrations 把这段产品方法论改成一张白底手绘解释图。
```

## Skill Structure

```text
zhudian-illustrations/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── zhudian-ip-reference.png
└── references/
    ├── composition-patterns.md
    ├── prompt-template.md
    ├── qa-checklist.md
    ├── style-dna.md
    ├── upstream-attribution.md
    └── zhudian-ip.md
```

## Visual Direction

The default visual IP is “竹点”: a small panda who likes observing, recording, organizing, planting, reading, and creating. In every useful image, 竹点 should perform the core conceptual action rather than appear as decoration.

The style is:

- pure white or near-white background
- black-and-white hand-drawn line art
- sparse bamboo-green accents
- a few short Chinese handwritten labels
- generous whitespace
- quiet, warm, and article-friendly

Avoid:

- PPT-style diagrams
- commercial mascot posters
- sticker sheets
- dense explainers
- real UI screenshots
- copying the full IP reference sheet layout

## Attribution

This skill's workflow structure and parts of its style organization are adapted from [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) by Ian.

The default visual IP has been changed from “小黑” to the user's “竹点” panda character. See `references/upstream-attribution.md` and `LICENSE` for license details.

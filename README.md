<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/MohMan9/aperture-desk"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/MohMan9/aperture-desk/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/MohMan9/aperture-desk/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="MohMan9/aperture-desk star, fork and clone history" src="https://opensourceads.com/api/widget/MohMan9/aperture-desk/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/MohMan9/aperture-desk"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/MohMan9/aperture-desk/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/MohMan9/aperture-desk/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="MohMan9/aperture-desk sponsor" src="https://opensourceads.com/api/widget/MohMan9/aperture-desk/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/MohMan9/aperture-desk/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/MohMan9/aperture-desk/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/MohMan9/aperture-desk/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">Aperture Desk</h1>

<p align="center">A cinematic storyboard and video-prompt planning skill for image and video generation workflows, mirrored from CINEMA DNA.</p>

<p align="center">
  <img src="assets/fantasy-brand/fantasy-logo.png" alt="FANTASY logo" width="160">
</p>

<p align="center">
  <a href="https://github.com/MohMan9/aperture-desk"><img src="https://img.shields.io/github/stars/MohMan9/aperture-desk?style=social" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/last-commit/MohMan9/aperture-desk" alt="Last commit">
  <img src="https://img.shields.io/github/issues/MohMan9/aperture-desk" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/MohMan9/aperture-desk" alt="Primary language">
</p>

## Table of contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Output modes](#output-modes)
- [Chinese fixed prompt format](#chinese-fixed-prompt-format)
- [HTML workspace](#html-workspace)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

Aperture Desk is a repository that mirrors the **CINEMA DNA** Agent Skill (`cinema-dna-21x9x3`). The skill is a director-style planning tool for image generation, storyboards, shot lists, AI directing, cinematography, and video-generation prompts. It turns a story, a character, a scene, or a reference image into cinematic stills and reusable video prompts, with continuity checks and an optional HTML workspace.

The skill handles creative judgment, prompt writing, and generation orchestration. Actual image or video generation is performed by whatever image or video backend is available in your environment. The skill itself does not ship with models, API keys, or a video generation service.

Prompts are delivered in Chinese by default, and the video prompt work is primarily adapted to Seedance 2.5. Other backends should be adjusted to their actual capabilities.

## What it does

- Designs cinematic frames from a story or reference, based on camera position, character relationships, practical light sources, and color distribution.
- Produces single frames, triptychs (three shots), or nine-shot storyboards (3×3 layouts).
- Writes complete Chinese video prompts covering camera movement, action, light, sound, and shot continuity.
- Plans how many storyboard images, edit shots, and generated clips a scene needs, without forcing a fixed shot count.
- Generates a text-based HTML workspace that lays out storyboards and prompts for copying.

Film look and color design are handled as visual decisions (light, color, grain, and material). The project does not include LUT files or a standalone filter engine.

## Features

| Area | What the repository provides |
| --- | --- |
| Storyboards | Single-frame, three-shot, and nine-shot output with independently saved source images |
| Video prompts | Full Chinese prompt text with reference roles, motion start and end, camera path, lighting, and sound |
| Continuity | Separate tracking of art style, character identity, and per-shot state, plus a state ledger check |
| Prompt structure | A fixed nine-section Chinese template and a structure and language checker |
| HTML workspace | Offline-capable page showing shots, reference usage, and prompts, with copy and TXT download |
| Nine-shot compositing | Python with Pillow backend, plus a PowerShell entry point for Windows |
| Storyboard rehearsal | A separate Beta tool (`分镜预演台`) for arranging assets and shot groups before delivery |
| Jimeng variant | A separate Jimeng-oriented skill package under `jimeng/` |
| Examples | Triptych images, a prompt workspace example, and two full prompt examples |

## Quick start / Installation

Install the skill from the upstream repository with the skills CLI:

```bash
npx skills add dacnay816y62-hub/cinema-dna-21x9x3 --skill cinema-dna-21x9x3
```

You can also download the upstream repository as a ZIP and install it according to your assistant's skill rules. The install and invocation identifier is `cinema-dna-21x9x3`.

Once installed, invoke the skill in your assistant:

```text
使用 $cinema-dna-21x9x3。
把“清晨，一位旅人隔着车窗看见即将离开的家乡”设计成三个连续电影镜头。
先给完整中文提示词，写清导演构图、运镜、光线、胶片质感与镜头衔接。
```

If you want the nine-shot compositing scripts to run with Python, install their dependencies:

```bash
pip install -r scripts/requirements-storyboard.txt
```

## Usage

### Example prompts

Triptych for a short scene:

```text
使用 $cinema-dna-21x9x3。
清晨的老公寓，一家人已经开始吃饭，一个人却迟迟没有入座。
生成三个连续镜头，暖色自然光，人物始终在做事。
三个镜头要有不同的观看位置，保留独立源图，再拼成纵向三联。
```

Prompts only, with no image generation:

```text
使用 $cinema-dna-21x9x3。
设计一组雨中赛车的三联镜头，强调速度、视线阻挡和赛场压力。
只给精简的中文镜头说明与完整中文提示词，不生成图片。
```

Fixing a single failed shot:

```text
第 5 镜的人物服装和第 1 镜不一致。
只修第 5 镜，保留它原有的剧情功能、动作、机位和光线。
其他镜头不重做，替换完成后重新拼版。
```

### Scripts

Build the HTML workspace from an existing storyboard and TXT prompts (the manifest path is a placeholder you supply):

```bash
python scripts/build_prompt_html.py 任务目录/交付清单.json
```

The manifest format and path rules are described in [`references/delivery-contract.md`](references/delivery-contract.md).

Check a prompt file's structure and language (this checks form only, not video quality):

```bash
python scripts/check_prompt_template.py
```

Other scripts in `scripts/` include `compose_nine_shot_storyboard.py` (Python/Pillow compositing), `compose-nine-shot-storyboard.ps1` (PowerShell entry point), `build_rehearsal_html.py`, and `check_plan.py`. For how the project expects them to be run, see [`references/testing.md`](references/testing.md) and the Chinese usage note in [`references/九镜拼版使用说明.md`](references/九镜拼版使用说明.md).

## Output modes

| Mode | Best for | Delivered |
| --- | --- | --- |
| Single frame | Settling one visual direction or key moment | 1 widescreen frame |
| Triptych | Three information changes within one event | 3 independent shots + 1 vertical triptych |
| Nine-shot | Continuous action, relationships, or a full short scene | 9 independent shots + 3 triptychs + 1 3×3 overview |

The default is a triptych when no count is specified. Nine-shot is used when explicitly requested. Your requested count and delivery format take priority.

The repository name refers to a 21:9 widescreen direction. Current shot prompts target approximately 2.39:1 by default. Strict 21:9 and 2.39:1 are not identical, so specify exact dimensions when they matter.

## Chinese fixed prompt format

Each video segment is delivered as one filled Chinese text body with these sections, in order:

片段任务 → 素材绑定 → 场景与起始状态 → 分镜时间轴 → 摄影机与焦点 → 表演与物理反馈 → 光线与画风 → 声音与台词 → 结束状态与限制

- Blank template: [`assets/提示词模板/完整视频提示词模板.txt`](assets/提示词模板/完整视频提示词模板.txt)
- Full multi-shot example: [`examples/工作台示例/完整视频提示词.txt`](examples/工作台示例/完整视频提示词.txt)
- Single-shot example: [`examples/中文提示词示例/檐下递灯.txt`](examples/中文提示词示例/檐下递灯.txt)
- Format and sourcing notes: [`references/中文固定模板规范.md`](references/中文固定模板规范.md)

The workspace rejects missing sections, empty sections, leftover placeholders, or English prose by default. A manifest segment may set `"prompt_format": "自由格式"` when a user explicitly asks for a custom format.

## HTML workspace

1. Open the workspace page, [`examples/分镜与提示词.html`](examples/分镜与提示词.html).
2. Review the segment's storyboard and reference usage.
3. Copy the full prompt.
4. Bind the matching assets listed in the manifest.
5. Generate in the video platform you choose.

The page does not depend on a CDN and offers TXT download. If the browser blocks clipboard access, the text is shown for manual selection. The workspace is not a video model and does not submit paid jobs. A video player appears only when a real video file exists.

Reference files:

- [Chinese usage notes (TXT)](工作台使用说明.txt)
- [Template source](assets/prompt-workspace/template.html)
- [Example manifest](examples/工作台示例.json)

GitHub file pages show source code. To use the workspace, download the repository and open the HTML file locally.

## Project structure

<details>
<summary>Top-level layout (from the tracked file tree)</summary>

```text
.github/workflows/storyboard.yml   CI workflow for storyboard checks
SKILL.md                           Skill rules (primary entry)
README_EN.md                       English guide
agents/openai.yaml                 Agent configuration
assets/                            Brand spec, logo, prompt template, workspace template, rehearsal tool source
cases/                             Racing short-film case study
examples/                          Triptych images, workspace example, prompt examples
jimeng/                            Jimeng variant skill package
references/                        Specifications, protocols, and research notes
scripts/                           Build, check, compose, and test scripts
tests/                             Regression case notes
分镜预演台/                         Storyboard rehearsal Beta (README and HTML)
```

</details>

Key reference documents include `references/director-workflow.md`, `references/seedance-25-profile.md`, `references/delivery-contract.md`, `references/story-state-continuity.md`, and `references/style-reference-fidelity.md`.

## Development

Clone the repository and install the Python dependencies used by the compositing scripts:

```bash
git clone https://github.com/MohMan9/aperture-desk.git
cd aperture-desk
pip install -r scripts/requirements-storyboard.txt
```

Test files live in `scripts/` (`test_check_plan.py`, `test_prompt_html.py`, `test_prompt_template.py`, `test_rehearsal_builder.py`, `test_storyboard.py`) and regression case notes are in `tests/regression-cases.txt`. Read [`references/testing.md`](references/testing.md) for the project's testing guidance before changing scripts.

When editing prompts or the workspace:

- Keep prompt bodies in Chinese and follow the nine-section template.
- Rebuild the HTML workspace after changing any TXT file.
- Keep image, TXT, and video paths relative when sharing a task folder.

## Contributing

Contributions are welcome through standard GitHub workflow:

```bash
git clone https://github.com/MohMan9/aperture-desk.git
cd aperture-desk
git checkout -b your-change
# make your edits, then run the relevant scripts and tests
git commit -am "Describe your change"
git push origin your-change
```

Then open a pull request on GitHub. Keep changes focused, and note in the pull request which scripts you ran.

## License

This repository does not include a LICENSE file in its tracked files, so no license is stated here. Check the upstream project, [dacnay816y62-hub/cinema-dna-21x9x3](https://github.com/dacnay816y62-hub/cinema-dna-21x9x3), for its licensing terms before reuse.

## Provenance and credits

This repository mirrors **CINEMA DNA** (`cinema-dna-21x9x3`) by the upstream author, [dacnay816y62-h

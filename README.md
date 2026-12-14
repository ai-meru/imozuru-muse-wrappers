# imozuru-muse-wrappers

[Japanese](README.ja.md) | **English**

A collection of wrappers for using MaryCache's [imozuru](https://github.com/MaryCache/imozuru) research skill in Muse.

## Overview

imozuru is a research skill that explores unfamiliar fields by following leads from one to the next through terminology, key figures, media outlets, citations, and authors. It saves the original texts without summarizing them. Its companion skill, imogui, synthesizes the collected original texts into verified insights.

These skills were written for agent environments such as Claude Code, Codex CLI and Antigravity CLI. In Muse, some of these assumptions differ (there are no slash commands, the research folder is in a different location, the available search methods differ, and the network is configured so that hostnames resolve to IP addresses within a reserved range). This repository contains **only thin wrapper skills for Muse**, designed solely to accommodate these differences:

| Path | Contents |
| --- | --- |
| `imozuru-muse/` | Wrapper for imozuru (SKILL.md + skill.yaml) |
| `imogui-muse/` | Wrapper for imogui (SKILL.md + skill.yaml) |
| `manifest.json` | Package metadata, including the pinned upstream commit |
| `INSTALL.md` / `INSTALL.ja.md` | Installation instructions (English / Japanese) |
| `SHA256SUMS.txt` | SHA-256 checksums for the wrapper files in this repository |

The upstream skills themselves are **not** included. The upstream `SKILL.md` is the authoritative source for the procedures. Each wrapper contains only Muse-specific adaptations (natural language triggers, save locations, search methods, environment variables, and operational notes).

## Upstream

- Repository: https://github.com/MaryCache/imozuru
- Supported upstream version: **3.0.0**
- Pinned commit: `21740091581f35d6d6e15dfa4c31b7fa84581c59`
- Upstream license: MIT (see the upstream repository)

When a new upstream version is released, the wrappers may need to be reviewed. The pinned commit in `manifest.json` is the version these wrappers were verified against.

## Requirements

- Muse's custom skills directory (`~/workspace/custom-skills/` by default) is available.
- Python 3.10 or later is available to run the upstream scripts (an upstream requirement).
- Git is available for downloading and installing the files.

## Install

Give this repository's URL to Muse and ask it to install the skills according to [INSTALL.md](INSTALL.md). Summary of the steps:

1. Clone the upstream repository and check out the pinned commit.
2. Copy `skills/imozuru/` and `skills/imogui/` from the upstream repository into your Muse custom skills folder **without modifying them**.
3. Copy `imozuru-muse/` and `imogui-muse/` from this repository next to them (all four skills must be placed as sibling directories in the same folder, since imogui references `../imozuru/` via a relative path).

No user data is included, and the wrappers declare no scheduled jobs.

## Usage

After confirming that `imozuru-muse` and `imogui-muse` appear in Muse's skill search, invoke them in natural language (Muse has no slash commands):

- Ask Muse to investigate an unfamiliar field using `imozuru-muse` (following leads through terminology, key figures, media outlets, citations, and authors).
- Ask Muse to synthesize collected original texts into verified insights using `imogui-muse`.

`imozuru-muse` saves the collected original texts without summarizing them (with the wrappers adapting the Muse research folder location, search methods, and Muse VM operational settings; `dashboard.py --serve` is not used), and `imogui-muse` integrates those texts into verified insights.

## What is NOT in this repository

- The upstream imozuru / imogui skills (fetch them from MaryCache/imozuru at the pinned commit).
- Any research output produced with the skills.

## License

The wrappers in this repository are released under the MIT License — see [LICENSE](LICENSE). Copyright (c) 2026 Meru.
The upstream skills are copyrighted by their author and are likewise MIT-licensed; see the upstream repository for the license text.

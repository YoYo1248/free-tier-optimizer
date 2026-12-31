# Free Tier Optimizer

[![Skills.sh installs](https://skills-badge.vercel.app/badge/yoyo1248/free-tier-optimizer?label=installs)](https://skills.sh/?q=free-tier-optimizer)
[![GitHub Stars](https://img.shields.io/github/stars/YoYo1248/free-tier-optimizer?style=flat)](https://github.com/YoYo1248/free-tier-optimizer/stargazers)

**[中文使用指南](README.zh-CN.md) · [English](README.md)**

How many people can use your app before you hit a free-tier limit? Which change would actually help them?

Free Tier Optimizer is a Codex skill for solo developers and small teams. Use it before you pick a stack, halfway through a build, or when traffic grows faster than your user count. It answers in your language.

**中文用户可以直接用中文提问。** 这个技能帮你估算免费额度能支撑多少用户，找出最先触顶的平台，并决定先改哪里。[中文算例](docs/example.zh-CN.md) · [中文评估表](docs/report.zh-CN.md)

## Quick install

With Node.js installed, run this from your project directory.

```bash
npx skills add YoYo1248/free-tier-optimizer --skill free-tier-optimizer
```

Start a new Codex session in that project and try a prompt below.

**Manual install** — Copy the entire [free-tier-optimizer folder](skills/free-tier-optimizer) into your project's `.agents/skills/` directory, keeping the files inside it together.

**Planning a product**

> $free-tier-optimizer I'm building a photo journal for 500 daily users. Each uploads three photos and browses ten times a day. Compare two simple stacks. Which free-tier limit would I hit first?

**Working on an existing app**

> $free-tier-optimizer Trace the path from opening the home page to saving the first note. Find the biggest source of wasted requests or bandwidth. Estimate how much the first fix would help without making the app slower.

**Investigating a spike**

> $free-tier-optimizer User numbers stayed flat but outbound traffic doubled. Use this anonymized usage summary to separate changes in visit frequency, cache misses and response size. Tell me what to check first.

## What a result looks like

A photo journal serves 5 MB per active user per day. Switching to thumbnails cuts that to 2 MB. How far does the saving go?

| Estimated daily users supported | Before | After |
| --- | ---: | ---: |
| Bandwidth limit | 600 | 1,500 |
| Compute limit | 1,200 | 1,200 |
| **Combined limit** | **600** | **1,200** |

In this fictional example, bandwidth falls by 60% and capacity doubles. Compute now limits growth. [See the calculation](skills/free-tier-optimizer/references/capacity.md), including why the current month's remaining allowance might only support 800 daily users.

## Scope

The skill starts with read-only analysis. It works with assumptions if you have no traffic yet. For an existing product, compare its estimates with aggregate usage in your provider dashboards. Never share credentials or personal records.

[Skill instructions](skills/free-tier-optimizer/SKILL.md) · [Assessment template](skills/free-tier-optimizer/references/report.md)

---

The [install badge](https://github.com/JungHoonGhae/skills-badge) uses aggregate [Skills.sh](https://skills.sh/docs/faq) data. `available` means a count could not be retrieved. Manual installs and installs with telemetry disabled are excluded. Counts do not measure unique users.

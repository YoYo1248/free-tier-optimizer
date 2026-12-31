# 免费额度下的性能优化 · Free Tier Optimizer

[![Skills.sh installs](https://skills-badge.vercel.app/badge/yoyo1248/free-tier-optimizer?label=installs)](https://skills.sh/?q=free-tier-optimizer)
[![GitHub Stars](https://img.shields.io/github/stars/YoYo1248/free-tier-optimizer?style=flat)](https://github.com/YoYo1248/free-tier-optimizer/stargazers)

[English](README.md)

一个给独立开发者和小团队使用的 Codex 技能。项目刚起步时，用它估算免费方案能支撑什么规模。开发到一半时，用它找出哪一步拖慢用户、消耗最多额度，以及先改哪里最划算。

> 例如，一款图片笔记应用把出站流量减少了 60%。免费额度下的预计承载量从 600 提高到 1,200 日活，接下来先碰到的是计算调用上限。[查看完整推算](docs/example.zh-CN.md)

这是虚构算例。实际结果取决于产品用法、套餐、账户共享情况和用户体验要求。

## 一键安装

在已安装 Node.js 的电脑上，进入项目目录，打开终端运行以下命令。

```bash
npx skills add YoYo1248/free-tier-optimizer --skill free-tier-optimizer
```

安装完成后，在项目中新开 Codex 会话，复制下方任意一句中文提问即可。

**手动安装**　将 [free-tier-optimizer](skills/free-tier-optimizer) 整个目录复制到项目的 `.agents/skills/` 下，保留其中的 `agents` 和 `references`。也可以阅读 [中文方法说明](docs/guide.zh-CN.md)、英文版 [SKILL.md](skills/free-tier-optimizer/SKILL.md) 和 [评估表](docs/report.zh-CN.md)。

## 直接这样问

**还没开始开发**

> 用 $free-tier-optimizer 帮我规划一款图片笔记应用。用户每天上传 3 张图片、浏览 10 次。我想先用免费方案服务 500 日活。请比较两种简单架构，指出最先会遇到的限制。

**已经有代码**

> 用 $free-tier-optimizer 从打开首页到保存第一条记录走一遍。检查重复请求、整包下载和高峰响应时间，给出最值得做的三项改动，以及每项对免费承载量的影响。

**已经有用户**

> 用 $free-tier-optimizer 分析这份脱敏报表。用户数没怎么变，出站却翻倍了。请区分访问频次、缓存失效和每次返回量的影响，告诉我怎么验证。

## 会得到什么

- 按平台列出的免费额度、限制和估算依据。
- 本周期剩余容量、长期承载量和响应速度的分别判断。
- 有优先顺序的改进建议，以及验证和回退方法。

优化前后可以直接对照服务商后台的用量变化。默认从本地只读分析开始。没有后台数据也能先做情景估算。无需在对话或仓库中提供密码、密钥或用户明细。

---

安装徽章通过[第三方服务](https://github.com/JungHoonGhae/skills-badge)展示 [Skills.sh](https://skills.sh/docs/faq) 的汇总安装量。显示 `available` 时暂时没有可读取的数字。手动安装和关闭遥测的安装不计入，安装量不能代表独立用户数。

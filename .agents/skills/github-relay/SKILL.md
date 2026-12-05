---
name: github-relay
description: Gemini 与 Antigravity 通过 GitHub 仓库 ai-workspace 接力工作的流程。当用户说“继续”“接力”“换边”，或在本仓库开始、结束一项工作时使用：开工先读 PROGRESS.md，收工更新进度并提交推送，确保另一边能无缝接手。
---

# GitHub 接力（Gemini × Antigravity）

本仓库（he-dev-ai/ai-workspace）由 Gemini 和 Antigravity 轮流接力。执行本 skill 时遵守 AGENTS.md 的全部规则，并按下面流程操作：

## 接手（开工时）
1. 读取仓库根目录的 AGENTS.md 和 PROGRESS.md。
2. 确认基于 main 分支最新提交；如在本地工作，先拉取最新代码。
3. 按 PROGRESS.md 中“下一步”继续；如果用户给了新任务，以新任务为准，并同步更新 PROGRESS.md 的“正在做”。

## 交棒（收工时）
1. 更新 PROGRESS.md：已完成、正在做到哪一步、下一步第一件事、注意事项，写到接手方不用猜的程度。
2. 提交并推送全部改动后再结束，不要留下未提交的工作。
3. 回复用户时用一句话说明：本次做了什么、已提交、另一边可直接说“继续”接手。

## 安全
- 绝不把密码、API 密钥、访问令牌写进仓库任何文件。
- 同一时间只由一边动手；大改动先建分支，确认后再合并到 main。

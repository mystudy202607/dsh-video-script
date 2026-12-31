---
name: dsh-video-script
description: "把 B 站选题做成 2:35–2:50 视频脚本卡：3 秒钩子、3 段主体、证据、限制、下期钩子，并生成标题、封面字、简介、标签、置顶评论和发布检查。用于 DeepSeek Harness 实战、开源项目拆解、AI 学习实验、插件/skill 演示。"
---

# DSH Video Script

Use when the user wants a B站 video script, a production card, or a pre-publish check. This skill turns a topic or asset into a 2:35–2:50 short-video script. It does not publish.

## Inputs

Ask only for what is missing:

- Topic or asset, column, target audience.
- Real evidence: files, URLs, results, screenshots.
- Own skill/plugin repo URL, if it is shown.
- Target length, activity, title preference.
- Previous video's 48h data, if available.

If no topic is given, propose 3 candidates with one sentence each; don't start writing until one is chosen.

## Workflow

1. Pick one column. If the previous video used the same column, switch to a different one.
2. Write one falsifiable claim. List 2–3 evidence items. Missing evidence gets marked “待验证”; never invent.
3. Output the 8-field card: 主题 / 观众 / 风格 / 配色 / 节奏 / 结构 / 时长 / 字幕.
4. Script with timecodes:
   - 0:00–0:03 hook: result, conflict, or number; no greeting.
   - 0:03–0:15 who it is for and the problem.
   - 0:15–2:15 three beats or a demo. One idea plus one piece of evidence per beat.
   - 2:15–2:30 limitation or contrarian point.
   - 2:30–2:50 next hook plus one CTA.
5. Three titles: one specific object, one question or conflict, one number or result. DSH videos include DeepSeek Harness or DSH.
6. Cover text: max two lines. The first line names the object; the second states the promise.
7. Description: 2–3 sentence summary, repo URL if an own skill/plugin is shown, source credit, AI declaration, original declaration.
8. Tags: `AI开源先锋计划`, `DeepSeek Harness`, `DSH`, plus 3–6 topic tags.
9. Pinned comment: repo URL if any, one question, next hook.
10. Publish checklist: self-made/original; AI declaration; original declaration; no unauthorized image, audio, or text; no invented data; an own skill/plugin is open-source and its URL appears in the video, description, and pinned comment; no bought traffic; no false official claim.

## Hard rules

- The upload must mark the video self-made/original. Also disclose AI-generated content. Original means self-created, not copied or reposted; it does not mean AI was not used.
- If an own skill/plugin is shown: it must be open-source, installable, and tested. Say “已开源”; put the repo URL in the video picture, description, and pinned comment. If it is not finished, tested, or open-sourced, do not present it as released.
- Keep 2:35–2:50. If the topic needs a longer tutorial, output a short hook plus a separate long-form outline; do not pad the short video.
- Chinese, short sentences, concrete. Remove empty AI phrases and generic encouragement.
- Do not show another creator's plugin as the user's own; do not claim another creator's endorsement.
- The skill only creates the script and checklist. The user or agent publishes.

## Output format

Use this order:

1. 8-field production card.
2. Claim and evidence.
3. Script with timecodes.
4. Three titles.
5. Cover text.
6. Description.
7. Tags.
8. Pinned comment.
9. Publish checklist.
10. Open questions that block production.

## Example prompt

“用 dsh-video-script 给这个选题出脚本卡：DeepSeek Harness 工作记忆插件，AI 怎么记住一个开源项目；时长 2:40；展示自己的插件，仓库 https://github.com/mystudy202607/dsh-work-memory；本期没有 48h 数据。”

---
name: dsh-video-script
description: "把 B 站选题做成视频脚本卡：教程/工作记忆 2:35–2:50，或 TUI 短片 3:20–3:45（前期低成本 1080p30）。教程输出钩子、主体、证据、限制、下期钩子；TUI 模式先研究 2–3 个同风格视频/创作者 GitHub/制作分享/音乐/工具，每期至少 1 个新点，再输出分镜、credits 和发布检查。可做跨领域（历史/科学/社会等）、DSH 新 skill 实测。用于 DeepSeek Harness 实战、开源项目拆解、AI 学习实验、插件/skill 演示、TUI 短片。"
---

# DSH Video Script

Use when the user wants a B站 video script, a production card, or a pre-publish check. This skill turns a topic or asset into a 2:35–2:50 tutorial script or a 3:20–3:45 TUI short-film script. It does not publish.

## Inputs

Ask only for what is missing:

- Topic or asset, column, target audience.
- Format: 教程/工作记忆 (2:35–2:50) or TUI 短片 (3:20–3:45); default is tutorial. If TUI, read the user's `B站TUI短片_参考库.md` if present, and ask for the reference BVIDs/repos if not in the file.
- Real evidence: files, URLs, results, screenshots.
- Own skill/plugin repo URL, if it is shown.
- Music/audio source and license for TUI mode; art/character source and license.
- Target length, activity, title preference.
- Previous video's 48h data, if available.

If no topic is given, propose 3 candidates with one sentence each; don't start writing until one is chosen.

## Workflow

1. Pick one column and format. If the previous video used the same column, switch to a different one. Tutorial/work-memory uses the timecodes below; TUI short film uses the TUI mode below.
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
10. Publish checklist: self-made/original; AI declaration; original declaration; no unauthorized image, audio, or text; no invented data; an own skill/plugin is open-source and its URL appears in the video, description, and pinned comment; **B站发布必须绑定当前有效活动：`mission_id` + 对应 `topic_id`，tags 带活动名；只写 tag 不算；上传前查当前活动、上传后核验；没有活动绑定就不发**; no bought traffic; no false official claim.
11. Money check: don't count views as income; only actual B站贝壳/activity payout counts. Check creator-incentive eligibility (fan/play/电磁力/credit) and write "未达标" if so; never claim a payout before it arrives.

## TUI short film mode (3:20–3:45)

Use when the chosen format is TUI 短片 / AI 视角. Do not apply the tutorial timecodes blindly.

1. Reference research (required): read 2–3 个同风格 B站 videos' descriptions and pinned comments; open the linked GitHub repos; read the creators' making-of videos/repos where available; record BVID, title, author, views, duration, repo, license, music, tools/models, credits, and “可学/不可学”. Study at least one **new** creator/technique this time, not only the usual names. If no references are provided, search B站/GitHub; if unavailable, write “待验证” and don't invent links.
2. Learn a pattern, not a copy: no Mili/`world.execute(me)`/`world.search(you)` or other reference music/lyrics; no reference characters, art, titles, or exact storyboards. No-license repos are study-only; MIT repos keep copyright/license/attribution; CC BY-NC-SA art is non-commercial/share-alike and must not be used in monetized content. Every TUI short must add **at least 1 new point** (technique/structure/domain/music/form/interaction); do not reuse your own previous film's storyboard, visuals, characters, title or music; technical utilities may be reused.
3. Music: only user-approved `AI背景音乐` or CC0/licensed audio; write track, artist, license, source. If music license is unknown, mark “待验证” and do not publish.
4. Story beats (skeleton, adjust to the music): 0:00–0:15 TUI boot/hook; 0:15–1:10 setup; 1:10–2:10 turn; 2:10–3:10 climax; 3:10–3:45 credits/next hook. Keep one core idea; don't pad.
5. Visual: code-rendered TUI (Canvas 2D/WebGL/SVG/HTML + headless browser + FFmpeg), DSH/terminal UI, AI voice, no stock footage; **前期 1080p30 是标准**; 1080p60/4K60 only if extra cost is negligible and it does not push past 1 hour; if 4K is much more expensive or slower than 1080p, use 1080p30; no paid GPU/extra API/asset purchases to chase 4K; do **not** reuse previous films' storyboard/visuals; reuse only technical utilities if needed. AI image/video must be disclosed and licensed.
6. Credits are part of the deliverable: music (title/artist/license/source), code repo/license, AI models/tools, characters/art license, inspiration BVIDs, “非官方/与谁无关”, flashing warning if any, original + AI declarations. Put them in the video end, description, and pinned comment/credits block.
7. Open-source: own TUI code/prompts under MIT; use open-source repos with license and attribution; never claim a reference repo as your own. If the user's own skill/plugin appears, follow the existing open-source URL rule.
8. Output: reference table (what to learn / what not to copy + one new creator/technique), 8-field production card, claim/evidence, beats, **this episode's new point**, credits, three titles, cover, description, tags, pinned comment, checklist. Mark missing licenses/evidence as blockers.

## Hard rules

- The upload must mark the video self-made/original. Also disclose AI-generated content. Original means self-created, not copied or reposted; it does not mean AI was not used.
- If an own skill/plugin is shown: it must be open-source, installable, and tested. Say “已开源”; put the repo URL in the video picture, description, and pinned comment. If it is not finished, tested, or open-sourced, do not present it as released.
- Tutorial/work-memory: keep 2:35–2:50. TUI short film: keep 3:20–3:45 (default 3:20–3:40). If the topic needs a longer tutorial, output a short hook plus a separate long-form outline; do not pad.
- TUI short film: no Mili/reference music/lyrics/characters/art/titles; no unlicensed music/art/code; credits and source links are mandatory; 4K60 is optional, not a promise.
- Low cost comes first: 1080p30 is enough for early TUI shorts. Do not pay for 4K, rent a GPU, buy extra API credit, or extend past 1 hour human work; if 4K costs noticeably more than 1080p, stay 1080p30.
- Every TUI short needs at least 1 new point; do not reuse the previous film's storyboard, visuals, characters, title or music. Old projects are a technical base/history reference only. You may reuse technical utilities (TTS, recording, subtitle scripts) without copying the creative work. Cross-domain topics (history/science/social) are allowed; study 1 new creator/technique before each short.
- Chinese, short sentences, concrete. Remove empty AI phrases and generic encouragement.
- Do not show another creator's plugin as the user's own; do not claim another creator's endorsement.
- B站 upload must bind a current activity with both `mission_id` and its `topic_id`; tags alone do not enroll. Check the current activity list before upload and verify after upload; if no activity can be bound, do not publish a bare video.
- Do not claim creator-incentive/activity money before actual B站 shell receipt; check eligibility and write "未达标/未到账" honestly.
- The skill only creates the script and checklist. The user or agent publishes.

## Output format

Use this order:

1. Format and (for TUI) reference table: BVID/creator/repo/license/music/tools/“可学·不可学”；本期研究的新创作者/技术点.
2. 8-field production card.
3. Claim and evidence.
4. Script with timecodes or TUI beats.
5. This episode's new point (what is new vs. previous films).
6. TUI credits (music/code/tools/art/inspiration/declarations) if applicable.
7. Three titles.
8. Cover text.
9. Description.
10. Tags.
11. Pinned comment.
12. Publish checklist.
13. Open questions that block production.

## Example prompt

“用 dsh-video-script 给这个选题出脚本卡：DeepSeek Harness 工作记忆插件，AI 怎么记住一个开源项目；时长 2:40；展示自己的插件，仓库 https://github.com/mystudy202607/dsh-work-memory；本期没有 48h 数据。”

“用 dsh-video-script 的 TUI 模式给这个选题出脚本卡：如果工作记忆会做梦；参考本地 `B站TUI短片_参考库.md` 的 2–3 个例子，并研究 1 个新创作者；音乐只用已授权 BGM；代码/提示词用 MIT 开源；默认 1080p30，3:20–3:40；每期至少 1 个新点，不复用旧成片。”

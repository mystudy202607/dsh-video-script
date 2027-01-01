# dsh-video-script

一个给 DeepSeek Harness 用的 B 站短视频脚本 skill。输入一个选题或自己的 skill/plugin，输出 2:35–2:50 教程脚本，或 3:20–3:45 TUI 短片脚本（前期低成本 1080p30；含创作者/开源/音乐/角色研究、每期至少 1 个新点、credits）、标题、封面字、简介、标签、置顶评论和发布检查。

## 适用场景

- DeepSeek Harness 教程/工作流
- 开源项目拆解
- AI 学习实验
- 自己的插件/skill 演示
- TUI 短片 / AI 视角短片
- 跨领域 TUI 短片（历史/科学/社会等）
- DSH 新 skill/插件实测，装前/装后、翻车复盘
- 发布前原创、AI 声明、仓库地址、音乐/角色/代码许可检查

## 安装

把 `SKILL.md` 放到 DSH 的用户 skill 目录：

```text
~/.dsh/skills/dsh-video-script/SKILL.md
```

或直接克隆：

```bash
git clone https://github.com/mystudy202607/dsh-video-script.git ~/.dsh/skills/dsh-video-script
```

DSH 会扫描 `~/.dsh/skills/<name>/SKILL.md`，发现后即可在会话中调用 `dsh-video-script`。

## 用法

```text
用 dsh-video-script 给这个选题出脚本卡：DeepSeek Harness 工作记忆插件，AI 怎么记住一个开源项目；时长 2:40；展示自己的插件，仓库 https://github.com/mystudy202607/dsh-work-memory；本期没有 48h 数据。
```

TUI 模式：

```text
用 dsh-video-script 的 TUI 模式给这个选题出脚本卡：如果工作记忆会做梦；参考本地 B站TUI短片_参考库.md 的 2–3 个例子和创作者 GitHub；音乐只用已授权 BGM；代码/提示词用 MIT 开源；默认 1080p30；本期至少 1 个新点；不复用旧成片。
```

## 输出

1. 格式与 TUI 参考表（BVID/创作者/仓库/许可/音乐/工具/可学·不可学；本期研究的新创作者/技术点）
2. 8 字段制作卡
3. 主张与证据
4. 带时间码的脚本或 TUI beats
5. 本期新点
6. TUI credits（音乐/代码/工具/角色/灵感/声明）
7. 3 个标题
8. 封面字
9. 简介
10. 标签
11. 置顶评论
12. 发布检查
13. 阻塞制作的问题

## 硬规则

- 投稿类型标自制/原创，同时如实标注 AI 生成内容；原创不等于没有 AI。
- 展示自己的 skill/plugin 时，必须已开源、可安装、可测试；口播/字幕说“已开源”，视频画面、简介、置顶评论放仓库地址。
- 没做完、没测试、没开源的 skill/plugin，不能对外说已发布。
- 不编造数据、链接、仓库、实测结果；不使用未授权素材；不买流量。
- TUI 模式先看 2–3 个同风格视频及创作者 GitHub/制作分享；不用 Mili/参考片音乐、歌词、角色、美术、标题；音乐只看授权；代码/素材写许可和署名；前期 1080p30 是标准，1080p60/4K60 只在零额外成本且不拖时间时；不为 4K 付费/租 GPU/买 API；旧项目只作技术底座，不复用成片/分镜/视觉；每期至少 1 个新点；1 小时人工优先。
- **B 站发布必须绑定当前有效活动：同时写 `mission_id` + 对应 `topic_id`，tags 带活动名；只写 tag 不算，上传前查、上传后核验；没有活动绑定不发。** 不要把播放当收入；创作激励/活动奖金未到账就写“未到账”。
- 可以跨领域；可以为了内容安装/修改 DSH skill/plugin 并做实测；没有验证就写未验证。
- 只生成脚本和检查，不自动发布。

## 许可证

MIT

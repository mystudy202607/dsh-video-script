# dsh-video-script

一个给 DeepSeek Harness 用的 B 站短视频脚本 skill。输入一个选题或自己的 skill/plugin，输出 2:35–2:50 的脚本卡、标题、封面字、简介、标签、置顶评论和发布检查。

## 适用场景

- DeepSeek Harness 教程/工作流
- 开源项目拆解
- AI 学习实验
- 自己的插件/skill 演示
- 发布前原创、AI 声明、仓库地址检查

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

## 输出

1. 8 字段制作卡
2. 主张与证据
3. 带时间码的脚本
4. 3 个标题
5. 封面字
6. 简介
7. 标签
8. 置顶评论
9. 发布检查
10. 阻塞制作的问题

## 硬规则

- 投稿类型标自制/原创，同时如实标注 AI 生成内容；原创不等于没有 AI。
- 展示自己的 skill/plugin 时，必须已开源、可安装、可测试；口播/字幕说“已开源”，视频画面、简介、置顶评论放仓库地址。
- 没做完、没测试、没开源的 skill/plugin，不能对外说已发布。
- 不编造数据、链接、仓库、实测结果；不使用未授权素材；不买流量。
- 只生成脚本和检查，不自动发布。

## 许可证

MIT

# Video Breakdown Skill

GPT 视频拆解 Skill：用六阶段分析法拆解视频，提炼结构、镜头、节奏与可复用的创作技法。

## 安装

将 `skills/video-breakdown/` 目录复制到你的 Skills 目录中，或克隆本仓库后引用该目录。

## 给 Agent 的部署提示词

复制下面整段发给 Agent：点代码块右上角的复制键，即可复制整段。

```text
把 video-breakdown Skill 装进 Codex。仓库：https://github.com/pause0909/video-breakdown ，取 skills/video-breakdown/ 整个文件夹。先查是否已装，已装只汇报版本/路径不重装。安装目录由我来定：先问我装到哪个 skills 目录，我确认后再装，不要自己选默认路径。装前审 SKILL.md：查安装时跑脚本、下载 exe、偷凭据等恶意特征，有风险停下报告。原样放文件不改内容、不装捆绑、不改无关设置。装完验证：新开会话能识别 $video-breakdown，并用一句话说明六阶段，汇报实际路径。SmartScreen或权限拦截停下报告，不要点通过。
```

## 用法

提供视频链接、字幕或关键帧，说明拆解目标（结构 / 镜头 / 节奏 / 技法），Skill 将按六阶段流程输出拆解表与技法总结。

## 目录

```text
skills/video-breakdown/
├── SKILL.md
├── agents/openai.yaml
├── references/six-stages.md
└── assets/
    ├── breakdown-table-template.md
    └── technique-template.md
```

## 来源

原作者：法猫（法猫learning）。本仓库是基于法猫的视频拆解方法整理的 Skill，由 zxc-gh2026 整理维护。

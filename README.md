# 一镜到底视频调度与白模 Skill

帮助你从人物和故事想法出发，规划 **30 秒以内的横屏一镜到底多人调度视频**：选方案、写连续分镜、画场景调度图、制作 Blender 白模预演，再根据确认后的白模编写视频生成提示词。

## 下载与安装

1. 点击本页绿色的 **Code** 按钮，选择 **Download ZIP**，并解压。
2. 将解压后的整个 `one-take-video-previs` 文件夹放入 `~/.codex/skills/`。保留其中的 `SKILL.md`、`agents/` 和 `references/`，不要只复制 `SKILL.md`。
3. 重新打开 Codex，在对话中输入：`使用 one-take-video-previs，帮我规划一个一镜到底视频。`

也可以用 Git 下载：

```bash
git clone https://github.com/yutou8827-sys/one-take-video-previs.git ~/.codex/skills/one-take-video-previs
```

## 怎么使用

提供人物图、故事想法、时长和可选的场景或运镜参考。Skill 会先整理方案和脚本，从脚本提取人物、场景、道具清单；已有资产直接引用，缺少的资产先写生成提示词。调度图确认后，再制作白模视频。用户确认白模后，才编写与其时间、人物走位和运镜一致的最终视频提示词。

**Blender 仅在实际制作白模时需要。** 如果电脑没有安装，Skill 会先提醒你安装；只有你同意后，助手才会协助下载和安装。脚本、调度图和提示词阶段不要求预先安装 Blender。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `SKILL.md` | 工作流程、资产规则和版本同步要求 |
| `references/blocking-diagram.md` | 场景调度图的绘制与检查规范 |
| `references/prompt-structure.md` | 最终视频提示词的结构与核对方法 |
| `agents/openai.yaml` | Skill 的界面名称与简介 |

此仓库提供制作流程和提示词规范，不包含示例人物、场景图片、Blender 工程或成片视频。

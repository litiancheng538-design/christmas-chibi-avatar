# 🎄 Christmas Chibi Avatar · 圣诞 Q 版头像

[中文](#中文) · [English](#english) · [SKILL.md](skills/christmas-chibi-avatar/SKILL.md) · [MIT License](LICENSE)

## 中文

把一张人像照画成圣诞头像。照片里微微转头的角度、眉眼的神态，甚至怀里那只软塌塌的毛绒恐龙，都值得留下。

这个 Agent Skill 默认用干蜡笔的颗粒、轻轻抖动的轮廓和米白纸纹来画。帽尖和两侧会预留空间，方便把正方形插画裁成圆形头像。

### 上传照片，试试这三种画法

| 想画什么 | 上传什么 | 可以直接这样说 |
| --- | --- | --- |
| 干蜡笔头像 | 一张清晰的人像照 | 帮我画成圣诞 Q 版头像，保留侧脸和淡淡的笑，背景用冬日雾蓝。 |
| 参考画风 | 第一张放人像，第二张放画风参考 | 按第二张的线条和上色画第一张的我，保留刘海，加一顶圣诞帽。 |
| 全身小人 | 一张人像照，半身照也可以 | 画成两头身的圣诞小人，穿红毛衣和冬靴，怀里的恐龙还是毛绒玩具。 |

想微调时，在同一段对话里接着说「把圣诞帽换成小鹿角，其他地方保持不变」。

### 在 Codex 中使用

1. 下载本仓库，复制整个 [christmas-chibi-avatar 文件夹](skills/christmas-chibi-avatar) 到项目的 `.agents/skills/`。如果希望在所有项目中使用，放到 `~/.agents/skills/`。详见 [Codex Skills 文档](https://developers.openai.com/codex/skills/)。
2. 在支持参考图上传和图像生成的环境中打开对话，上传你有权使用的照片。
3. 输入 `$christmas-chibi-avatar`，接上表格里的任一句示例。默认生成一张 1:1 单人插画。

本仓库提供绘图指令，图像由你使用的工具生成。个人照片可以直接上传到对话，无需放进公开仓库。

## English

Turn a portrait into a Christmas avatar. Keep the slight turn of the head, the expression in the eyes, and even the floppy plush dinosaur tucked under one arm.

The default look pairs grainy dry crayon with loose outlines on warm, off-white paper. Extra space above the hat and along the sides helps the square illustration fit a circular profile picture.

### Three ways to start

| Mode | Upload | Try saying |
| --- | --- | --- |
| Crayon portrait | One clear portrait | Make a Christmas chibi avatar. Keep my side profile and faint smile, with a misty blue background. |
| Style reference | Portrait first, style reference second | Draw me from photo one using the lines and colors of image two. Keep my bangs and add a Santa hat. |
| Full-body character | One portrait, even a waist-up shot | Draw a Christmas chibi two heads tall in a red sweater and winter boots. Keep the dinosaur in my arms looking like a plush toy. |

For a small edit, continue in the same conversation with “Swap the Santa hat for little antlers and keep everything else the same.”

### Use with Codex

1. Download this repository and copy the entire [christmas-chibi-avatar folder](skills/christmas-chibi-avatar) into your project's `.agents/skills/` directory. For all projects, use `~/.agents/skills/`. See the [Codex Skills guide](https://developers.openai.com/codex/skills/).
2. Open a chat that supports reference images and image generation. Upload a portrait you have permission to use.
3. Type `$christmas-chibi-avatar` followed by any example above. The default output is one square illustration of a single person.

This repository supplies the drawing instructions. Your image tool generates the artwork. Upload personal photos directly in the chat and keep them out of the public repository.

---

© 2026 [litiancheng538-design](https://github.com/litiancheng538-design) · [MIT License](LICENSE)

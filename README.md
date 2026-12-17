# Muse Video Prompt v2.0（全面适配 Muse Video 2）

面向 **Muse Video 2（`muse-video-2.0`）** 等文生视频工具的视频提示词导演 Skill：支持 **4–30 秒单段多镜时间线 / 一镜到底长拍、原生对白与对口型音轨、`@Image1..20` / `@Video1..5` / `@Audio1..5` 多模态参考分工、多轮局部编辑（Restyle/Swap）与视频续写（Extend）**，并通过逐题导演访谈与三轮审查交付中英双语提示词；也支持参考视频逐帧反推提示词。

## v2.0 核心升级

- **4–30 秒双模式模板**：区分「多镜时间线模式（`1. [0–8s] ... 2. [8–18s] ... Sound:`）」与「单镜长拍模式（20 秒以上显式防跳切 `one continuous shot, no cuts`）」，并依据 Meta 官方片长策略拆分长片。
- **原生对白与声景控制**：显式声明语种与语气、精准加引号台词（每句仅出现一次）、动作拟音、`Sound:` 汇总层、`no speech / no music` 守卫、以及 `@Audio1` 音色克隆与 `Copy the audio from @Audio1 as is.` 严格口型同步模板。
- **多模态参考零漂移绑定**：标准化大小写敏感标签 `@ImageN` / `@VideoN` / `@AudioN`，落实“外观交给参考图、动作镜头声音交给文本”的分工铁律与多视角角色设定表规范。
- **多轮编辑与续写专项**：提供直白局部修改指令（`restyle @Video1, do not continue it`）与 `previous_video` 无缝续写规范；分镜校验脚本 `validate_storyboard.py` 默认上限升级至 30 秒。
- 详见 [Muse Video 2 专项写法](references/muse-video-2.md)。

## 功能

- 单场景和单镜头：设计主体结构、空间构图、表演、动作时间线、运镜、光色和声音，并明确画面中需要与不需要出现的内容。
- 多镜头与分段：规划各片段的中英提示词、首尾帧和角色参考；连续镜头逐段提取真实末帧、继承运动并验收接缝。
- 参考分析：根据实际看到的图片或视频提取指定的色调、光线或风格；视频反推区分观察、推测和创意补充。
- 可选自动出片：连接本机 Muse4AI 后提交任务并逐段验收，具体能力以实际环境为准。
- 质量审查：对提示词进行三轮审查，检查用户意图、时空连续性、模型可读性与中英一致性。

每次生成的实际能力、可用时长以及首尾帧和参考图功能取决于所用产品和界面；提示词与时码不保证模型精确执行。

## 安装

将本仓库内容放入支持 Agent Skills 的工具的 skills 目录，例如 Codex 的 `~/.codex/skills/muse-video-prompt/`，然后在对话中调用 `$muse-video-prompt`。具体加载方式以使用的工具为准。

## 视频分析依赖

视频反推的逐帧整理脚本需要 Python 3、FFmpeg、FFprobe 和 Pillow。脚本生成带帧号和时间戳的联系表，视觉理解仍需由具备看图能力的助手完成。

```text
python scripts/analyze_video.py <视频文件> --out <新的空目录>
```

## 使用说明

文字模式默认逐题访谈，可以告诉助手“剩下全部你决定”来结束访谈。完成设计后默认输出中文和英文两份完整提示词，并询问是否需要生成与开场镜头一致的首帧；用户要求不提问或只要提示词时不额外询问。参考视频模式会报告实际查看的帧及无法确认的内容。镜头指令与时间线是创作意图，不保证视频模型精确执行。

分镜计划可选用 `python scripts/validate_storyboard.py plan.json` 校验时长与已声明的连续性；JSON 格式见 [分镜工作流](references/storyboard-workflow.md)。该脚本不替代对画面或提示词语义的检查。

连续镜头可使用 `python scripts/continuity_frames.py extract 视频 --last 末帧.png` 提取实际解码末帧，使用 `extract 视频 --first 首帧.png` 提取首帧，再用 `compare 末帧.png 首帧.png` 比较尺寸和 PSNR。需要 FFmpeg、FFprobe；数值不能替代对身份、运动和声音的人工检查，详见 [连续镜头工作流](references/continuity-workflow.md)。

## Muse4AI 自动生成

用户要求生成视频时，可使用已配置的 Muse4AI MCP 服务或本机 REST 接口。Muse4AI 为第三方程序，需要在应用中登录 Muse 并安全配置授权；不需要将密钥发送到聊天。连续镜头使用实际末帧和视频验收；普通参考图未必支持严格首帧锁定。连接与调用步骤见 [Muse4AI 工作流](references/muse4ai-execution.md)。

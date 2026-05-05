# video-maker-v2

一个基于 AI Agent 的端到端视频生成工作流，从话题到成品视频一气呵成。

## 工作流程

```
Setup → Source Intake → Script → 用户审阅 → Generate Audio → Build Remotion Project → Render & Package
```

## 核心特性

- **Producer Agent** 负责规划、脚本合约、审阅关卡和验证
- **Scriptwriter Agent** 生成结构化脚本（`artifacts/script/run-1/script.md`）
- **Remotion Builder Agent** 构建每场景的 React 组件并渲染成视频
- **TTS 支持**：本地 Qwen3-TTS（GPU/CPU）、Edge TTS 降级回退
- **多画幅比例**：16:9、9:16、3:4、1:1

## 技术栈

| 层 | 技术 |
|---|---|
| 视频渲染 | [Remotion](https://remotion.dev/) (React + TypeScript) |
| 音频合成 | Qwen3-TTS-1.7B / Edge TTS |
| 脚本生成 | LLM (Claude / GPT / DeepSeek / GLM) |
| 构建工具 | pnpm + TypeScript |
| Python 脚本 | Python 3.13 |

## 快速开始

### 前提条件

- Node.js 18+, pnpm
- Python 3.13+（用于 TTS 和辅助脚本）
- GPU 可选（Qwen3-TTS 本地推理加速）

### 使用方式

本项目作为 Claude AI Skill 运行，通过 `/video-maker-v2` 指令触发：

```
/video-maker-v2
```

然后提供：
1. `topic` — 视频主题
2. `source` — 素材来源（`folder` / `websearch` / `manual`）
3. `duration` — 时长（`1-3min` / `3-5min` / `5-10min`）
4. `style` — 风格（`professional` / `casual` / `storytelling`）
5. `aspectRatio` — 画幅（`16:9` / `9:16` / `3:4` / `1:1`）

## 项目结构

```
.claude/skills/video-maker-v2/
├── SKILL.md                    # Skill 入口定义
├── agents/
│   ├── remotion-builder.md     # Remotion 构建 Agent
│   ├── scriptwriter.md         # 脚本生成 Agent
│   ├── scene-batch-generator.md
│   └── scene-patch-generator.md
├── references/                 # 各类合约文档
│   ├── workflow-contract.md
│   ├── audio-contract.md
│   ├── manifest-schema.md
│   └── ...
├── ratify/                     # 校验规则
│   ├── script-rules.md
│   ├── assets-rules.md
│   └── ...
├── scripts/                    # Python / Node 工具脚本
│   ├── qwen3_tts_scene.py      # 本地 TTS 生成
│   ├── tts_scene.py            # Edge TTS 生成
│   ├── compute_scene_durations.py
│   ├── check_scene_durations.py
│   ├── whisper_to_json.py
│   └── remotion-layout-builder.mjs
└── fixtures/                   # 示例数据
video_maker_intro/
├── VIDEO_MAKER_V2_WORKFLOW.md  # 工作流说明文档
└── <ModelName>/                # 各模型生成样例（缩略图）
    └── thumbnail.jpg
```

## 输出目录结构

每次运行生成 `output/<timestamp>-<slug>/`：

```
output/<run>/
├── goal.yaml           # 任务目标
├── state.yaml          # 运行状态
├── manifest.json       # 资产清单
├── artifacts/script/   # 生成的脚本
├── audio/              # TTS 音频
├── captions/           # 字幕文件
├── images/             # 场景图片
├── remotion-project/   # Remotion 项目源码
├── final/              # 最终输出视频
└── thumbnail/          # 封面图
```

## License

MIT

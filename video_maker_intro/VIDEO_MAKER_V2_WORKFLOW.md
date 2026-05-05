# video-maker-v2 是怎么生成视频的

`video-maker-v2` 是一个 **Producer-Crew / composition-first** 的短视频生成 skill。它负责把“主题 + 来源材料 + 风格约束”组织成一个可验证的视频生产流程，并把真正的 Remotion 视觉实现委托给 `Remotion Builder`，最终输出 `final/video.mp4` 和 `final/thumbnail.jpg`。

## 一句话概览

`video-maker-v2` 不走旧版 `video-pipeline-cli` 或固定模板，而是：

1. 由 Producer 建立目标、状态和来源索引；
2. 由 Scriptwriter 根据来源材料生成并通过规则校验的 `script.md`；
3. 用户确认脚本后；
4. 由 Remotion Builder 独立创建 per-run Remotion 项目；
5. 再通过 `pnpm`、`remotion`、`ffmpeg`、`ffprobe` 渲染、打包和验证最终视频。

## 核心设计：composition-first

`video-maker-v2` 的重点不是提前生成刚性的布局 JSON，也不是把每个场景塞进固定模板。它采用 **composition-first**：

- Producer 管视频生产边界：参数、来源、脚本结构、review checkpoint、校验规则、最终产物路径。
- Scriptwriter 管脚本：读取 source manifest 和 contract，生成结构化场景脚本。
- Remotion Builder 管视觉实现：读取脚本和约束，自己决定 Remotion 项目结构、组件、props、SVG/CSS、运动节奏和视觉语言。
- 本地工具管确定性验证：TypeScript 编译、Remotion render/still、ffmpeg 截图、ffprobe 探测。

这意味着它更像“制片人把创意边界交给导演/动效工程师”，而不是“流水线把数据灌进固定模板”。

## 用户只需要提供 5 个核心参数

启动一次视频生成时，默认只收集 5 个必填参数：

| 参数 | 说明 | 示例 |
| --- | --- | --- |
| `topic` | 视频主题 | `AI Agent 如何改变软件开发` |
| `source` | 来源类型 | `folder` / `websearch` / `notebooklm` / `local-file` / `manual` |
| `duration` | 视频时长档位 | `1-3min` / `3-5min` / `5-10min` |
| `style` | 叙事风格 | `professional` / `casual` / `storytelling` |
| `aspectRatio` | 画幅比例 | `16:9` / `9:16` / `3:4` / `1:1` |

其他参数会从 skill 的规则中推断，例如：`fps`、`width`、`height`、目标场景数、视觉策略、转场风格、BGM 策略等。

## 输出目录结构

每次运行都会生成一个独立输出目录：

```text
output/<timestamp>-video-<slug>/
├── goal.yaml
├── state.yaml
├── artifacts/
│   ├── source/
│   │   └── source-manifest.md
│   └── script/
│       └── run-1/
│           ├── script-contract.json
│           └── script.md
├── remotion-project/
│   ├── package.json
│   ├── src/
│   └── out/
│       └── video.mp4
└── final/
    ├── video.mp4
    └── thumbnail.jpg
```

其中：

- `goal.yaml`：记录本次视频目标和推断参数。
- `state.yaml`：记录当前 workflow 状态和关键 artifact 路径。
- `source-manifest.md`：来源索引，只列材料，不默认做深度研究或全文吞入上下文。
- `script-contract.json`：脚本生成的硬约束，例如时长、场景数量、叙事结构、场景类型规则。
- `script.md`：Scriptwriter 生成的可审阅脚本。
- `remotion-project/`：Remotion Builder 生成的独立 Remotion 项目。
- `final/video.mp4`：最终交付视频。
- `final/thumbnail.jpg`：最终缩略图。

## 生成流程

```mermaid
flowchart TD
  A["1. Setup<br/>收集 5 个参数"] --> B["写入 goal.yaml / state.yaml"]
  B --> C["2. Source Intake<br/>生成 source-manifest.md"]
  C --> D["Source Layer 1 校验"]
  D --> E["3. Script<br/>生成 script-contract.json"]
  E --> F["委托 Scriptwriter 生成 script.md"]
  F --> G["Script Layer 1 校验"]
  G --> H{"用户审阅脚本"}
  H -->|通过| I["4. Build Remotion Project<br/>委托 Remotion Builder"]
  H -->|反馈修改| F
  I --> J["pnpm install / tsc / remotion render"]
  J --> K["5. Render & Package<br/>复制视频、生成缩略图、ffprobe"]
  K --> L["final/video.mp4 + final/thumbnail.jpg"]
```

### 1. Setup

Producer 根据用户输入创建输出目录，并初始化：

- `goal.yaml`
- `state.yaml`
- `artifacts/source/`
- `artifacts/script/run-1/`
- `final/`

这一步也会推断视频的尺寸、帧率、目标时长、目标场景数等运行参数。

### 2. Source Intake

Producer 只生成一个 canonical source artifact：

```text
artifacts/source/source-manifest.md
```

它的作用是建立“来源索引”，不是做完整研究报告。不同 source 类型的处理方式：

- `folder`：递归扫描文件夹，记录可用文件路径、类型、大小和简短说明。
- `local-file`：记录单个本地文件。
- `manual`：把用户手动 brief 作为一条来源。
- `notebooklm`：记录 notebook URL 和用户提供的导出材料。
- `websearch`：只有用户明确选择时才联网搜索，并保留 URL 和 snippet。

关键原则：Producer 尽量传文件路径，不把大文件全文塞进上下文；后续 Scriptwriter 自己按需读取。

### 3. Script

Producer 先写 `script-contract.json`，再把这些输入交给 `agents/scriptwriter.md`：

- `goal.yaml`
- `source-manifest.md`
- `script-contract.json`
- 输出目录 `artifacts/script/run-1/`

Scriptwriter 负责生成：

```text
artifacts/script/run-1/script.md
```

随后 Producer 执行 Layer 1 脚本规则校验，例如：

- `script.md` 必须存在；
- 场景数量要符合时长档位；
- 不能连续过多相同类型场景；
- `narration`、`data_card`、`quote_card` 等场景必须包含必要字段；
- 内容场景不应混入旧版 layout hint / beats 等字段。

通过校验后，流程会停在用户 review checkpoint：

```text
Script is ready for review: <output_dir>/artifacts/script/run-1/script.md
Options:
- Continue to Build Scenes
- Provide feedback and rewrite script
- I edited script.md manually; rerun Layer 1
- Stop
```

这是 v2 的关键质量门：**脚本通过规则校验并被用户确认后，才进入 Remotion 生成。**

### 4. Build Remotion Project

脚本确认后，Producer 委托 `agents/remotion-builder.md` 创建独立 Remotion 项目。

传给 Remotion Builder 的是边界和文件路径，而不是固定模板：

- `goal.yaml`
- `script.md`
- `source-manifest.md`
- `output_project_dir = <output_dir>/remotion-project`
- `final_video = <output_dir>/final/video.mp4`
- `thumbnail = <output_dir>/final/thumbnail.jpg`
- 约束：不要调用 `video-pipeline-cli`，不要修改 v1 模板，只能写当前 run 的 `remotion-project/` 和 `final/`。

Remotion Builder 会加载并遵循 `$remotion-best-practices`，自行实现：

- Remotion component 架构；
- scene props 形状；
- 视觉风格和 motion language；
- SVG/CSS 图形；
- composition id；
- render / still 命令。

Producer 再做最小必要验证：

```bash
cd <output_dir>/remotion-project
pnpm install
pnpm exec tsc --noEmit
pnpm exec remotion render src/index.ts <CompositionId> --output=out/video.mp4
```

### 5. Render & Package

Remotion 成功渲染后，Producer 把输出打包到 `final/`：

```bash
mkdir -p <output_dir>/final
cp <output_dir>/remotion-project/out/video.mp4 <output_dir>/final/video.mp4
ffmpeg -y -ss 00:00:02 -i <output_dir>/final/video.mp4 -frames:v 1 <output_dir>/final/thumbnail.jpg
ffprobe -v error -show_entries format=duration -of csv=p=0 <output_dir>/final/video.mp4
```

最终交付：

```text
<output_dir>/final/video.mp4
<output_dir>/final/thumbnail.jpg
```

## v2 明确不做什么

`video-maker-v2` 有几个硬边界：

- 不调用旧版 `video-pipeline-cli`。
- 不复制或修改 v1 `remotion-template`。
- 不使用 GAN Evaluator。
- 不使用 Layer 2 Reviewer。
- 不读取或生成 `reflexion/*.json`。
- 不要求 `scene-layouts.json`、`asset-manifest.json`、固定 `layout.type` 或绝对坐标作为默认路径。
- 不把 render 失败自动归因到脚本；render 失败时优先只修 `remotion-project/`。

## 校验和完成标准

一次 run 只有满足以下条件，才算完成：

- `goal.yaml`、`state.yaml`、`source-manifest.md`、`script.md` 存在；
- Source Intake Layer 1、Script Layer 1、Remotion project validation、Assembly Layer 1 均通过；
- 用户通过脚本 checkpoint，或明确跳过 review；
- `remotion-project/package.json`、`remotion-project/src/index.ts`、`remotion-project/out/video.mp4` 存在；
- `pnpm exec tsc --noEmit` 在 per-run Remotion 项目中通过，或失败已被用户接受；
- `final/video.mp4` 非空，且时长在目标区间内或被用户接受；
- `final/thumbnail.jpg` 存在，或明确报告 thumbnail warning；
- 没有调用旧版 `video-pipeline-cli`；
- 没有修改旧版 `remotion-template`。

## 为什么这样设计

v2 的目标是把“确定性生产管理”和“创造性视觉实现”分开：

- Producer 保证流程、产物、边界和质量门可追踪；
- Scriptwriter 保证脚本来自来源材料并符合视频叙事结构；
- Remotion Builder 保留足够创作自由，避免被固定 layout schema 限制；
- 本地命令保证最终产物可以编译、渲染、探测和交付。

因此，`video-maker-v2` 更适合生成结构清晰、可审阅、可回滚、可验证的短视频包，而不是一次性黑盒生成一个不可解释的视频文件。

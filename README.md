# Model-Agent Bench

> 同一模型，不同 Agent，结果大不同。

[English](README_EN.md)

同一个大模型、同一段提示词，交给不同的 Agent 工具执行，产出的效果可能截然不同。**Model-Agent Bench** 是一个开源基准测试项目，旨在系统性地对比不同 **模型 × Agent** 组合在复杂编码任务上的表现差异。

## 为什么做这个项目？

大模型的编码能力不仅取决于模型本身，也和它所搭配的 Agent 工具密切相关。目前社区对模型的评测很多，对 **"模型 + Agent"这一组合** 的横向对比却很少。我们希望：

- 揭示 Agent 工具对模型产出质量的放大或削弱效应
- 为开发者选择"模型 + Agent"组合提供真实参考
- 积累可复现、可对比的测试案例

## 测试矩阵

### Rubik's Cube（3D 魔方）

> 基于 Three.js 实现物理级高保真 3x3 魔方 — 考验 3D 变换、手势识别算法、工程约束遵从度

| Model | Codex | Claude Code |
|-------|:-----:|:-----------:|
| GLM-5.1 | [查看结果](rubiks-cube/results/codex/glm-5.1/index.html) | [查看结果](rubiks-cube/results/claude-code/glm-5.1/index.html) |

> 测试说明：两组搭配首次生成均出现拖拽方向与旋转方向不一致的问题，经一次修正后得到最终产出。这也侧面印证了提示词中"方向修正与叉乘判定"是整个任务的难点所在。

### Weather Cards（天气卡片）

> 以 iOS 18 设计风格实现带动画效果的横版天气卡片 — 考验 UI 审美、CSS 动画、交互体验

| Model | Codex | Claude Code |
|-------|:-----:|:-----------:|
| DeepSeek-V4-Pro | — | [查看结果](weather-cards/results/claude-code/deepseek-v4-pro/index.html) |
| GLM-5.1 | [查看结果](weather-cards/results/codex/glm-5.1/index.html) | [查看结果](weather-cards/results/claude-code/glm-5.1/index.html) |
| MiniMax-M3 | — | [查看结果](weather-cards/results/claude-code/minimax-m3/index.html) |

## 项目目录

```
model-agent-bench/
├── README.md                  ← 你在这里
├── rubiks-cube/               # 测试项目：3D 魔方
│   ├── prompt.md              #   统一提示词
│   ├── README.md              #   测试项目详情与难度分析
│   └── results/
│       ├── codex/             #   Agent: Codex
│       │   └── glm-5.1/      #     └─ Model: GLM-5.1
│       └── claude-code/       #   Agent: Claude Code
│           └── glm-5.1/      #     └─ Model: GLM-5.1
└── weather-cards/             # 测试项目：天气卡片
    ├── prompt.md              #   统一提示词
    └── results/
        ├── codex/             #   Agent: Codex
        │   └── glm-5.1/      #     └─ Model: GLM-5.1
        └── claude-code/       #   Agent: Claude Code
            ├── deepseek-v4-pro/  # └─ Model: DeepSeek-V4-Pro
            ├── glm-5.1/         # └─ Model: GLM-5.1
            └── minimax-m3/      # └─ Model: MiniMax-M3
```

**目录约定：**

```
{test-project}/results/{agent-name}/{model-name}/index.html
```

每个测试项目独立一个目录，包含统一的 `prompt.md` 和按 `agent/model` 分层存放的结果文件。

## 如何浏览结果

所有结果均为**自包含的单个 HTML 文件**，无需安装任何依赖：

1. Clone 本仓库
2. 用浏览器直接打开对应的 `index.html` 文件
3. 即可交互体验

## 如何贡献

欢迎通过 Issue 或 PR 补充新的测试数据，请遵循以下约定：

**添加新的 Model 或 Agent：**

在对应测试项目的 `results/{agent}/{model}/` 目录下放入产出文件即可，目录结构会自动被识别。

**添加新的测试项目：**

1. 在项目根目录创建新的测试项目文件夹
2. 编写 `prompt.md` 作为统一提示词
3. 在 `results/` 下按 `{agent}/{model}/` 结构存放结果
4. 提交 PR 并在说明中补充测试矩阵信息

**推荐测试维度：**

- 同一模型 + 不同 Agent（揭示 Agent 差异）
- 同一 Agent + 不同模型（揭示模型差异）
- 首次生成 + 修正后结果（揭示迭代效率）

## License

MIT

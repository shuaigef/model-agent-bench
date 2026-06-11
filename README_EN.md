# Model-Agent Bench

> Same model, different agent, vastly different results.

[中文](README.md)

Feed the same large language model and the same prompt to different Agent tools, and the outputs can be strikingly different. **Model-Agent Bench** is an open-source benchmark project designed to systematically compare the performance of different **Model × Agent** combinations on complex coding tasks.

## Why This Project?

A model's coding ability depends not only on the model itself, but also on the Agent tool it's paired with. The community has plenty of model benchmarks, but very few横向 comparisons of **"Model + Agent" combinations**. We aim to:

- Reveal how Agent tools amplify or diminish model output quality
- Provide real-world references for developers choosing "Model + Agent" combos
- Build a collection of reproducible, comparable test cases

## Test Matrix

### Rubik's Cube

> Physics-grade high-fidelity 3x3 Rubik's cube built with Three.js — tests 3D transforms, gesture recognition algorithms, and engineering constraint compliance

| Model | Codex | Claude Code |
|-------|:-----:|:-----------:|
| GLM-5.1 | [View Result](rubiks-cube/results/codex/glm-5.1/index.html) | [View Result](rubiks-cube/results/claude-code/glm-5.1/index.html) |

> Note: Both combinations initially produced a drag-direction / rotation-direction mismatch. The results shown here are after one correction round — which confirms that "direction correction via cross-product" is the hardest part of this task.

### Weather Cards

> iOS 18-style animated weather cards in a horizontal layout — tests UI aesthetics, CSS animation, and interaction design

| Model | Codex | Claude Code |
|-------|:-----:|:-----------:|
| DeepSeek-V4-Pro | — | [View Result](weather-cards/results/claude-code/deepseek-v4-pro/index.html) |
| GLM-5.1 | [View Result](weather-cards/results/codex/glm-5.1/index.html) | [View Result](weather-cards/results/claude-code/glm-5.1/index.html) |
| MiniMax-M3 | — | [View Result](weather-cards/results/claude-code/minimax-m3/index.html) |

## Project Structure

```
model-agent-bench/
├── README.md                  ← You are here
├── rubiks-cube/               # Test: 3D Rubik's Cube
│   ├── prompt.md              #   Unified prompt
│   ├── README.md              #   Detailed analysis
│   └── results/
│       ├── codex/             #   Agent: Codex
│       │   └── glm-5.1/      #     └─ Model: GLM-5.1
│       └── claude-code/       #   Agent: Claude Code
│           └── glm-5.1/      #     └─ Model: GLM-5.1
└── weather-cards/             # Test: Weather Cards
    ├── prompt.md              #   Unified prompt
    └── results/
        ├── codex/             #   Agent: Codex
        │   └── glm-5.1/      #     └─ Model: GLM-5.1
        └── claude-code/       #   Agent: Claude Code
            ├── deepseek-v4-pro/  # └─ Model: DeepSeek-V4-Pro
            ├── glm-5.1/         # └─ Model: GLM-5.1
            └── minimax-m3/      # └─ Model: MiniMax-M3
```

**Directory convention:**

```
{test-project}/results/{agent-name}/{model-name}/index.html
```

Each test project lives in its own directory with a shared `prompt.md` and results organized under `agent/model/` hierarchy.

## How to View Results

All results are **self-contained single HTML files** with zero dependencies:

1. Clone this repository
2. Open any `index.html` file directly in your browser
3. Interact with the result

## Contributing

Contributions via Issues or PRs are welcome! Please follow these conventions:

**Adding a new Model or Agent:**

Place the output file under `results/{agent}/{model}/` in the corresponding test project. The directory structure is automatically recognized.

**Adding a new test project:**

1. Create a new project folder at the repository root
2. Write a `prompt.md` as the unified prompt
3. Store results under `results/{agent}/{model}/`
4. Submit a PR with test matrix information

**Recommended test dimensions:**

- Same model + different Agents (reveals Agent differences)
- Same Agent + different models (reveals model differences)
- First-run + corrected results (reveals iteration efficiency)

## License

MIT

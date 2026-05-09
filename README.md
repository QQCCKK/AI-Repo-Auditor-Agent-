# AI Repo Auditor (Agent)

把“代码库太大、没人敢动、重构没方向”变成一份可执行的改进清单：自动扫描仓库结构与技术债信号，输出结构化报告，并可在配置 LLM 后用多角色 Agent 生成分阶段重构路线图与风险点。

## 你会得到什么

- `report.md`：仓库画像（语言/目录/规模/可疑点）、技术债信号（TODO、超大文件、深层目录、重复命名等）、建议优先级
- `report.json`：机器可读的同款报告
- 可选：`refactor_plan.md`：Planner + Reviewer 两阶段 Agent 给出的重构路线图（需要配置 LLM）

## 快速开始

### 1) 直接运行（零依赖）

```bash
cd ai-repo-auditor
python -m repo_auditor.cli scan --path .. --out ./.out
```

### 2)（可选）安装成命令行工具

```bash
pip install -e .
repo-auditor scan --path .. --out ./.out
```

输出会在 `./.out/`。

### 3)（可选）启用 LLM，多 Agent 生成重构路线图

复制 `.env.example` 为 `.env` 并填入：

- `LLM_API_BASE`：OpenAI-compatible 地址（默认 `https://api.openai.com/v1`）
- `LLM_API_KEY`
- `LLM_MODEL`：例如 `gpt-4.1-mini`（或任意兼容模型名）

然后运行：

```bash
repo-auditor plan --path .. --out ./.out
```

## 设计要点（适合写到项目描述里）

### 解决的核心痛点

- 代码库“不可见”：缺少结构化视图，重构/接手只能靠人肉翻
- 重构“不可控”：没有分阶段计划与风险清单，导致改动恐惧、延期、返工

### 核心逻辑

1. **Repo Scan**：遍历目录树 → 统计语言/规模/结构 → 抽取技术债信号（TODO、超大文件、目录过深、可疑命名、配置文件线索）
2. **Normalize**：把扫描结果映射到固定的 `AuditReport` 数据模型，保证可扩展、可落盘、可二次加工
3. **Agent Plan（可选）**：Planner 先根据报告生成“分阶段重构路线图”，Reviewer 再对路线图做风险审查与收敛

## 免责声明

本项目默认只读扫描；LLM 模式仅输出建议，不会自动改代码或提交 PR。

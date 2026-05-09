# AI-Repo-Auditor-Agent-
把“代码库太大、没人敢动、重构没方向”变成一份可执行的改进清单：自动扫描仓库结构与技术债信号，输出结构化报告，并可在配置 LLM 后用多角色 Agent 生成分阶段重构路线图与风险点。  你会得到什么 report.md：仓库画像（语言/目录/规模/可疑点）、技术债信号（TODO、超大文件、深层目录、重复命名等）、建议优先级 report.json：机器可读的同款报告 可选：refactor_plan.md：Planner + Reviewer 两阶段 Agent 给出的重构路线图（需要配置 LLM）

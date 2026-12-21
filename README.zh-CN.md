# Awesome AI 生产就绪度资源清单

![Awesome](https://awesome.re/badge.svg)
![目录数据: CC0-1.0](https://img.shields.io/badge/catalog-CC0--1.0-lightgrey.svg)
![代码: MIT](https://img.shields.io/badge/code-MIT-yellow.svg)
![GitHub release](https://img.shields.io/github/v/release/Anonymousyz/awesome-ai-production-readiness)
[![catalog-validation](https://github.com/Anonymousyz/awesome-ai-production-readiness/actions/workflows/catalog.yml/badge.svg)](https://github.com/Anonymousyz/awesome-ai-production-readiness/actions/workflows/catalog.yml)

[English README](README.md)

项目状态、适用边界和反馈方式见 [STATUS.md](STATUS.md)。

<p align="center">
  <img src="assets/catalog-map.svg" alt="AI 生产就绪度资源目录，覆盖评估、治理、安全、可观测与部署" width="100%">
</p>

本仓库按评估、可观测性、安全护栏、治理、文档、部署与运行责任梳理 66 项公开资源，便于查阅 AI 原型进入真实业务流程前所需的工具与标准。

收录说明、归档状态和机器可读数据见下文。使用某项资源前，仍应结合业务流程、数据边界和风险等级作出判断。

## 从问题开始

| 当前问题 | 建议入口 |
|---|---|
| 不知道原型离受控试点还差什么 | [生产路径](docs/production_path.md) |
| 需要选择一组基础工具 | [推荐起步组合](docs/recommended_starting_set.md) |
| 已经知道缺口，准备查具体工具 | [英文主清单](README.md#start-here) |
| 想了解资源为什么被收录或移除 | [收录规则](docs/curation_policy.md) |
| 想复用机器可读数据 | [`data/resources.json`](data/resources.json)，用法见[消费指南](docs/using_the_catalog.md) |

## 按缺口选工具

| 你需要… | 先看 |
|---|---|
| 上线前测试 Prompt、RAG 输出或 Agent | promptfoo、DeepEval、Inspect AI、OpenCompass、EvalScope、lighteval、RAGAS |
| 审计 MCP 服务与 Agent 工具链安全 | MCP Inspector、Cisco MCP Scanner、Snyk Agent Scan |
| 监控 LLM 调用链路与线上行为 | Phoenix、Opik、Langfuse、Helicone |
| 给输入输出加校验与护栏 | Guardrails AI、NeMo Guardrails |
| 排查 LLM 安全风险 | OWASP LLM Top 10、garak、PyRIT |
| 编写治理或风险文档 | NIST AI RMF、EU AI Act Explorer、AI Verify、Responsible AI Toolbox、AI Prototype-to-Production Toolkit |
| 评估公平性与模型风险 | Fairlearn、AIF360、Responsible AI Toolbox |
| 搭建生产级 RAG 或 Agent 应用 | LlamaIndex、LangChain、LangGraph、Haystack、DSPy |
| 部署模型与推理服务 | BentoML、KServe、Seldon Core、Ray Serve、MLflow |

具体条目、归档状态与说明以[英文主清单](README.md)为准。机器可读数据由英文 README 确定性导出为 [`data/resources.json`](data/resources.json)，避免双语清单分别维护而产生差异。

## 资源覆盖范围

- Prompt、RAG 和 Agent 评估；
- Trace、监控和线上可观测性；
- 输入输出校验与安全护栏；
- LLM 安全测试和红队工具；
- AI 治理、风险管理和系统文档；
- 公平性、可解释性和以人为本设计；
- 模型服务、MLOps 和部署基础设施；
- 前沿部署、解决方案架构和运行交接。

## 与配套工具的衔接

```text
按缺口查找工具与标准
  → Awesome AI Production Readiness
把原型的流程、数据、评估和运行条件放进评审材料
  → AI Prototype-to-Production Toolkit
把评审材料整理为可供负责人审议的决策包
  → Research-to-Decision Toolkit
```

- [AI Prototype-to-Production Toolkit](https://github.com/Anonymousyz/ai-prototype-to-production-toolkit)
- [Research-to-Decision Toolkit](https://github.com/Anonymousyz/research-to-decision-toolkit)
- [Quality AI Writing](https://github.com/Anonymousyz/quality-ai-writing)
- [AI Launch Red Team](https://github.com/Anonymousyz/ai-launch-red-team)

## 使用边界

1. 链接可以访问，不等于项目仍在维护；归档项目会单独标注。
2. 被收录不等于通过安全、合规或许可证审查。
3. 同一工具在不同架构、数据和行业中可能得出不同结论。
4. 本清单不能替代威胁建模、供应链审查、数据保护评估或人工审批。
5. 维护者自己的项目会明确披露，不按星标数量优先推荐。

## 机器可读 v2 边界

- `data/resources.json` 由英文主清单确定性导出，并由公开 **JSON Schema** 约束字段与归档状态。
- GitHub 项目的 `canonical_url` 与 `archived` 状态需要调用上游元数据核验；仅检查链接能打开不等于元数据已核验。
- `curated_at` 是目录审查/生成日期；可空的 `last_verified` 只在每条资源均被逐项核验后填写，且不能晚于 `curated_at`。
- 链接检查默认采用 `strict`：GitHub canonical/archive 元数据未核验即失败；`--metadata-policy soft` 只用于交互诊断，并会在报告中保留未核验数量。

## 目录如何保持可信

英文 README 是唯一的人工录入来源。导出脚本、测试和 CI 分别检查生成结果、数据结构与提交一致性：

```mermaid
flowchart LR
    R["README.md<br/><i>人工收录条目，<br/>11 个注册分节</i>"] -->|"export_resources.py<br/>确定性导出，遇到未注册<br/>分节直接报错"| J["data/resources.json<br/><i>schema 2.0，SHA256，<br/>66 项</i>"]
    J --- S["resources.schema.json<br/><i>公开 JSON Schema</i>"]
    R --> T["测试（30 项）<br/><i>提交产物必须与重新导出<br/>逐字节一致</i>"]
    J --> T
    T --> CI["每次 push 触发 CI<br/><i>catalog.yml</i>"]
    CI -->|"每周 + 手动，<br/>strict 策略"| L["check_links.py<br/><i>66 项资源链接 + 54 项<br/>GitHub 元数据</i>"]
    L --> REP["link-check-report.json<br/><i>提交入库的发布证据：<br/>0 项硬失败</i>"]
```

## 本地验证

```bash
python scripts/export_resources.py --curated-at YYYY-MM-DD
python -m unittest discover -s tests -v
python scripts/check_links.py --metadata-policy strict
```

导出脚本会把英文 README 中的资源条目转换为 `data/resources.json`。重复 URL、非法日期、未来日期和 `last_verified > curated_at` 会直接报错。链接检查区分正常响应、访问限制、明确失败、元数据不一致和元数据未核验；自动化检查不能替代人工判断资源质量。本地运行 strict 元数据核验前建议先设置 `GITHUB_TOKEN` 环境变量，避免因 GitHub API 限流提示“元数据未核验”。

## 贡献与许可

提交资源前请阅读 [`CONTRIBUTING.md`](CONTRIBUTING.md) 和 [`docs/curation_policy.md`](docs/curation_policy.md)，并披露你与项目的关系。也可以直接使用[结构化资源建议表单](https://github.com/Anonymousyz/awesome-ai-production-readiness/issues/new?template=resource-suggestion.yml)。

目录数据、生成的链接检查证据、文字材料和自动化代码不采用同一份笼统许可证。请以 [`LICENSE-SCOPE.md`](LICENSE-SCOPE.md) 的逐路径矩阵为准：目录/文字类路径通过 [`LICENSE`](LICENSE) 采用 CC0-1.0；Python 脚本与测试、`data/resources.schema.json`、CI 模板通过 [`LICENSE-CODE`](LICENSE-CODE) 采用 MIT。根目录 CC0 不适用于这些仅采用 MIT 的路径。各项目、名称、商标、专利及源码仍受其自身权利约束，收录不构成转授权或背书。

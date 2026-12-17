# MATLAB / Simulink 自动化仿真 Agent Skills

面向 **Codex / Claude Code / GitHub Copilot CLI 等支持 Agent Skills 的编码智能体** 的一批技能，覆盖从需求与规格、模型搭建、布局整理、参数试验、批量仿真到代码审查、文档查阅和故障报告的完整链路。适合用 AI 智能体驱动 MATLAB R2023a+ 与 Simulink 做基于模型的设计（MBD）和自动化仿真实验。

本仓库是从 AI-Simulinker 项目中整理出的技能集合，排除了与录屏视频制作相关的技能，只保留用于开发自动化仿真的部分。共 **19 个 skill、77 个文件、约 534 KB**，无需安装依赖即可阅读和分发。

## 快速使用

这些技能按 Agent Skills 约定组织为 `<name>/SKILL.md`，配套 `references/`、`assets/`、`scripts/` 与 `manifest.yaml`。把它们放进智能体读取技能的位置即可：

```powershell
# 项目级（推荐）：在项目根目录执行
git clone https://github.com/Rowan0058/matlab-simulink-agent-skills.git skills-release
Copy-Item -Recurse skills-release\skills\* .agents\skills\
```

```bash
# 用户级（对所有项目生效）
cp -r skills-release/skills/* ~/.agents/skills/
```

然后在智能体里用 `$simulink-build-model` 之类的指令调用，或直接描述任务让智能体按 `SKILL.md` 的 `description` 自动匹配。

### 前置条件

- 官方技能需要配合 MathWorks 的 [MATLAB Agentic Toolkit](https://github.com/matlab/matlab-agentic-toolkit) / [Simulink Agentic Toolkit](https://github.com/matlab/simulink-agentic-toolkit) 以及 [MATLAB MCP Server](https://github.com/matlab/matlab-mcp-server) 使用；`manifest.yaml` 中列出了每个技能要求的 `required-tools`（如 `model_edit`、`model_read`、`model_check`）和 `required-products`。
- 部分技能有版本要求，例如 `matlab-create-live-script` 需要 R2025a+，`simulink-build-model` 的 manifest 标注 `matlab-release: >=R2023a`。
- `matlab-read-documentation` 的 `scripts/*.p` 是 MathWorks 提供的 P-code 工具，需要配套的 MATLAB 环境，不能单独用文本编辑器执行。

## 目录结构

```
README.md                  本说明
LICENSE.md                 MathWorks PMRL 许可证全文
THIRD_PARTY_NOTICES.md     第三方来源、版权与 P-code 清单
.gitattributes             行尾与二进制标记
.gitignore
skills/                    19 个技能，每个目录下有 SKILL.md
├── generate-*/           规格与计划生成
├── matlab-*/             MATLAB 侧能力
├── simulink-*/           Simulink 建模、仿真、项目与库管理
├── stateflow-*/          Stateflow 图布局
└── simulinker-lab/       本仓库自建的项目级技能（见下）
```

## 技能清单

「来源」一列中，`S` 表示 [Simulink Agentic Toolkit](https://github.com/matlab/simulink-agentic-toolkit)，`M` 表示 [MATLAB Agentic Toolkit](https://github.com/matlab/matlab-agentic-toolkit)，`自建` 表示由 AI-Simulinker 项目编写。

| 技能 | 用途 | 来源 | 关键依赖 |
|---|---|---|---|
| `generate-mbd-algorithm-specification` | 为控制器、信号处理、诊断、估计等算法生成系统/架构规格、实现计划与测试计划 | S | Simulink |
| `generate-plant-model-specification` | 为闭环仿真生成被控对象规格、架构、构建计划与验证计划 | S | Simulink |
| `matlab-create-live-script` | 创建/编辑/运行纯文本实时脚本（`.m`），支持富文本、LaTeX、分节与内联图；可把 `.mlx` 转为便于版本管理的 `.m` | M | R2025a+ |
| `matlab-debug-code` | 诊断 MATLAB 报错与异常行为：断点、工作区检查、try-catch 与常见错误模式 | M | — |
| `matlab-install-products` | 用 mpm 从命令行可复现地安装 MATLAB/Simulink/工具箱，适合 CI/CD、容器与批量部署 | M | 命令行 mpm |
| `matlab-list-products` | 列出指定 MATLAB 安装目录下已安装的产品与支持包 | M | — |
| `matlab-read-documentation` | 引导智能体查官方 MathWorks 文档，确认版本相关的函数语法、工作流与最佳实践 | M | `scripts/*.p` |
| `matlab-review-code` | 代码质量、性能、可维护性与 MathWorks 编码规范审查 | M | `check_matlab_code`、`matlab_coding_guidelines` |
| `simulink-arrange-model-layout` | 用 `model_edit` 布局引擎整理框图，解决重叠、交叉连线、子系统分组与自动排列 | S | `model_edit` 等 |
| `simulink-build-model` | 搭建和编辑 Simulink / System Composer / Stateflow / Simscape 模型的结构、参数、端口与连线 | S | `model_edit`、`model_overview` 等 |
| `simulink-curate-library-knowledge-graph` | 维护自定义库的 SATK 知识索引：修正模块分类、改进描述，让建模智能体选对模块 | S | Simulink |
| `simulink-draft-requirements` | 从模型生成需求草稿，优先写 `.slreqx`，无 Requirements Toolbox 时退化为结构化 YAML | S | Requirements Toolbox（可选） |
| `simulink-file-toolkit-bug-report` | 生成可复现、可交接、便于他人定位修复的独立缺陷报告 | S | Simulink |
| `simulink-manage-project` | MATLAB 工程/项目管理：路径、文件登记、标签、源码控制配置与生命周期 | S | Simulink |
| `simulink-sanitize-model` | 对外分享前脱敏与匿名化模型，剥离专有内容、元数据与名称 | S | Simulink |
| `simulink-setup-custom-libraries` | 登记/更新已有自定义模块库，配置模块策略与知识索引 | S | Simulink |
| `simulink-simulate-model` | 用 `SimulationInput` 非破坏性地配置仿真：参数覆盖、`parsim` 批量扫描、外部输入、`logsout` 数据取回 | S | Simulink |
| `stateflow-apply-layout` | 整理 Stateflow 图中通过 API 新增或历史遗留的重叠状态、转移与连接点 | S | Stateflow API |
| `simulinker-lab` | 在 AI-Simulinker 项目中用 Codex + 官方 MCP 连接本机 MATLAB，复现实机连通性、Simulink 示例与 Simscape Buck 建模仿真，或复核已有实验导出结果 | 自建 | 见下 |

> `simulinker-lab` 是本仓库唯一的项目自建技能，它引用了 AI-Simulinker 项目里的 `scripts/run_lab.py`、`scripts/verify_exports.py`、`runs/` 实验目录和 `.codex` 配置。若脱离该项目使用，需要按其 `SKILL.md` 中的说明准备对应脚本和目录；把它保留在此是为了完整记录当时的自动化仿真工作流。

## 来源与许可

- 除 `simulinker-lab` 外，全部技能内容版权归 **The MathWorks, Inc. (2026)** 所有，来自上述两个官方 Agentic Toolkit 的 `skills-catalog`，按其 **PMRL**（[许可证全文](https://www.mathworks.com/content/dam/mathworks/license/pmrl/license.md)）分发。完整条款见 [LICENSE.md](LICENSE.md)，来源与 P-code 明细见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- PMRL 允许源代码和二进制形式再分发（可修改），但**必须保留版权声明、条件列表与免责声明**，并且这些软件及其衍生作品**仅授权用于配合 MathWorks 产品与服务**。因此本仓库不作为通用软件库授权，也不适用于脱离 MATLAB/Simulink 的场景。
- 各技能 `SKILL.md` frontmatter 中的 `license` 字段与 `manifest.yaml` 均指向同一许可证，未作改动。
- `simulinker-lab/SKILL.md` 由本项目编写，不含 MathWorks 版权头。

## 使用边界

本仓库只做技能文件的整理与分发，不包含模型、仿真结果、录屏、音频、模型权重或任何凭据。技能会调用 MATLAB MCP Server 在本机执行代码，涉及模型读写与仿真运行，请在受信任的项目目录中使用，并遵循各 `SKILL.md` 里的授权与只读要求。

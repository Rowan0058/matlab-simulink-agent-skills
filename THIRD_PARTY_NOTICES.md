# 第三方声明

本仓库 `skills/` 下的 18 个技能来自 MathWorks 官方仓库，1 个（`simulinker-lab`）为本项目自建。

## 版权与许可

**Copyright 2026 The MathWorks, Inc. All rights reserved.**

这些技能按 [PMRL](https://www.mathworks.com/content/dam/mathworks/license/pmrl/license.md) 分发，全文见 [LICENSE.md](LICENSE.md)。按许可证第 1、2 条，此处重申其版权声明、条件与免责声明：

- 允许源代码和二进制形式的再分发与修改，但源码分发必须保留版权声明、条件列表和免责声明；
- 二进制形式分发必须在文档或其他随附材料中重现上述内容；
- 软件及其修改、衍生作品仅授权用于配合 MathWorks 产品与服务；
- 软件按「现状」提供，不含任何明示或默示担保，版权方不对任何直接、间接、附带、特殊、惩戒性或后果性损害负责（完整免责声明见 LICENSE.md）。

## 来源仓库

| 来源 | 仓库 | 本仓库中的技能数 |
|---|---|---|
| MATLAB Agentic Toolkit | https://github.com/matlab/matlab-agentic-toolkit | 8 |
| Simulink Agentic Toolkit | https://github.com/matlab/simulink-agentic-toolkit | 10 |

官方技能位于其 `skills-catalog/<分类>/<技能名>/` 下，本仓库只做了去分类扁平化（统一放到 `skills/<技能名>/`），未改动 `SKILL.md`、`manifest.yaml`、`references/`、`assets/` 与 `scripts/` 的内容。各文件自带的版权头、`license` 字段和 manifest 中的许可证链接均保留。

配套组件（**不在本仓库内**）：[MATLAB MCP Server](https://github.com/matlab/matlab-mcp-server) / [matlab-mcp-core-server](https://github.com/matlab/matlab-mcp-core-server)、[Agentic Toolkit Installer](https://github.com/matlab/agentic-toolkit-installer)。

## 二进制（P-code）文件清单

以下 7 个 `.p` 文件是 MathWorks 提供的 MATLAB P-code，属于 PMRL 第 2 条所指的二进制形式。其版权声明、条件列表和免责声明由本文件与 [LICENSE.md](LICENSE.md) 一并提供：

- `skills/matlab-create-live-script/scripts/executeLiveScript.p`
- `skills/matlab-read-documentation/scripts/DocUtilities.p`
- `skills/matlab-read-documentation/scripts/extract_page_slugs.p`
- `skills/matlab-read-documentation/scripts/fetch_doc_page.p`
- `skills/matlab-read-documentation/scripts/fetch_product_index.p`
- `skills/matlab-read-documentation/scripts/find_replacement.p`
- `skills/matlab-read-documentation/scripts/get_local_function_list.p`

## 自建内容

`skills/simulinker-lab/SKILL.md` 由 AI-Simulinker 项目编写，不含 MathWorks 版权头，用于记录该项目中基于 Codex 与 MATLAB MCP 的自动化仿真复现流程。

---
name: simulinker-lab
description: 在 AI-Simulinker 项目用 Codex 和 MathWorks 官方 MCP 连接 Windows MATLAB R2024b，复现实机连通性、Simulink 示例、Simscape Buck 建模与仿真，或校验已有实验导出结果。适用于本项目的模型读写、参数试验和故障定位。
---

# 在本地复现 Simulink 实验

以含有本文件的项目为根目录。只处理 MathWorks 公开示例和本项目原创文件。不要扫描工作资料、附着已有 MATLAB 会话、改写任何已有仿真文件、修改全局 Codex 配置、变更登录或升级 MATLAB。修改模型应在新实验目录从源脚本重建，或用新文件名另存到新目录。仅查阅过去结果时不启动 MATLAB。

## 选择最小操作

- 读报告或复核最近一次完整实验，先看根目录 README.md 和 runs 下目标目录的 completed.json、buck/metrics.json、example/example.json。执行 python scripts/verify_exports.py，或附加指定的目录名，如 YYYYMMDD_HHMMSS_ffffff_all。只读取项目结果和已记录的官方示例源哈希。
- 检查配置用 codex mcp get matlab --json。实际连通测试用 python scripts/codex_mcp.py，确认 R2024b、6*7=42 和三个附加包。若当前对话已提供 evaluate_matlab_code，也可直接调用，project_path 传项目根的绝对路径。
- 复现单项用 python scripts/run_lab.py example 或 python scripts/run_lab.py buck。完整复现用 python scripts/run_lab.py all，完成后执行 python scripts/verify_exports.py。命令使用本机 Codex app-server、临时会话和 mcpServer/tool/call，无需模型对话。保留所有 runs 子目录和 rpc.jsonl，每次执行只生成新目录。
- 快速定位故障看本次 rpc.jsonl 最后的工具和错误，并对照 logs/server 中对应时间的日志。对话看不到新工具时，先试项目内 CLI 脚本。配置正确但首次启用慢时，检查 MATLAB 初始化和许可证，避免重复并发启动。不要把仅列出工具当作调用成功。

## 开展新试验

1. 先确认真实路径、版本和授权范围。用 model_overview、model_read 识别结构，从返回的 ID 查询 model_query_params。targets 和 params 为 JSON 数组字符串，compile 传字符串 false 或 true。带换行的模块名用 SID 解析。
2. 对新建模型复用 scripts/create_buck.m 与 scripts/buck.py 的空模型、ModelWorkspace、model_edit、model_read、model_check 顺序。结构变更分作用域提交，物理连接用 <->，信号用 ->。参数化设计先在新文件中设置，避免覆盖历史运行。优先使用标准库，禁止加载未经授权的自定义库。
3. 仅运行参数对照用 Simulink.SimulationInput.setVariable 并指定模型工作区，限时运行用 setModelParameter。官方示例先复制并改名，内存标记明确的信号日志名，结束用 close_system(mdl,0)。比对源文件与副本的 SHA-256。
4. 参考 scripts/verify_buck.m 和 scripts/plot_buck.m。变步长均值用 trapz 除以时长，PWM 用左值保持，稳态取完整周期。分别报告冷启动峰值、稳态均值、峰峰值、模型假设和误差。若工作点、频率或负载变化，重算采样窗口、最大步长和理论判据，先检查连续导通假设。保留原始波形、日志、模型和验证脚本路径。
5. 以实际输出为准。若发生失败，保留失败目录，说明哪一层失败及哪些结果仍有效。不要把仿真验证扩大为样机或器件安全结论。

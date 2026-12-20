# 单卡 RTX 5080 上的神经网络架构实验（2026-09 → 2026-12）

### 一个 AI 撰写的、可撤回的研究日志：88 章主日志 + CT-Loop / 快速权重记忆 / Loop-LM

> **AI 生成文档。** 本仓库的原始实验记录、报告和本 README 均由 AI 研究代理（DeepSeek Harness，`deepseek-v4.1-flash`）在人类指导下撰写；实验由 AI 设计、运行和分析。人类协作者提出了研究问题与大量架构构想、提供了 RTX 5080、在过程中提出修正，并要求把这些历史记录整理公开。**没有人类手写或逐行编辑这些正文。** 详见 [AI_DISCLOSURE.md](AI_DISCLOSURE.md)。
>
> **纯文档归档。** 本仓库只有 Markdown 文档、23 张被日志引用的 PNG 图和许可/引用元数据；**没有 Python 脚本、模型权重、原始数据集、原始 per-run JSON、日志或 checkpoint**。原始记录是中文；仅对本地绝对路径做脱敏、将引用图统一放入 `figures/` 并添加归档说明，正文未改写。
>
> **未经同行评审，且包含大量已撤回/已更正的数字。** 这是按时间顺序保存的工作日志，不是论文，也不是最终结论。很多早期 headline 被后续控制实验推翻；**每个数字的可信度以它所在章节末尾的修正与 README 的状态提示为准**。不要把它当作定论引用。

**English abstract.** This repository archives the pre-CoT half of a single-GPU research programme (September–December 2026): an 88-chapter Chinese technical log of small-scale neural-architecture and learning experiments (FFN/activation benchmarks, modular and sparse wiring, cross-layer connections, MoE, multi-token prediction, Pavlovian/spiking/continuous-time models, bio-inspired plasticity, continual learning, program search and grammar priors, oscillator memory, asynchronous local learning), plus the post-log **CT-Loop** survival-world report, the **fast-weight memory** report and the **Loop-LM L-series**. Everything is AI-written, unreviewed and deliberately retraction-aware: many headline claims were withdrawn or reversed by the authors' own later controls. It is documentation only — no code, checkpoints, datasets or raw logs. The final stage, **scratchpad internal chain-of-thought** (2026-12-11 → 12-20), is in the companion repository **[internal-cot-loops](https://github.com/qingyiqiuci/internal-cot-loops)**.

---

## 这是什么

这不是“我们提出了一个新架构并赢了”的论文仓库。它是一个 AI 研究代理在单张 RTX 5080（16 GB）上、从 2026 年 9 月到 12 月做的**架构与学习机制探索的原始记录**，外加事后整理的三份后续报告。核心问题一路变化：

1. **哪些结构因素真正影响小网络的能力与效率？** 参数、激活、FFN 变体、跨层连接、模块化稀疏、MoE、剪枝/生长、条件计算。
2. **生物启发的机制能不能迁移到人工网络？** 巴甫洛夫条件反射、连续时间、脉冲神经元、STDP、树突、局部学习规则、混合训练、持续学习、样本效率。
3. **如果结构本身不够，能否把先验放进假设空间？** 程序搜索、语法、验证集仲裁、算符发现、表示分解。
4. **固定状态能否替代注意力？关联记忆、异步稀疏网络、反馈延迟、顺序痕迹、可塑连接。**
5. **把连续时间、门控写入和 Loop Transformer 放进生存世界（CT-Loop）；把快权重记忆和循环深度放进语言模型（LM / LOOP）。**
6. **最终转向离散提交的 scratchpad internal CoT**（见配套仓库）。

一句话总结：**在很小的合成任务上，很多“结构故事”在公平控制下失效或反转；少数条件性结论站住了；最强的方法论资产是撤回、对照和审计记录本身。** 它没有证明任何架构能解决真实语言的样本效率、持续学习或长上下文问题——这正是后来转向 internal CoT 的背景。

---

## 时间线与配套仓库

| 时间（2026） | 工作 | 归档位置 |
|---|---|---|
| ~09-08 → 12-03 | 主日志：88 章，13,124 行（原 13,122 + 归档说明 2 行），2,978 行表格（含表头、不含分隔行）。从基础微基准、架构变体，到生物启发、程序搜索、振荡器记忆、异步持续网络 | [TECHNICAL_LOG.md](TECHNICAL_LOG.md) |
| 10-29 → 11-10 | 四份专题验证：ARC、延迟回忆、拓扑/进化、七条结论的因果验证 | [source_reports/](source_reports/) |
| 11-19 | 交接文档：多理解器 / 时间连续性 / 顺序痕迹 / 结构可塑性（对应主日志 §81–§84） | [source_reports/HANDOFF_2026-11-19.md](source_reports/HANDOFF_2026-11-19.md) |
| 12-02 → 12-03 | 异步持续网络 v0.1 冻结报告（主日志 §85；§86–§88 是后续失败轮次） | [source_reports/ASYNC_V01_REPORT.md](source_reports/ASYNC_V01_REPORT.md) |
| 12-05 → 12-08 | **CT-Loop**：连续时间 + 增量输入 + Loop Transformer，放在 48×48 生存世界 | [CT_LOOP_REPORT_FINAL.md](CT_LOOP_REPORT_FINAL.md)、[CT_LOOP_RESULTS.md](CT_LOOP_RESULTS.md) |
| 12-08 → 12-11 | **Fast-weight memory**（MQAR/passkey/induction）与 **Loop-LM L 系列** | [FAST_WEIGHT_MEMORY_RESULTS.md](FAST_WEIGHT_MEMORY_RESULTS.md)、[LOOP_LM_RESULTS.md](LOOP_LM_RESULTS.md) |
| 12-11 → 12-20 | **Scratchpad internal CoT**：cached scratchpad loop、真实数据深度分配、真实 LLM middle-loop / entry-skip、失败定位 | 配套仓库 [internal-cot-loops](https://github.com/qingyiqiuci/internal-cot-loops) |

*日期依据：文件系统时间与文档内明确日期。主日志本身很少给逐章日期，因此不要从中推断精确的逐实验日期。*

---

## 仓库内容

| 文件 | 内容 | 规模 / 状态 |
|---|---|---:|
| [TECHNICAL_LOG.md](TECHNICAL_LOG.md) | **主日志（88 章 + 附录 A，附录在 §69 与 §70 之间）**：从 FFN 基准到异步认知网络。保留全部原始表格、修正段与 bug 记录 | 13,124 行 / 归档 660 KiB（原 688 KB）/ 2,978 行表格；约 09 月 → 12-03 |
| [CT_LOOP_REPORT_FINAL.md](CT_LOOP_REPORT_FINAL.md) | **CT-Loop 现行叙事总结**（12-08；首段日期为初稿，正文含 12-07/08 增补） | 1,182 行 / 158 KiB / 318 行表格 |
| [CT_LOOP_RESULTS.md](CT_LOOP_RESULTS.md) | **CT-Loop 按时间顺序的原始台账**：§1–§27 含早期/已替换数字；§28（含编号 29.00–29.16 的子节）是独立代码审计、bug 与 v4 重验 | 3,733 行 / 271 KiB / 968 行表格 |
| [FAST_WEIGHT_MEMORY_RESULTS.md](FAST_WEIGHT_MEMORY_RESULTS.md) | **快权重记忆**：门控多时间尺度 fast-weight 对 window attention 的替代（MQAR/passkey/induction；TinyStories 为负） | 185 行 / 14 KiB / 44 行表格 |
| [LOOP_LM_RESULTS.md](LOOP_LM_RESULTS.md) | **Loop-LM L 系列**：残差共享权重循环 R 扫描、anchor 注入、探测；检验“R>3 退化是因为缺输入锚点” | 250 行 / 15 KiB / 84 行表格 |
| [source_reports/](source_reports/) | 已并入主日志的 6 份专题源文档（交接、ARC、RECALL、TOPO、VERIFY、async v0.1）；保留更长的原始修正轨迹 | 约 180 KiB |
| [figures/](figures/) | 23 张被上述文档引用的图（主日志 7 张 + 拓扑源报告 1 张；CT-Loop 11 张 + 架构图 1 张；LM/LOOP 3 张） | 约 3.0 MB PNG |
| [AI_DISCLOSURE.md](AI_DISCLOSURE.md) | 谁做了什么、AI 写到什么程度、哪些没验证、如何脱敏 | — |
| [CITATION.cff](CITATION.cff) / [LICENSE](LICENSE) | 引用元数据；CC BY 4.0（文档与图） | — |

*计数口径：表格行 = 以 `|` 开头的表头+数据行，不含 `|---|` 分隔行。图象方面，8 张（主日志 7 张 + 拓扑报告 1 张）在正文以 Markdown 嵌入；CT-Loop/LM 的 15 张在原始报告里以 `figures/...` 文字路径引用，未改写为嵌入图，可直接在 `figures/` 查看。*

**没有收录：** 早于独立审计的 `CT_LOOP_REPORT`（其数字已被作者自己作废）；设计备忘录 `ARCH_IDEAS` / `ARCH_CANDIDATES_10` / `ARCH_META_ATTENTION`（无实验，且包含对私人对话的逐字引用）；`async_v01/spec.md`（接口契约）；所有脚本、权重、数据、日志、JSON。**不要**把本仓库当作可复现代码包。

---

## 主日志怎么读：88 章的章节地图

主日志有 13,124 行（含归档说明），不建议线性读完。下面的地图按主题分段，并标出每段最值得先看的结果/撤回。**括号内是章号。**

| 章节 | 主题 | 代表性内容（含撤回） |
|---|---|---|
| **1–19** | 基础基准、架构组件、稀疏/模块化/剪枝/生长 | 参数效应远大于结构效应（在约 6.3k MLP 上：参数约 150%、激活约 27%、结构约 8–17%，ch 12/19）；任务匹配的静态模块化 11.7k 参数、MSE 0.0266，vs Mono 0.0786（ch 13）；门控压缩/剪枝收益在参数对齐后多消失；动态重连无效（ch 16–18） |
| **20–25** | 因果掩码 bug、MSCP、可开关连接、四个新方向 | **SDPA/MHA mask 约定相反**使 ch 20/21 的“现代 Transformer 大胜”作废：修正后 Modern 0.2847 vs Std 0.2997（5.3% 优势，不是 174–237×）；MoE 专家通信的增益被参数/种子控制撤回（ch 22）；MSCP 的 6.7× 是确定性递推上的聚合方向预测，不是解码加速（ch 23）；结构化压实让 H=512 的推理快 3.24×，而连接级门控更慢（ch 24.5）；block-level 条件计算 1.29× 推理加速、CE +8.6%（ch 25.1）；局部密+长程稀在自家任务上连 Oracle 都输（ch 25.2）；方向 4 是 no-op（作废） |
| **26–28** | K=2 MTP / 承诺通道 | 2.00× 前向节省，但留下 0.4244 nat 信息缺口、**同 FLOPs 无收益**；承诺通道在 600 步似乎赢，4,000 步收敛后反转（C .9296 vs P .9729，ch 28） |
| **29–37** | Pavlov、连续时间、脉冲神经元、STDP | Pavlov 条件反射可复现（ch 29/33）；3 个 AdEx 神经元复现 8/9 个特性（ch 32，能力演示非学习）；“liquid / 连续时间”机制在更严格种子/采样控制下大多不成立（ch 30–31）；工作记忆任务过难/有 bug（ch 43，后修正） |
| **38–46** | 混合训练、读出、生物学习规则、持续学习/流 | 纯 Hebbian/Oja 与 FA/DFA 的“生物优势”多为学习率效应（ch 40）；混合训练/可训练读出没有稳定打赢简单基线；选择性冻结 + 薄读出在 recurring 流中更稳（ch 43/46）；“突触巩固”实为简化 Synaptic Intelligence，且在 drift 下失败（ch 44–45） |
| **47–55** | 树突、规律发现、多巴胺/全局信号、动态学习率 | 修正后的树突在合适拓扑下 5.9× 参数效率（ch 47）；九系统在人类尺度预算下仍贴近多数类基线（ch 54）；OOD 置信度反校准；瓶颈在**表示**（ch 55）；“surprise 调学习率”两次反转，最终发现是接口/归一化错误（ch 51–53 + ch 70 回填） |
| **56–69** | 程序搜索、语法、表示优势 | 先验匹配时约 50× 样本效率：`add4` 0.998@40 样本 vs 校准梯度 0.876@2000（ch 56）；残差两项搜索把 `compose` 0.752→0.998（ch 61）；换随机表先验即崩：0.517 vs 表 0.999（ch 56.5）；10 个样本仍只有 44%/15% headroom（ch 69.12）；表示是串联链（维度门控→离散化 2–3×→算术先验改变 scaling，ch 69.17） |
| **70–84** | 惊奇、ARC/延迟回忆/拓扑验证、多理解器、顺序、可塑连接 | 相位寻址振荡器在训练过的 d≤32 上 1.000 / 外推 d=33–63 为 0.997–0.999（约 142k 参数、8 seeds）；记忆时域约 80 步，超出后下降（ch 72–73）；Lyapunov“临界性”其实是 357 个死神经元 + QR 基陷阱（ch 74）；多理解器只是更快到阈值（2.0–2.7×），不是更高最终精度（ch 81）；顺序痕迹真实且特异（ch 83）；“环境决定连接”失败（ch 84） |
| **85–88** | 异步持续网络 v0.1–v0.8 | **机制层通过、认知层失败**：更新率 0.66–1.33% vs 同步 100.5%；计算比 0.031 vs 1.034（33× 更少）；相位锁定 0.686 vs 0.024 基线；手工接线基底 0.8654 vs 地板 0.0133；但局部标量奖励规则在七类干预后仍学不会，v0.1 主假设 H6 配对差 −0.0082，95% CI [−0.248, +0.270]（ch 85–88） |

**附录 A**（物理上位于 §69 与 §70 之间；原文目录/链接称“文末”）：2026-10-18 一次错误编辑删掉 5,360 行；后来从会话日志里逐字符重放恢复。它既是事故记录，也是“工具调用日志就是备份”的方法论案例。

---

## 哪些结论站住了（条件性/正向）

以下都**只在原始小规模合成设定内**成立；不要把“正向”读成通用结论。

- **任务匹配的模块化稀疏**（ch 13、76）：在四块模块化教师上，11.7k 参数的模块化网络 MSE **0.0237**，优于 21.8k 的 Mono96（0.0847，3.5×）和同规模 Mono61（0.1411，6×）；换到无块结构的随机稠密教师，顺序反转（0.0822 vs 0.0027，约 30× 更差）。它是“匹配先验的刀”，不是通用改进。
- **结构化稀疏 / 条件计算是少数真实推理加速**（ch 24.5、25.1）：结构化压实让 H=256/512 的推理分别快 1.94× / 3.24×；block-level 条件计算 MoD(k=1) 10.04 vs 12.99 ms/infer（1.29×），代价是 CE 0.2913 vs 0.2683（+8.6%）。连接级门控在朴素 PyTorch 下反而更慢。
- **把正确的先验放进假设空间**（ch 56–61）：在匹配先验的 `add4` 上，程序搜索 40 个样本到 0.998，而校准梯度要 2,000 个样本到 0.876；残差引导的两项搜索把 `compose` 从 0.752 提到 0.998。**换到随机表/错误语法就崩**（0.517 vs 0.999；在错误先验/随机表下仍对 70.5%/75.2% 的未见输入作答，作答时准确率仅 0.263/0.381，接近随机）。
- **相位寻址的振荡器记忆**（ch 72–73）：最终配方 2,048 个振子、约 142k 参数，在训练过的 d≤32 上 1.000，外推到 d=33–63 为 **0.997–0.999**（8 seeds）；机制是相位对齐而非查表。**边界**：记忆时域约 80 步；512 神经元变体在 L=128/256 时掉到 0.64/0.23，延迟缩放是容量受限的。一个早期的 361k 参数 512 神经元/MLP 版本曾与约 200k 的 Transformer 比较（参数更多），最终 142k 配方并非如此。
- **多个理解器 / 顺序 / 选择**（ch 81、83）：参数与 FLOPs 对齐后，四个头比一个宽头**快 2.0–2.7×** 达到 unseen-combination ≥0.9，但最终精度没有更高；交换两个有效事件翻转 96.4–96.7% 的预测而准确率保持，打乱无关事件为 0%。
- **异步网络的“机制层”**（ch 85–88）：事件驱动、稀疏、局部可塑性、因果性、检查点回放都通过审计；**但纯局部规则 + 标量奖励学不会精确时序**。这是清晰的能力边界，而不是“异步架构不行”的普遍结论。
- **CT-Loop**（12-05→08，见 [CT_LOOP_REPORT_FINAL.md](CT_LOOP_REPORT_FINAL.md)）：在生存世界里是**有边界的正结果**——最终 12k 配置（1.36M 参数、冻结行为基因 t3=0.7、静态 split routing）训练 **83.89/76.87**（n=2）、冻结权重评估 **87.95/77.91** vs 基线 82.42/73.64。收益主要来自命中事件巩固、行为阈值修正与路由，**不是“多循环几圈”**；一个 400k 长跑在 290k 左右出现晚崩（88.3%→62.2%），归因在台账末尾尚未收束。
- **Fast-weight memory**（12-08→11，见 [FAST_WEIGHT_MEMORY_RESULTS.md](FAST_WEIGHT_MEMORY_RESULTS.md)）：门控多时间尺度快权重替代窗口注意力是**真实且可测的**：MQAR 0.742→**0.999/1.000**，passkey 0.012–0.066→**0.410–1.000**，induction 0.004→**0.015–0.965**（3k 步；seed1 长跑 9k 到 0.826）。**边界**：种子方差大（有失败/NaN）、快权重分支（当前 doubling-scan 实现）比全注意力慢约 **3.4×**、TinyStories 上无实质收益（1.5078→1.4999，而 window-128 已达 1.5055）。
- **Loop-LM L 系列**（12-11，见 [LOOP_LM_RESULTS.md](LOOP_LM_RESULTS.md)）：**没有复现“R>3 退化”**；3,000→9,000 步后 R4=1.4234 ≈ R6=1.4223（9k 复核为每配置 n=1；3k 为 3 seeds）；循环深度是**参数效率**装置（同参数 plain L3=1.4577），但在**同算力**下输给 plain L6=1.4004 / L8=1.3789，且 R≥4 饱和。anchor 注入、前缀/KV 锚定没有系统性收益。

---

## 哪些被推翻或失败（读日志前必须知道）

- **跨层/现代 Transformer 的最早“大胜”被推翻**（ch 20–21 → ch 23）：SDPA 与 MHA 的 mask 语义相反，令 SDPA 模型变成反因果；用未来扰动测试抓出（query t=0 改变未来 j=3 时 MHA 输出 0.0000、SDPA 3.6415、修正后 0.0000）。修正后 Modern 0.2847 vs Std 0.2997，且原对比参数不等。
- **MoE 专家通信的增益被撤回**（ch 22）：原始 4–7% 增益伴随 +24–36% 参数与单种子噪声；参数对齐 + 3 seeds 后差距被种子 SD 淹没，3,000 步时全部过拟合（MLP 0.5366 vs MoE 0.8040；train/test 0.0011/0.8181），且负载熵 0.985 说明不是路由坍塌。
- **多 token 预测的承诺通道优势反转**（ch 27→28）：600 步时 C(2,4) 生成 .3392 vs P .2998；“同 FLOPs” MTP 只是打平或更差，无墙钟收益；4,000 步后 C .9296 vs P .9729。
- **“液态/连续时间胜出”是 2-seed 假象**（ch 31）：宽间隔上 LTC .185 vs time-in-dynamics .096；5 seeds 后 .1400 vs .1500，唯一 4/5 一致的是 time-in-dynamics > time-as-input（+0.031）；DT=1 的 CTRNN 代数上就是 leaky RNN。
- **生物局部规则的“免费优势”多为学习率效应**（ch 34→40）：高噪声下 DFA .749 > BP .720 在看到 BP lr 低 4 倍后消失；匹配 lr=.02 后 BP .6301 > FA .6010 ≈ DFA .6283；Hebb 的残差只有 +.0083–.0175。纯 Hebbian/Oja 在受控蒸馏任务上接近随机。
- **“惊奇调学习率”两次反转**（ch 51–53 → 70）：先认为加速错、后认为减速对、最终发现是接口/归一化错误（梯度幅度本身已含惊奇，再乘 m 等于平方）；幅度信号无法区分噪声/难 batch/真规则切换。完美知道规则切换时，加速仅在**类别级新规则** +0.0064（5/5），同族翻转 −0.0049（2/5）。
- **其他被撤回/失效的 headline**：门控/可训练稀疏的压缩收益（参数对齐后不如 PlainWide，ch 16/24.3）；动态重连无效（ch 18）；局部密+长程稀在自家任务输给 Oracle（ch 25.2）；`compose` 的“表示三要素可加”被改为串联链（ch 69）；延迟反馈的“槽寻址/窗口冗余配对”机制被撤回，实际是初始化彩票（ch 82）；Lyapunov 临界性是死神经元假象（ch 74）；“进化找到了通用更好的拓扑”被撤回，进化结构在 recall8 只有第 13 百分位（ch 75）；“环境决定连接强度”失败（ch 84）；异步局部学习在七类干预后仍失败（ch 85–88）。
- **还有大量未解决的边界**：人类 10 样本对比从未测量；多数任务为 2–5 seeds，个别结论只有 2 seeds 或 n=1；随机表/语法外的泛化、算符发明、长延迟（>150 步）、深度 ≥4 的程序搜索、真正多查询 recall 等均未解决。不要把“没测出”当成“不存在”。

---

## 方法论：这批日志为什么还值得保留

如果只看成败，大部分尝试是失败或条件性的。值得保留的是**控制与自我纠错的过程**：

- 参数、FLOPs 对齐；多 seed 与配对差；预注册阈值；打乱标签/打乱输入/无操作（no-op）门禁；随机表（`arb`）对照；Oracle / truth / 梯度三臂。
- 单项测试抓出**因果掩码** API 语义错误；后续所有注意力结果都在修正后重做。
- 检查“理论稀疏加速”与“实测时间”：门控更慢，只有结构化压实真的省时间。
- 用 64 样本验证集准确率作为置信信号（r=0.869/0.906），而不是把 softmax 当校准；发现 softmax 在 OOD 上反校准。
- 保留撤回、bug 和事故记录：5,360 行误删后从会话日志逐字符恢复；no-op 产生“完全稳定”的三个相同结果；工具报错不等于没有执行；参数/种子未对齐时“大胜”不可信。
- 明确的“不声称”：这些结果不外推到真实语言/视觉/规模；没有人类实验；“生物启发”大多是机制移植，不是生物证据。

---

## 局限与使用注意

1. **规模与任务**：除 LM track 外，几乎全是小型合成任务（数十维、4–10 类、几百到几十万参数）；主日志中最深的模型测试多为 4 层、d=128、≤842k 参数。它不能支撑关于 LLM、视觉、通用智能或 scaling law 的结论。
2. **统计**：很多章节是 2–5 seeds；个别结论只有 2 seeds 或单配置；有些“人类尺度”对比没有人类数据。请按种子数理解效应量，不要把 CI 之外的精度当精确值。
3. **原始记录性质**：文档内保留了中途错误、互相冲突的数值和早期结论。**后章往往撤回/修正前章**；阅读时以各章末尾“修正/勘误/结论”和本 README 的状态提示为准。`CT_LOOP_RESULTS.md` 的早期 §1–§27 尤其要被 §28（含编号 29.00–29.16 的子节）覆盖。
4. **CT-Loop 的未决问题**：400k 长跑晚崩的行为层归因在台账最后仍未收束；部分最终数字 n=2；不要把 12k 配置当成已稳定收敛的渐近线。
5. **Fast-weight memory 的边界**：部分种子失败/NaN；快权重分支慢 3.4×；TinyStories 无实质收益；L=1024 欠训练。它是“机制可行 + 有代价 + 不稳”，不是可部署方案。
6. **Loop-LM 的边界**：TinyStories 子集、d384 / 6 head / seq512、3k–9k 步；9k 复核为每配置 n=1（3k 为 3 seeds）；R>3 退化在 9k 后消失，同算力下 plain 更深模型更好。不要把它读成“循环无用”或“循环一定退化”。
7. **AI 撰写 / 未同行评审**：包括本 README 在内的所有文字都是 AI 写的；数字来自 AI 生成的内部报告，**没有经过独立复现实验**。发布前有独立的 AI 子智能体做文档审计（以及更早 CT-Loop 自身两轮代码/对抗审阅）；这些都不是人类同行评审，也没有重跑实验。
8. **脱敏**：把本地绝对路径替换为 `./`、`<working-dir>`、`python` 等，把图集中到 `figures/`，并把指向未收录 prereg 的链接改成文字说明；保留正文，包括“用户构想”等历史措辞和内部工作过程。没有发布任何对话记录、脚本或原始日志。

---

## 与 `internal-cot-loops` 的关系

- **本仓库**：2026-09 → 12-11 的架构、学习机制、CT-Loop、快权重记忆和 Loop-LM。它回答的是“为什么最后转向离散提交的 internal CoT”：循环深度本身在 LM 上只是参数效率，快权重记忆有边界，纯局部异步学习学不会时序，先验/表示决定上限。
- **[internal-cot-loops](https://github.com/qingyiqiuci/internal-cot-loops)**：2026-12-11 → 12-20 的 scratchpad loop / 真实数据深度分配 / 真实 LLM middle-loop、entry-skip、skip-middle / 失败定位，连同 prior-art 定位。该仓库是更窄、更新的整理版；本仓库是它之前的大量原始工作。

**先读最短路径**：本 README → [TECHNICAL_LOG.md](TECHNICAL_LOG.md) 的 §19 + §25 + §69.17 + §85–88 → [CT_LOOP_REPORT_FINAL.md](CT_LOOP_REPORT_FINAL.md) → [FAST_WEIGHT_MEMORY_RESULTS.md](FAST_WEIGHT_MEMORY_RESULTS.md) → [LOOP_LM_RESULTS.md](LOOP_LM_RESULTS.md) → 配套 CoT 仓库的 README/REPORT。

---

## 引用与许可

- 引用：见 [CITATION.cff](CITATION.cff)；请注明这是 AI 生成的未评审工作记录，并引用具体文档/章节。
- 许可：文档与图采用 **CC BY 4.0**，见 [LICENSE](LICENSE)。第三方名称、基准和链接作品仍适用各自条款；本仓库不重分发第三方数据、模型权重或基准样本。
- 仓库：<https://github.com/qingyiqiuci/neural-architecture-experiments>

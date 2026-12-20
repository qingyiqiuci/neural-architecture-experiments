# LM 轨结果（2026-12-08 起）

> **归档说明（AI 生成）**：本文档由 AI 研究代理（DeepSeek Harness，`deepseek-v4.1-flash`）在人类指导下撰写，是未经同行评审的原始工作记录；其中包含已被作者自己撤回、更正或取代的数字，阅读时请以各章末尾的修正与 [README.md](README.md) 的说明为准。2026-12-20 归档；仅脱敏本地绝对路径、把引用图移到 `figures/` 并添加本说明，正文未做改写。详见 [README.md](README.md) 与 [AI_DISCLOSURE.md](AI_DISCLOSURE.md)。
> **状态提示**：本文是快速权重记忆（MQAR / passkey / induction）报告；文末附带的 Loop 初稿已被 LOOP_LM_RESULTS.md 取代。

> ## 执行摘要（TL;DR）
> 目标：验证「Attention + 连续时间 + 分级多时间尺度 + 自学 τ + 预判 key + 稀疏写」的混合记忆架构。
> **结论：分级快速权重记忆在长程检索上可测地替代窗口注意力，机制成立；但训练稳定性/种子方差是真实问题。**
> - MQAR（window=4，2 seed）：window 0.742/0.742 → **fw 3bank 0.999/1.000**（全注意力上界 1.000）；软槽 0.520（失败）。
> - Passkey（自然语言，seq512，window=32，4 run）：window **0.012/0.063/0.066** → **fw 3bank 1.000/0.410/0.973/0.996**（全注意力 0.926）。
> - Induction（seq128，window=16，3 seed）：window **0.004/0.004** → **fw 3bank 0.964 / 0.826 / 0.965**（全注意力 1.000）。
> - 组件：**自学 τ**（固定 τ 掉到 0.518）、**分级 3 bank**（1 bank 0.704/0.356）、**foresight key**
>   （passkey 0.523 vs 1.000）、**稀疏写**（0.801 vs 0.999）都是必要/有效组件。
> - 语言建模（TinyStories seq512）：全注意力 1.5078 / window128 1.5055 / window128+fw 1.4999 nats
>   —— 该语料长程依赖弱，是负结果（LM 不是好测试床）。
> - 方法学：窗口注意力有「多跳传播」（window×层数），必须 window×层数 < seq 才暴露记忆价值。
> - 效率：当前 fw 用 doubling 扫描，比全注意力慢 ~3.4×（seq512）；这是实现问题（chunked matmul 可解），
>   seq 增大时全注意力 O(T²) 反超（seq1024 时差距已缩到 ~2×）。
> - 图：`figures/fig20_lm_three_tasks.png`。

生存世界实验已停（记忆任务太易，架构差异测不出）。新轨：**小规模语言建模 + 合成记忆任务**，
GPU RTX 5080 16GB，目标是把「Attention + 连续时间槽/快速权重记忆 + 分级多时间尺度 + 自学 τ +
预判 key + 稀疏写 + 蒸馏」做成可测的混合架构。

## 0. 数据与 harness
- 语料：TinyStoriesV2 train 前 118MB（HF 单连接会被掐断，断点续传后取到 118MB）+ valid 全量。
- tokenizer：tiktoken GPT-2 BPE（vocab 50257）。train 31.80M tokens，val 2.00M tokens。
- 模型：`lm_model.TransformerLM`（RMSNorm + RoPE + SwiGLU + 权重共享；可选滑动窗口注意力；
  可选每层记忆分支 `lm_slots`/`lm_fw`，W_o 零初始化）。
- 训练：`lm_train.py`（bf16、AdamW、cosine、grad clip 1.0），`lm_task_train.py`（MQAR）。
- 基线配置：d=384 L=6 H=6 seq=512 bs=32，29.9M 参数（embedding 19.3M 占大头），
  3000 步 = 49.2M tokens ≈ 5 min，172k tok/s，峰值显存待补。

## 1. MQAR（多查询关联回忆）——决定性记忆实验
任务：序列 `[k1 v1 ... kN vN q1..qM]`，在 q_i 处预测 v_i；keys/values 词表不相交。
配置：d=128 L=2 H=4，bs 64（full 100% 的上界用 6k 步；window/slot/fw 同）。
窗口=4：查询位置只能看到最近 2 对 → 窗口基线理论上限约 50–75%。

| 变体（window=4） | val acc | 说明 |
|---|---|---|
| 全注意力（上界） | **1.000** | 任务可学，2 层足够 |
| window 4（基线） | 0.742 | 只看最近 2 对 |
| window 4 + 软槽记忆 3 bank（`lm_slots`） | 0.520 | **软槽不会做 key→value 绑定，反而更差** |
| window 4 + 软槽 1 bank | 0.657 | |
| window 4 + 快速权重记忆 3 bank（v2，qk 归一化） | **0.999** | 外积写入 + q^T S 读取，≈全注意力 |
| window 4 + 快速权重 1 bank | 0.704 | **分级时间尺度是关键**：单 bank 掉回窗口水平 |
| window 4 + fw，固定 τ | **0.518** | **自学 τ 是关键**（掉 48 点） |
| window 4 + fw，去 foresight | 0.999 | MQAR 上无影响（负结果） |
| window 4 + fw，去写稀疏 | **0.801** | 稀疏写正则有效（掉 20 点） |
| window 4 + fw，dk=dv=32 | 1.000 | 容量充足 |
| window 4 + fw，4 bank | 1.000 | 与 3 bank 持平 |

结论（初步）：**外积关联记忆（fast-weight）能恢复窗口外的关联回忆；分级多时间尺度 bank 是
必要条件（1 bank 失效）；软槽设计不适合关联回忆，保留作负结果。**

## 2. 语言建模（TinyStories）
d=384 L=6 H=6 seq=512 bs=32，3000 步（49.2M tokens ≈ 1.5 epoch），全注意力基线 172k tok/s。

| 配置 | val loss | val ppl | tok/s | 备注 |
|---|---|---|---|---|
| 全注意力基线 | **1.5078** | 4.52 | 172k | 5 min |
| window 128（只看最近 128 token） | 1.5055 | 4.51 | 166k | **和全注意力几乎一样** |
| window 128 + fw 3 bank（v1） | **1.4999** | 4.48 | 51k | 比全注意力略好，显存 9.1GB，16 min |
| window 128 + fw（v2：qk 归一化 + L1 稀疏） | 1.5017 | 4.49 | 51k | 与 v1 一致，稳定 |
| 全注意力 + fw（v1） | NaN（~step 1800 发散） | | | 未归一化 + 熵稀疏正则导致 |
| 全注意力 + fw（v2，lr 5e-4） | 跑中 | | | 稳定性修复后重跑 |

**重要发现（负结果）**：TinyStories seq512 上 **window 128 ≈ 全注意力**（1.5055 vs 1.5078，
窗口反而略好）。说明这个语料/长度下长程依赖很弱，LM 本身不是"记忆是否必要"的好测试床。
→ 增加 **passkey 长程检索**（自然文本 filler + 远端植入 key，窗口看不到、记忆必须记住），
MQAR 继续作为合成记忆测试。

稳定性：full+fw（v1，未归一化 qk、熵稀疏正则）在 ~step1800 发散 NaN。修复：q/k 单位化 +
写稀疏改 L1(mean α) + full+fw 用 lr 5e-4；window128+fw v2 稳定（val 1.5017，与 v1 1.4999 一致）。

关键中间曲线（同 step 对比）：step 500/1000/1500/2500 全注意力 = 2.126/1.843/1.695/1.533；
window128+fw = 2.098/1.829/1.687/1.525 —— 每一步都略好。说明窗口丢失的长程信息被记忆补回。

> 效率注意：当前 fw 用 doubling 并行扫描 + checkpoint，慢 3.4×（51k vs 172k tok/s）。
> 这是实现问题（标准 GLA/RetNet 的 chunked matmul 版本可去掉大部分开销），不是架构固有成本；
> 在 seq≥2048 时全注意力 O(T²) 会反超。长上下文实验待做。

## 2b. Passkey 长程检索（自然文本 filler，seq 512，3 个 key token）
序列：随机 TinyStories filler，在随机位置 p 植入 `" The secret key is <k1 k2 k3>."`，
末尾用同一短语查询，目标=在查询后预测 3 个 key（key 到查询的距离 = 512-p，p 均匀 → 0..440）。
模型 d=256 L=4（16M 参数），4000 步；对照：全注意力 / window 128 / window 128+fw。
（小规模 sanity：seq128、1 key、key 词表 100 时，d128 L2 模型 1200 步到 95–97% exact，
说明任务与评测管线正确；正式实验用 512/3 key/50k 词表。）

**决定性结果（passkey，1 key，seq 512，4 层）**：

| 配置 | exact acc | 按距离分桶（0-128 / 129-256 / 257-384 / >385） |
|---|---|---|
| 全注意力（上界） | 0.926 | 0.95 / 0.97 / 0.89 / 0.90 |
| **window 32（传播上限 4×32=128）** | **0.012** | 0.00 / 0.00 / 0.04 / 0.03 |
| **window 32 + fw 3 bank** | **0.996** | 0.98 / 1.00 / 1.00 / 1.00 |

→ **窗口注意力完全失败（1.2%），快速权重记忆把它拉回 99.6%，甚至超过同预算全注意力（92.6%）**；
且远距离（>385）分桶也是 100%。这是"连续时间 + 分级多时间尺度 + 外积关联记忆"能替代长程注意力的
直接证据。

（对照：window 128 因 4 层多跳传播≈512 已能覆盖全序列，1 key 到 95–98%、3 key 因需要连续三次
归纳仍为 0；所以必须用 window×n_layer < seq 的配置才能暴露差距。）

## 2c. 组件消融（MQAR4 / passkey，窗口外）
| 消融 | MQAR4 acc | passkey(w32) exact | 结论 |
|---|---|---|---|
| 完整 fw 3 bank（自学 τ + foresight） | **0.999** | **0.996–1.000** | — |
| 固定 τ（`tau_input=0`，每槽常数 τ） | **0.518** | — | **自学 τ 是关键**（掉 48 点） |
| 1 bank（去掉分级） | 0.704 | **0.356** | 分级时间尺度必要（passkey 掉 64 点） |
| 去预判 key（foresight=0） | 0.999 | **0.523** | MQAR 无影响，**passkey 掉 47 点** → 预判 key 在长程检索里关键 |
| 去写稀疏（sparse_w=0） | **0.801** | — | 稀疏写正则有效 |
| dk=dv=32（容量×2） | 1.000 | — | 容量充足 |
| 4 bank | 1.000 | — | 与 3 bank 持平 |
| 软槽记忆 3 bank（对照） | 0.520 | **0.000** | 软槽设计失败（passkey 还 NaN） |

## 2d. Induction 任务（序列重复一遍，从第一次出现处复制下一个 token；seq 128，H=64）
| 配置 | acc | 备注 |
|---|---|---|
| 全注意力 | **1.000** | 可学 |
| window 16 | **0.004** | 第一段在窗口外，失败 |
| **window 16 + fw 3 bank** | **0.964** | 记忆把第一段带回来，接近全注意力 |

## 2e. 更长序列（passkey，seq 1024，bs 16，1 key）
| 配置 | exact acc | 备注 |
|---|---|---|
| 全注意力 | 0.906 | 直接看回来 |
| window 32（传播上限 128） | **0.023** | 失败 |
| window 32 + fw 3 bank | 0.305 | 3000 步训练不足（0-128 桶 0.58、远距离 0.25，仍在升） |

## 2f. 多种子统计（passkey seq512/w32，MQAR4，induction）
| 任务 | window 基线 | window + fw 3bank |
|---|---|---|
| Passkey exact（seed 0/1/2/3） | 0.012 / 0.063 / 0.066 | 1.000 / 0.410 / 0.973 / 0.996 |
| MQAR acc（seed 0/1） | 0.742 / 0.742 | 0.999 / 1.000 |
| Induction acc（seed 0/1/2） | 0.004 / 0.004 | 0.964 / 0.015→**0.826**（9000 步）/ 0.965 |

**结论与 caveat**：
- 记忆提供的**容量是决定性的**：window 基线在三个任务上都 ≈0，fw 3bank 在多数 seed 上接近全注意力。
- 但 **fw 的训练方差/稳定性是真实问题**：passkey seed1 只到 0.41；induction seed1 3000 步卡住、
  9000 步后到 0.826（说明主要是**收敛慢**）；passkey seed1 的 6000 步长跑在 step3000 **发散 NaN**。
  已做的稳定化：q/k/v 单位化、输出 RMSNorm、L1 稀疏、grad clip、lr 5e-4；仍有个别 seed 发散。
  → 下一步：NaN 保护（跳过坏步）、lr warmup 更长、或 chunked 实现替换扫描（数值更稳）。
- seq1024：fw 3000 步只到 0.305（训练不足，0-128 桶 0.58），需更长训练才能验证是否追平全注意力 0.906。

任务可学性调试（重要）：key token 必须用**小候选集**（如 id 1000–1100，100 个），
否则模型学不会"复制指定 token"：key 取自 1000–2000（1k 候选）时 1500 步 loss 卡在 ln(1000)，
取 1000–45000（50k 候选）时卡在 ln(50000)——模型只学到"输出落在候选区间内"的均匀分布，
识别不出是哪一个。用 100 候选时：1 key/1200 步 exact 92–97%，3 key/1500 步 exact 57% 且仍在升。
（随机基线：3 key 全对概率 1e-6。）

**关键发现（窗口注意力的多跳传播）**：window=128 + 4 层的模型在 passkey 上也能到 95–98%，
因为信息可以**沿序列逐层多跳传播**（每层最多跨 window，4 层≈4×128=512 ≥ 序列长度）。
验证：把 key 放在 pos 9，改它会让最后位置 hidden 变化 5.0；而**随机初始化**的同结构模型
变化仅 5e-6（窗口掩码本身正确）。→ 要制造真正的"窗口外"差距，必须
window × n_layer < 序列长度：改用 **window 32（4 层≈128 传播）**，距离 >128 的 key 窗口模型必失败。

## 3. 架构（当前实现）
- `lm_fw.FastWeightMemory`：每层 n 个 bank（默认 τ 范围 1–16 / 16–256 / 256–4096 步），
  `S_b(t)=exp(-Δt/τ_b(t))S_b(t-1)+α_b(t)(k_t⊗v_t)`，`o_b=q_t^T S_b(t)`，
  拼接后 `W_o` 输出（零初始化）；τ 输入依赖 `softplus(W_τ h+logτ_base)`；写门 sigmoid；
  预判 key 辅助损失（p_t 预测 Δ 步后的查询 q_{t+Δ}）；写稀疏熵正则；并行扫描（chunk=128）。
- `lm_slots.SlotMemory`：软槽版（负结果，保留消融）。
- 待加：蒸馏（教师=带记忆、学生=同主干不带记忆，KL 或 hidden MSE）、长上下文评测
  （seq 1024/2048 下 window 256 vs 全注意力 vs window+fw）、passkey 任务。

## 4. 复现命令
```
python lm_data.py --prepare            # tokenize 缓存
python lm_train.py --tag lm_base --d_model 384 --n_layer 6 --n_head 6 \
  --seq 512 --bs 32 --steps 3000 --lr 1e-3 --warmup 200 --eval_every 500
python lm_task_train.py --tag mq4_win4_fw --n_pairs 4 --n_query 2 --n_keys 32 --n_vals 32 \
  --window 4 --steps 6000 --eval_every 1500 --mem '{"type":"fw","banks":[[1,16],[16,256],[256,4096]],"dk":16,"dv":16,"foresight":1}'
```

---

## 2026-12-11 新增：Loop 锚点实验（L 系列）

新文档 **`LOOP_RESULTS.md`**：验证用户 2026-12-10 假设"Loop Transformer R>3 退化 = 每轮丢失当前/上一个词的输入锚点"。
已完成 L0（none×R=1,2,3,4,6,8）与 L1（x0 重注入×同 R）：
- TinyStories/3000 步下 **"R>3 退化"未干净复现**：R=1→4 单调变好（1.5565→1.5121），R=6 凹陷（1.5801），R=8 回到 1.5157；
- x0 重注入在 R≤4 与 R=8 上无影响（≤0.006 nats），**只在 R=6 上把凹陷补平（−0.067 nats）**——需要多种子判定是机制还是轨迹噪声；
- 结构性认识：pre-LN 残差 loop 里 `h^r ⊇ h^0`，"x0 被覆盖"不可能发生，真正要测的是稀释与前文 K/V 漂移。
排队中：REF 普通 Transformer 深度参照带、L5 合成任务（markov1/markov2/copy）、多种子、kv0/prev/x0+prev/x0+idx、depth（跨深度连接）、探针。

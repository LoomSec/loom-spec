# COR-FDA：基于 `.lep` 的闭算子残差与分数缺陷代数形式化规范

> **状态**：`v0.1` 形式化设计与实现规范（规划中）。本文档定义 `loom-spec` 的统一数学内核 **COR-FDA（Closed-Operator Residual & Fractional-Defect Algebra）**、与 `loom-evm` / `loom-fuzz` 的三引擎契约、免搜索微小 TCB 证书格式，以及 `v0.1` 实现边界。

---

## 1. 设计总纲：零协议模板、零手写规范、零必选 SMT

`loom-spec` 不内置任何针对 ERC20、ERC4626、Uniswap、Curve 或借贷协议的 case-by-case 业务规则。整个引擎只依赖**一层底层 EVM IR 规范化**和**一个统一残差算子上的三类纯数学检验**：

1. **底层 IR 规范化（`loom-spec-ir`）**：把 EVM 的哈希存储、打包位掩码和 256/512 位整除还原成干净的代数原语；
2. **统一闭算子残差**：
   $$\mathcal{R}(V;\, \Phi_1, \Phi_2) \;:=\; V \circ \Phi_1 - V \circ \Phi_2 \;\in\; \mathbb{Q}(\mathcal{T}_{\text{canon}})[\vec{\varepsilon}]$$
3. **三类纯代数检验**：
   - **转移稳定性**（守恒 $= 0$ 与单调 $\ge 0$，含别名对角分裂、打包位越界、代理碰撞、状态重入）；
   - **外部切面一致性**（中态与终态差 $\Omega_v(W_{\text{mid}}) - \Omega_v(W_{\text{post}}) = 0$）；
   - **有理极点敏感度**（$V = P/Q$ 在分母 $Q \to 0^+$ 边界处的无界局部放大）。

---

## 2. 底层 IR 规范化（`loom-spec-ir`）

### 2.1 保键存储纤维与打包位切片

由于 `loom-evm` 内部 `SlotFamily::Hashed` 会擦除映射键表达式，`loom-spec-ir` 直接在 `loom-evm` 公开的 `Term` AST 上做保键剥离：

- **标量与打包位切片**：根据 `TNum` 与掩码/移位将标量槽 $s$ 切分为互斥位段 $(s, [\ell, h])$（如打包储备槽），并对每条 `SSTORE(s, expr)` 检验各段写值互不越界（`(payload_i & mask_j) == 0`），越界直接发射 `packed_slot_bleed` 障碍。
- **保键映射纤维**：递归剥离 `Term::Mapping`、Solidity `Keccak(Concat([k, base]))`、Vyper `Keccak(Concat([base, k]))`、动态数组 `Add(Keccak(Const(r)), Mul(idx, stride) + off)` 及 ERC-7201 常量哈希根 `Const(H)`，完整保留键向量 $\vec{k} = (k_1, \dots, k_d)$，并定义全局聚合 $\Sigma\mu := \sum_{\vec{k}} \mu[\vec{k}]$ 与局部前推 $(\Sigma_{>j}\mu)[k_1,\dots,k_j]$。
- **代理 / Diamond / 参数化库合并**：
  - 对解析的 `DELEGATECALL` 目标做槽空间合并 $\mathcal{F}(P \triangleright I) = \mathcal{F}(P) \sqcup_{\text{slot}} \mathcal{F}(I)$；
  - 在 Diamond 多 Facet $P \triangleright \{F_1, \dots, F_k\}$ 中，自动标记任意重叠 `(SlotRoot, bit_slice)` 上的权威/数据角色冲突、位切片划分不一致或 `SlotRoot` 形态冲突；
  - 对参数化槽外部库代入调用方 `call_arg`，无法解析的动态 `DELEGATECALL` 严格 fail-closed 记入 `assumptions_ledger` 并输出 `unresolved_delegatecall` 障碍。

### 2.2 整除与 512 位 `mulDiv` 的分数缺陷提升

把 EVM 整除提升为**有理商减有界分数缺陷**：

$$q_i = \frac{N_i}{D_i} - \varepsilon_i, \qquad \varepsilon_{\text{Floor}} \in [0, 1),\quad \varepsilon_{\text{Ceil}} \in (-1, 0],\quad \varepsilon_{\text{Nearest}} \in \left[-\tfrac{1}{2}, \tfrac{1}{2}\right]$$

对于 EVM 生态广泛使用的 512 位 `FullMath.mulDiv(x, y, d)`（OZ / Solady / UniV3 / PRBMath），`muldiv512.rs`（~150 LOC）同时验证 `prod1 == 0` 与 `prod1 != 0` 两条路径的精确 `.lep` DAG 结构：
1. CRT 512 位乘积：`prod0 = mul(x, y)`、`mm = mulmod(x, y, 2^256 - 1)`、`prod1 = sub(sub(mm, prod0), lt(mm, prod0))`；
2. 支配守卫 `d > prod1`（等价于精确无溢出条件 $xy < 2^{256} d$）；
3. 余数消除 `rem = mulmod(x, y, d)` 与 2-因子提取 `twos = d & (-d)`；
4. 至少 6 步 Newton-Raphson Hensel 模逆迭代 `inv *= 2 - d' * inv`（自种子 `(3*d')^2` 精确提升 $4 \to 8 \to 16 \to 32 \to 64 \to 128 \to 256$ 位）；
5. 可选带无溢出守卫的 `Ceil` 尾项 `+ (mulmod(x, y, d) > 0)`。

精确匹配后将双路径统一提升为 $\frac{xy}{d} - \varepsilon_\rho$，并在证书中记录 DAG 摘要 `certified_axioms: ["muldiv512_hensel_v1"]`；任何未匹配的自定义 512 位例程**严格 fail-closed 到 `OBSTRUCTED`**。

---

## 3. 三类纯代数检验（`loom-spec-prover`）

### 3.1 转移稳定性：别名分裂 + 4 趟多项式 RREF + $2^k$ 超立方体定理

#### A. 线性守恒与多项式时间障碍发现（$O(|\Sigma| \cdot |\mathcal{F}|^3)$）
- 对每个正常退出分支 $b$，若同一映射纤维写入多个键 $\vec{k}_1, \dots, \vec{k}_w$，按 $\vec{k}_i = \vec{k}_j$ 与 $\vec{k}_i \ne \vec{k}_j$ 划分**别名层**，并在各层上重新求值 McCarthy `StorageChain`。
- 经 `DstClosure` 同余规范化后，把分支增量 $\Delta_b(f)$ 分解到自由 $\mathbb{Z}$-模上，构建增量矩阵 $M$。
- 运行至多 $|\Sigma| + 3$ 趟小规模有理数 RREF（完全避免指数级子集枚举，典型合约耗时 $< 5\text{ ms}$）：
  1. **Pass 1（全局核）**：$\mathcal{K}_{\text{exact}} = \ker(M_{\text{all}})$ → 普遍成立的守恒律（`PROVED_CONSECUTION`）；
  2. **Pass 2（非对角核）**：$\mathcal{K}_{\text{off}} \setminus \mathcal{K}_{\text{exact}}$ → 瞬间捕获自转账（$k_1 = k_2$）类别名对角线缺陷；
  3. **Pass 3（无权限核）**：排除 `Caller == SLOAD(admin)` 支配分支后的核 $\mathcal{K}_{\text{unpriv}}$ → 条件守恒律；
  4. **Pass 4（逐入口留一核）**：对每个入口 $e \in \Sigma$ 计算 $\mathcal{K}_{-e} = \ker(M_{\mathcal{B}_{\text{unpriv}} \setminus \mathcal{B}(e)})$，其中非平凡耦合向量（$|\text{supp}(w)| \ge 2$ 且在余下分支上共变秩 $\ge 1$）直接钉死单入口账本破坏障碍。

#### B. 归纳聚合有界引理（Base-Case 诚实性）
若 $V_w = \Sigma\mu - S = 0$ 在初始态 $W_0$ 成立且 $S(W_0) < 2^{256}$，所有分支在逐槽无下溢守卫下保持 $\Delta_b(\Sigma\mu) = \Delta_b(S)$，且所有 $\Delta_b(S) > 0$ 分支均有标量 $S$ 的支配无溢出守卫，则归纳可得对所有 $n \ge 0$ 均有 $\Sigma\mu(W_n) = S(W_n) < 2^{256}$。

#### C. 非线性链式除法：$2^k$ 多重线性超立方体极值定理
对包含 $k$ 个分数缺陷 $\varepsilon_1, \dots, \varepsilon_k$ 的有理/乘积可观测量（如比率 $A/S$、恒定乘积 $xy$、带手续费或指数缩放的链式除法），清分母得到多项式 $P_b(\varepsilon_1, \dots, \varepsilon_k)$。
当 $P_b$ 关于 $\vec{\varepsilon}$ 多重线性且 $k \le 4$ 时：
$$\min_{\vec{\varepsilon} \in \prod [\ell_i, u_i]} P_b(\vec{\varepsilon}) \;=\; \min_{\vec{v} \in \prod \{\ell_i, u_i\}} P_b(\vec{v})$$
- 全部 $2^k \le 16$ 个角点在支配守卫（$D_i > 0$ 与无回绕）下均 $\ge 0$ → **直接证毕单调性**（开区间边界如 $\varepsilon_{\text{Floor}} \in [0, 1 - 1/D]$ 在闭角点 $v = 1$ 上校验对 `PROVED_*` 严格可靠）；
- 若存在角点 $< 0$ → 发出精确 **`OBSTRUCTED`** 障碍与约束（如 $D_i \nmid N_i$、$0 < N_i < D_i$）交给 `loom-fuzz` 验真升级为 `DISPROVED`（**严禁把仅在闭边界 $v=1$ 为负的情况直接标为未验真的 `DISPROVED`**）；
- 非多重线性或 $k > 4$ 时使用保守区间包围（可靠地用于 `PROVED_*`，不定则 fail-closed 至 `OBSTRUCTED`）。

#### D. 状态跨函数重入复合
对满足 `reentrant_feasible(e, c, g)` 的任意写状态入口 $g$，直接求值 3 阶段复合残差 $\mathcal{R}(V;\, \Phi_{e,c}^{\text{post}} \circ \Phi_g \circ \Phi_{e,c}^{\text{pre}},\, \mathrm{id})$。

### 3.2 外部切面一致性（中态残差）

在外部调用点 $(e, c)$，定义**回调后撕裂残差**（而非相对调用前的差，从而在所有 CEI 安全函数上恒为 $0$）：
$$\mathcal{R}_{e,c}^{\text{torn}}(\Omega_v) \;:=\; \mathcal{R}(\Omega_v;\, \Phi_{e,c}^{\text{pre}}, \Phi_e) \;=\; \Omega_v(W_{\text{mid}}) - \Omega_v(W_{\text{post}})$$

精确遵循 EVM 调用中态扣款语义：
- `CALL(to, value = a)` 入口即扣除原生 ETH：$\text{BALANCE}_{\text{mid}}(\text{this}) = \text{BALANCE}_{\text{pre}}(\text{this}) - a$；
- 外部代币回调（ERC777 / ERC721 等）显式建模扣款前 $W_{\text{mid}}^{\text{pre-debit}}$ 与扣款后 $W_{\text{mid}}^{\text{post-debit}}$ 双切面；
- 当 $\mathcal{R}_{e,c}^{\text{torn}} \equiv 0$ 时，从代数上秒杀结构性误报；当 $\mathcal{R}_{e,c}^{\text{torn}} \ne 0$ 时，带符号代入消费合约 $B$ 的支配守卫，直接计算放松量并输出 3 阶段回调目标 `(e^pre -> B.entry -> e^post)`。

### 3.3 有理极点敏感度（通用边界奇异性）

对任意自动归纳或给定的有理可观测量 $V = P / Q$，定义**非耦合扰动集** $\mathcal{U}(P, Q)$ 为全部能让 $\Delta P > 0$ 且 $\Delta Q \equiv 0$ 的无权限通道：
1. 外部余额通道：$P$ 依赖 `STATICCALL(token, balanceOf(this))` 或 `BALANCE(this)`；
2. 内部无权限分支通道：存在不受管理员守卫支配的 `.lep` 分支 $b$ 使 $\Delta_b(P) > 0 \wedge \Delta_b(Q) \equiv 0$。

检验极点边界（$Q = 0$ 之后的最小可达正值 $Q_{\min}$）：
- 若 $\mathcal{U}(P, Q) = \emptyset$ → 在管理员诚实假设下**证明极点扰动免疫**；
- 若 $\mathcal{U}(P, Q) \ne \emptyset$ 且 `ReducedProduct` 得出 $Q_{\min} = 1$（局部放大率 $|\partial V / \partial P| = 1/Q_{\min} = 1$）→ 发射精确的 3 步奇点障碍 `[init(1), u ∈ U(P, Q), target(d)]`；
- 若 $Q_{\min} > 1$ → 证明扰动放大率有上界 $1 / Q_{\min}$；若 $Q_{\min}$ 涉及 `ReducedProduct` 无法给下界的非线性函数（如 `sqrt`），**严格 fail-closed 至 `OBSTRUCTED`**。

---

## 4. 四值判决格、微小 TCB 证书与系统契约

### 4.1 四值诚实判决格

1. **`PROVED_INVARIANT`**：全部运行时分支归纳步证毕 **且** 通过 `--creation-code`（初始 `StorageChain::Zero`）或固定链上快照 `--rpc --block` 证毕基础步 $I(W_0)$；
2. **`PROVED_CONSECUTION`**：无条件证毕归纳步 $\forall W, b:\; I(W) \Rightarrow I(F_b(W))$，证书显式标记 `base_case_status: "open_obligation"`；
3. **`DISPROVED`**：障碍经 `loom-fuzz` 证伪并产出确定性 `loom-fuzz-poc@2` + `forge test` 绿灯；
4. **`OBSTRUCTED`**：fail-closed 停机并输出精确 `loom-spec-target@1`（含类型化原因：`aliasing_diagonal | rounding_polarity | pole_singularity | midstate_residual | packed_slot_bleed | proxy_collision | unresolved_delegatecall | transcendental_curve | widened_guard`）。`loom-fuzz` 超时**永不**升级为 `PROVED_*`。

### 4.2 双层 TCB 与免搜索证书（`loom-spec-cert@1`）

`loom-spec-prover` 将每条证毕义务编译为**免搜索显式见证**：
- 守恒见证：有理权向量 $w$、各分支 `BigInt` 精确残差恒等式、显式等式/无回绕 `GuardId` 代入链；
- 分数缺陷见证：清分母多项式 $P_b(\vec{\varepsilon})$、全部 $2^k$ 角点符号表、`RoundingDir`、`D > 0` 守卫与 `muldiv512_hensel_v1` 摘要；
- 重入免疫见证：$\mathcal{R}_{e,c}^{\text{torn}} \equiv 0$ 恒等式，或 1 步锁矛盾见证 `(lock_write_node, lock_val, view_guard_id, tnum_or_range_meet)`。

独立校验器 **`loom-spec-checker`（~700 LOC 纯 Rust）** 仅链接 `loom-evm` 的只读 `.lep` 编解码器与 `tnum` 原语（**零搜索、零 SMT、零 `revm`、零 `ReducedProduct` 不动点**），毫秒级校验字节码 Keccak 绑定、`GuardId` 支配性与 `BigInt` 恒等式。证书内显式声明 `tcb_scope`、`loom_evm::reason::Completeness` 与 `assumptions_ledger`。

### 4.3 障碍交接契约（`loom-spec-target@1` → `loom-fuzz`）

任何未证通义务直接输出供 `loom-fuzz` DETM+OMNS 消费的手术刀坐标：
- `property`：性质类型、名称与形式化表达式；
- `obstruction.kind`：障碍类别；
- `violating_chain_skeleton`：`[(contract, selector, branch_id, phase: pre|post|full)]` 直接初始化 DETM 算子骨架与回调插入点；
- `obstruction_guards` / `prestate_constraints`：序列化 `.lep` 守卫直接实例化 DETM 缺陷能量场 $\Delta_{\mathcal{G}}$；
- `watched_slots`：最小 `SlotRoot` 集合，把 OMNS 编码器聚焦到相关槽位；
- `violation_objective`：逻辑违背谓词或经济净值目标 $\Delta V_{\text{net}} > 0$。

### 4.4 对 `loom-evm` 的最小公共 API 增量

只需在 `loom_evm::lq::model::Store` 上新增 **3 个只读 `pub` 访问器**（零内部重构）：
1. `Store::dominating_guards(func, node) -> (Vec<GuardId>, Completeness)`
2. `Store::callback_world(func, call_node) -> CallbackWorldView`
3. `Store::cross_links() -> CrossLinksView`

---

## 5. `v0.1` / `v0.2` 演进节奏

- **`v0.1` MVP**（3 crate、~3,000–3,500 LOC 纯 Rust，仅 `prove` 与 `verify` 两个命令，零 DSL）：跑通零规范 COR-FDA 证明器、微小 TCB 校验器与 `loom-fuzz` 障碍联动，在 DeFiHackLabs 与真实主网合约上完成基准实证；
- **`v0.2`**：复用同一残差算子上线 `loom-spec diff V1.lep V2.lep`（升级等价证明）与可选轻量声明式 `.lspec`。

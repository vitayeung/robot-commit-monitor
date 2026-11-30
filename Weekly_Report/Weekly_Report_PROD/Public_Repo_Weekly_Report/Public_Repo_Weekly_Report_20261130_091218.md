# 具身智能周报 (2026年11月30日 09:12:18)

- 统计窗口: 2026-11-23 09:12:05 +0800 至 2026-11-30 09:12:18 +0800（左闭右开）

## 行业风向总览

本周具身智能行业风向呈现“仿真内核深化、训练栈扩张”双主线。技术焦点上，MuJoCo 引擎围绕碰撞管线（宽相基数排序、OBB/BVH 中相、凸网格热启动）与求解器内环（primal Newton/CG 代价、稀疏 J'*D*J 组装、椭圆锥稠密 Newton）成体系提速，并加码柔性体滞后库仑摩擦与移动/mocap 体被动接触；Warp 侧 FEM 能量绑定场微分打通“可微物理仿真”，配套四面体积分规则扩充与修复；IsaacLab 落地 MDP2 Part 2 实验性任务层，OVRTX 渲染拆分收敛为最小 workaround；mjlab 新增 NCCD 接触上限配置，延续仿真配置粒度细化。合成数据方面，本周无直接合成数据管线提交，但鱼眼相机与畸变系数、facetexcoord 面级 UV 等渲染/相机模型增强，实质提升视觉感知 sim-to-real 对齐与资产互操作能力，为合成数据生成质量打底。产品经理需关注：一是 MuJoCo 破坏性变更（移除 solmix、MJCF 格式演进）需同步迁移；二是 RLinf 模型族（Qwen3.5）、训练范式（SuperMimic）、仿真器（DexJoCo）与 agent 长时序 session server 快速堆叠，但性能投入缺席、配置碎片化与分布式数值正确性仍是薄弱环节，建议将权重同步、新仿真器纳入统一回归门禁与资源基线；三是 IsaacLab MDP2 实验性模块需明确稳定性等级，避免误用于生产。

---

## 各仓库详细分析

### [mujocolab/mjlab] 具身智能周报

#### 📊 提交分析
- 本周总提交: 2 条
- 高价值提交（≥6分）: 1 条
- 代码更新规模: +36 / -4 行
- 主要贡献者: Kevin Zakka, Pedro Morais

## 🧭 趋势点评
本周唯一的高价值提交 d872bfd 新增 `SimulationCfg.nccdmax` 接触参数配置项，属于“仿真配置粒度持续细化”这一长期主线的自然延续：从 6 月的 MeshCfg、7 月的 GeomCfg 与光照随机化、8 月的 texid 随机化，到 10 月的 GridPatternCfg.offset，项目始终在把 Warp 求解器与渲染器的可调参数逐项暴露到配置层。该提交同时补齐了 changelog 与测试，符合基线中“新功能稳定输出、以仿真正确性与易用性为主线”的节奏，也未偏离“性能优化投入偏低（仅约 2.5%）”的现状——它提升的是接触建模的可控性而非吞吐性能。值得注意的是，本周高价值提交仅 1 条，与 11 月峰值 39 条的密集迭代期相比明显回落，可能处于版本发布后的收敛阶段。

## 🔍 关键更新解析

### 🚀 新功能/特性
6/10-Add SimulationCfg.nccdmax (#1374)（d872bfd）
  - 评分：6/10
  - 一句话总结：在仿真配置中新增 `nccdmax` 字段，用于控制 Warp 求解器的 NCCD 最大接触数上限。
  - 链接：https://github.com/mujocolab/mjlab/commit/d872bfd2b048da657345c07669172fa284b38abf
  - 变更规模：+29 -0
  - 提交者：Pedro Morais
  - 解决的问题：此前 NCCD 最大接触数无法通过配置调整，接触丰富的场景（如灵巧手操作、多接触地形）只能依赖默认上限，易出现接触数不足或资源浪费，用户缺乏调节手段。
  - 产品启示：与 11 月新增的触觉传感器、Sharpa Wave 手形成配套能力——接触丰富任务需要更精细的接触预算控制，该配置项使高接触密度场景可调可测；同时配套 changelog 与 `tests/test_sim.py` 测试，延续了项目“配置项扩展必带文档与测试”的工程习惯，建议后续将此类求解器参数纳入统一的兼容性矩阵与性能基准，以缓解配置项膨胀带来的维护负担。

### ⚡️ 性能/架构优化
- 本周无对应提交。

### 🐛 Bug修复 / 其他
- 本周无对应提交。

---

### [google-deepmind/mujoco] 具身智能周报

#### 📊 提交分析
- 本周总提交: 124 条
- 高价值提交（≥6分）: 17 条
- 代码更新规模: +50637 / -17315 行
- 主要贡献者: Yuval Tassa, Google DeepMind, Alessio Quaglino

## 🧭 趋势点评
本周更新高度延续了仓库基线中“2026-10 至 2026-11 引擎内核冲刺”的主线：碰撞检测管线（宽相排序、包围盒与投影帧构建、OBB/BVH 中相、凸网格热启动）与求解器数值内核（椭圆锥稠密 Newton、primal Newton/CG 代价、稀疏 J'*D*J 组装、约束正则对角度量）被成体系地提速，且几乎每条性能提交都同步更新了对应单元测试，符合基线所述“基准驱动、测试伴随”的优化范式。同时，本周在柔性体方向明显加码——滞后库仑摩擦、被动 flex 接触支持移动/mocap 体、胶囊与 2D flex 三角形碰撞修复，以及 Warp 侧被动接触改用直接 Cholesky，说明 flex 正从“能力补齐”走向“性能与鲁棒性并重”，与基线预测的“柔性体被动力与接触路径持续优化”一致。此外，`facetexcoord`、鱼眼相机与畸变系数、移除 `solmix` 等 MJCF/API 变更延续了基线中“模型格式演进伴随破坏性变更”的节奏，下游需同步迁移。整体看，本周是基线所述“性能提交高度集中于碰撞与求解路径”的典型切片，未偏离长期趋势，但在 GPU（Warp）与柔性体接触两条支线上略有前置加速。

## 🔍 关键更新解析

### 🚀 新功能/特性
8/10-Add lagged Coulomb friction to passive and IPC flex contact.（15c2f11）
  - 评分：8/10
  - 一句话总结：为被动与 IPC flex 接触引入滞后库仑摩擦模型，提升柔性体接触摩擦的真实性与稳定性。
  - 链接：https://github.com/google-deepmind/mujoco/commit/15c2f1183af0c18c9bc65eb9c295654197987b6e
  - 变更规模：+1386 -262
  - 提交者：Alessio Quaglino
  - 解决的问题：原有 flex 接触摩擦模型在滑动/粘滞切换时缺乏滞后行为，易产生抖动或非物理滑移。
  - 产品启示：显著增强软体/布料仿真可信度，适合抓取、穿戴、软体操作等对摩擦敏感的任务；需关注新参数对既有模型行为的改变。

7/10-Support moving and mocap bodies in passive flex contact.（7b7fc90）
  - 评分：7/10
  - 一句话总结：被动 flex 接触现在支持移动体与 mocap 体，扩展了柔性体与外部驱动体的交互场景。
  - 链接：https://github.com/google-deepmind/mujoco/commit/7b7fc90c636d286931a9289165e7bd44bb3e7cfa
  - 变更规模：+690 -110
  - 提交者：Alessio Quaglino
  - 解决的问题：此前被动 flex 接触无法正确处理移动体与 mocap 体，限制了柔性体在动捕驱动、移动刚体交互等场景的可用性。
  - 产品启示：可直接支撑柔性体与动捕/移动刚体耦合的仿真需求（如穿戴、抓取、软体操作），需同步更新 XML 参考与 deformables 技能文档。

7/10-Add fisheye camera projection and lens distortion coefficients to MJCF, mjSpec and mjModel.（d0def6e）
  - 评分：7/10
  - 一句话总结：MJCF、mjSpec 与 mjModel 新增鱼眼相机投影与镜头畸变系数支持。
  - 链接：https://github.com/google-deepmind/mujoco/commit/d0def6e644614609040a9c6f96e89b6f8f86fe39
  - 变更规模：+417 -34
  - 提交者：Sam Haves
  - 解决的问题：默认针孔相机无法建模广角/鱼眼镜头畸变，限制了视觉仿真与真实相机标定的对齐。
  - 产品启示：对具身智能的视觉感知训练（广角机器人相机、畸变标定）价值明显，可缩小 sim-to-real 的相机模型差距。

6/10-Add `facetexcoord` attribute to MJCF `<mesh>` and emit it on XML save（50c5900）
  - 评分：6/10
  - 一句话总结：MJCF `<mesh>` 新增 `facetexcoord` 属性，并在 XML 保存时正确回写。
  - 链接：https://github.com/google-deepmind/mujoco/commit/50c5900d765780df530636b94a89057ca7ba032d
  - 变更规模：+255 -8
  - 提交者：Yuval Tassa
  - 解决的问题：网格面级纹理坐标无法在 MJCF 中表达与持久化，导致纹理映射在保存/加载后丢失。
  - 产品启示：提升模型资产互操作与渲染保真度，对依赖面级 UV 的渲染与导出流程（Unity/USD 等）有直接价值。

### ⚡️ 性能/架构优化
8/10-Speed up oriented bounding box tests and BVH midphase traversal.（27ebada）
  - 评分：8/10
  - 一句话总结：加速 OBB 相交测试与 BVH 中相遍历，直接压缩窄相前的候选筛选开销。
  - 链接：https://github.com/google-deepmind/mujoco/commit/27ebadaaab56486ba1ab52caed9610915b708bdf
  - 变更规模：+736 -181
  - 提交者：Yuval Tassa
  - 解决的问题：OBB 测试与 BVH 中相遍历是碰撞管线的热点，候选对筛选成本高。
  - 产品启示：对大规模场景/多接触仿真收益直接，且伴随 `engine_collision_driver_test.cc` 更新，回归防护到位。

8/10-Speed up broad-phase sorting with radix sorts.（2787bae）
  - 评分：8/10
  - 一句话总结：用基数排序替代宽相排序，显著降低候选对排序的复杂度常数。
  - 链接：https://github.com/google-deepmind/mujoco/commit/2787bae711253c2f04c1aceb50ef171a91406bc8
  - 变更规模：+640 -11
  - 提交者：Yuval Tassa
  - 解决的问题：通用比较排序在宽相大规模候选对上的 O(N log N) 成本成为瓶颈。
  - 产品启示：基数排序对整数键场景收益稳定，是宽相重构的关键一环；需注意键范围与内存占用。

8/10-Speed up primal Newton/CG cost evaluation for friction loss and elliptic cones.（9995525）
  - 评分：8/10
  - 一句话总结：加速摩擦损失与椭圆锥的 primal Newton/CG 代价评估，是求解器内环热点优化。
  - 链接：https://github.com/google-deepmind/mujoco/commit/999552546aa44a2b63c510e5b9827ed1d6d48cf0
  - 变更规模：+894 -323
  - 提交者：Yuval Tassa
  - 解决的问题：primal Newton/CG 的代价函数评估在每次迭代中重复调用，是求解器主要开销之一。
  - 产品启示：内环优化对整体求解时间放大效应强，是本周求解器侧最高价值改动之一；需重点回归数值精度。

8/10-Speed up sparse J'*D*J assembly.（fa6c9fb）
  - 评分：8/10
  - 一句话总结：加速稀疏 J'*D*J 组装，直接压缩约束求解前的矩阵装配成本。
  - 链接：https://github.com/google-deepmind/mujoco/commit/fa6c9fb48a9057467a901489f4464cce896d9b58
  - 变更规模：+439 -46
  - 提交者：Yuval Tassa
  - 解决的问题：稀疏 J'*D*J 组装是约束求解的关键前置步骤，存在稀疏结构利用不足。
  - 产品启示：与基线中 `mju_sqrMatTD_impl` 统一优化一脉相承，对稀疏约束系统（大型机器人、多接触）收益显著。

7/10-Speed up convex mesh support on warm starts.（6e384ac）
  - 评分：7/10
  - 一句话总结：优化凸网格支撑函数的热启动路径，降低 GJK/EPA 迭代初期的计算量。
  - 链接：https://github.com/google-deepmind/mujoco/commit/6e384ace061aceb88bc126dd306257c6e1bee6c2
  - 变更规模：+98 -10
  - 提交者：Yuval Tassa
  - 解决的问题：凸网格支撑函数在热启动时重复计算，成为凸碰撞路径的固定开销。
  - 产品启示：与基线中 mesh extrema 种子、GJK/EPA 改进形成组合收益，利好高凸网格占比的机器人模型。

7/10-Speed up broad-phase bounding box construction.（d6bcc2a）
  - 评分：7/10
  - 一句话总结：加速宽相包围盒构建，降低每步碰撞检测的前置成本。
  - 链接：https://github.com/google-deepmind/mujoco/commit/d6bcc2a5665076d7d83ad4f5d52a90ca30709a1f
  - 变更规模：+299 -50
  - 提交者：Yuval Tassa
  - 解决的问题：宽相包围盒构建在每仿真步重复执行，是固定开销热点。
  - 产品启示：对高频步进/大规模场景的吞吐提升明显，属“每步必付”成本的直接削减。

7/10-Speed up construction of the broad-phase projection frame.（9742035）
  - 评分：7/10
  - 一句话总结：加速宽相投影帧构建，配合基数排序进一步压缩宽相排序前处理。
  - 链接：https://github.com/google-deepmind/mujoco/commit/97420350821df36a04eeda5b50abeacb5fecd17c
  - 变更规模：+284 -75
  - 提交者：Yuval Tassa
  - 解决的问题：投影帧构建是宽相排序的前置步骤，存在冗余计算。
  - 产品启示：与基数排序、包围盒构建共同构成宽相端到端提速链条，需关注三者叠加后的整体收益验证。

7/10-Speed up dense Newton solves with elliptic cones.（0c51e88）
  - 评分：7/10
  - 一句话总结：加速椭圆锥约束下的稠密 Newton 求解路径。
  - 链接：https://github.com/google-deepmind/mujoco/commit/0c51e881f839c79f3c757562c27476049a3ea3fb
  - 变更规模：+100 -7
  - 提交者：Yuval Tassa
  - 解决的问题：椭圆锥摩擦约束的稠密 Newton 求解存在可消除的冗余计算。
  - 产品启示：直接利好高精度摩擦接触场景；改动小而聚焦，配合 `engine_solver_test.cc` 保障数值正确性。

7/10-Speed up the approximate diagonal metric in constraint regularization.（ec0384c）
  - 评分：7/10
  - 一句话总结：加速约束正则化中的近似对角度量计算，并引入 SIMD 相关优化。
  - 链接：https://github.com/google-deepmind/mujoco/commit/ec0384cfd6d9ae7e51736ea6ab989ec1ccaba1da
  - 变更规模：+297 -28
  - 提交者：Yuval Tassa
  - 解决的问题：约束正则化的对角度量近似在每步约束装配中重复计算。
  - 产品启示：涉及 `engine_simd.h`，说明优化已下沉到 SIMD 层；对多约束场景（人形、多指手）收益可期。

6/10-Remove `solmix` attribute and related arrays.（06d5f05）
  - 评分：6/10
  - 一句话总结：移除 `solmix` 属性及相关数组，属破坏性 API/模型格式精简。
  - 链接：https://github.com/google-deepmind/mujoco/commit/06d5f051c7a1eb39a96753f50970fc3fde677645
  - 变更规模：+62 -365
  - 提交者：Yuval Tassa
  - 解决的问题：清理未使用/冗余的求解器混合配置，减少模型与引擎状态冗余。
  - 产品启示：下游模型与代码需迁移移除 `solmix`；净删除 300+ 行有助于降低维护面，但需在 changelog 中明确迁移指引。

6/10-Use direct Cholesky for Newton smooth solve under passive contact in MuJoCo Warp.（632aca2）
  - 评分：6/10
  - 一句话总结：MuJoCo Warp 在被动接触下改用直接 Cholesky 求解 Newton 平滑项。
  - 链接：https://github.com/google-deepmind/mujoco/commit/632aca226868f2921755ef161e1349818e3d4a8b
  - 变更规模：+383 -139
  - 提交者：Alessio Quaglino
  - 解决的问题：Warp 侧被动接触的 Newton 平滑求解此前未利用直接 Cholesky 的高效路径。
  - 产品启示：体现 CPU 引擎优化经验向 GPU/Warp 迁移的趋势，利好大规模并行 RL 训练；需关注 GPU 确定性与数值一致性。

### 🐛 Bug修复 / 其他
6/10-Fix capsule collision against 2D flex triangles.（630212f）
  - 评分：6/10
  - 一句话总结：修复胶囊体与 2D flex 三角形的碰撞检测，并同步修正 MJX/Warp 侧实现。
  - 链接：https://github.com/google-deepmind/mujoco/commit/630212fbb6da5e6865892213633f53ded6c44b5b
  - 变更规模：+1036 -232
  - 提交者：Yilong Wang
  - 解决的问题：胶囊与 2D flex 三角形碰撞存在错误，影响软体/布料与胶囊形体的交互正确性。
  - 产品启示：CPU 与 Warp 双侧同步修复，说明跨后端一致性治理在推进；对软体抓取、布料交互类任务正确性关键。

6/10-Fix missed broad-phase pairs for exactly touching zero-margin geoms.（2983c28）
  - 评分：6/10
  - 一句话总结：修复零 margin 几何体恰好接触时宽相漏检碰撞对的问题。
  - 链接：https://github.com/google-deepmind/mujoco/commit/2983c28ee097f5fbb4c87e500c947e44711f9f82
  - 变更规模：+61 -0
  - 提交者：Yuval Tassa
  - 解决的问题：零 margin 且恰好接触的几何体在宽相被漏检，导致接触丢失与非物理穿透。
  - 产品启示：属边界条件正确性修复，对精密装配、接触起始判定等场景重要；与本周宽相提速改动同文件，需注意交互回归。

---

### [isaac-sim/IsaacLab] 具身智能周报

#### 📊 提交分析
- 本周总提交: 51 条
- 高价值提交（≥6分）: 2 条
- 代码更新规模: +39189 / -7146 行
- 主要贡献者: Kelly Guo, Fanxing-LI, Mehdi Ataei

## 🧭 趋势点评
本周两项高价值提交延续了仓库“性能优先、后端多元化、CI 工程化”的长期主线，并进一步向纵深推进：一方面，OVRTX 渲染产品拆分从临时方案收敛为最小化 workaround（#9216），呼应了 9 月以来相机与渲染管线系统性降本、以及 OVRTX 运行时快速迭代（0.4→0.4.1→0.5）的演进节奏；另一方面，MDP2 Part 2 以 +5736 行的大规模落地，接续了 10 月以来配置与运行时解耦、观测历史扁平化等任务层能力建设，体现项目正从“重构修复密集期”向“功能交付与架构收敛”过渡。整体看，本周更新未偏离基线趋势，而是把性能治理从单点优化推向渲染路径精简与实验性框架成型的双轨并行。

## 🔍 关键更新解析

### 🚀 新功能/特性
9/10-MDP2 Part 2 (#9120)（940bac7）
  - 评分：9
  - 一句话总结：MDP2 第二阶段大规模落地，新增实验性 MDP2 模块与配套文档，显著扩展任务层抽象能力。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/940bac78713005e2f4b1bae84a445cdc71adbb9a
  - 变更规模：+5736 -538
  - 提交者：Mustafa H
  - 解决的问题：在 MDP2 第一阶段基础上补齐第二阶段能力，将实验性 MDP2 的 API 与使用说明正式纳入文档体系（新增 mdp2.mdp、mdp2 及 experimental-features/mdp2 文档），降低新抽象层的接入与迁移成本。
  - 产品启示：MDP2 分阶段落地意味着任务/MDP 层正从旧接口向新范式迁移，产品侧应提前规划兼容性矩阵与迁移指南；实验性模块独立文档化也提示需在版本发布中明确其稳定性等级，避免用户误用于生产。

### ⚡️ 性能/架构优化
6/10-Reduce the OVRTX render product split to a minimal workaround (#9216)（86cf907）
  - 评分：6
  - 一句话总结：将 OVRTX render product split 从较大开销收敛为最小 workaround，精简渲染拆分开销。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/86cf907ad3e8ca2baae7606a68d2bac442cc1908
  - 变更规模：+618 -710
  - 提交者：Peter Verswyvelen
  - 解决的问题：此前 OVRTX 渲染产品拆分存在额外开销与实现冗余，本次以净删除（-710 行）方式将其压缩为最小 workaround，并同步更新渲染器、相机传感器文档与已知问题说明，减少渲染路径的临时性成本与维护负担。
  - 产品启示：渲染路径的临时方案正在被系统性收敛，说明 OVRTX 后端趋于稳定；但“minimal workaround”定位提示该问题尚未根治，产品侧需关注后续 OVRTX 运行时升级（0.4.1/0.5）是否能彻底移除该 workaround，并在文档中持续披露平台限制。

### 🐛 Bug修复 / 其他
- 本周无对应高价值提交。

---

### [NVIDIA/warp] 具身智能周报

#### 📊 提交分析
- 本周总提交: 31 条
- 高价值提交（≥6分）: 5 条
- 代码更新规模: +17647 / -4407 行
- 主要贡献者: Eric Shi, Christopher Crouzet, Gilles Daviet

## 🧭 趋势点评

本周高价值提交延续了 Warp 仓库“以 FEM/几何数值内核深化为主线、以图捕获与运行时正确性为底座”的长期演进格局，并明显向物理仿真领域模块（FEM 四面体积分、绑定场能量微分）倾斜：8ce077a 与 8ef72d8、1d1ec75 形成“新增积分规则—修复积分族—打通能量微分”的完整链条，说明 FEM 正从可用走向可微、可验证的工程化阶段，这与基线中“稀疏与 FEM 性能工程化”“自动微分体系完善”的预测方向高度一致。同时 ec92735 对 CUDA APIC 图捕获的流隔离修复、1be039c 对 NanoVDB 叶偏移的校验，延续了基线中“图捕获与 APIC 内存管理成为主线”和“底层正确性加固”的趋势，属于对既有基础设施的收敛式修补而非方向偏离。略微偏离之处在于本周未见直接的性能/优化类提交（如 BVH 遍历、共享内存核算、Python 内建开销），性能投入暂时让位于功能扩展与正确性修复，符合版本迭代周期中“功能先行、性能随后”的节奏，但也意味着基线中约 9.2% 的性能提交占比在短期内可能被稀释。

## 🔍 关键更新解析

### 🚀 新功能/特性

9/10-Differentiate FEM energies with bound fields [GH-1813]（8ce077a）
- 评分：9/10
- 一句话总结：为 FEM 能量引入绑定场微分能力，使仿真能量可对绑定场参数求导，打通 FEM 与自动微分的深层集成。
- 链接：https://github.com/NVIDIA/warp/commit/8ce077a268f667d3103f9bfa7ce4fb4dfff0c8b9
- 变更规模：+2612 -14
- 提交者：Gilles Daviet
- 解决的问题：此前 FEM 能量微分无法覆盖绑定场（bound fields），限制了可微仿真在材料参数、绑定约束等场景下的梯度获取，阻碍了基于梯度的优化与学习流程。
- 产品启示：这是 Warp 从“可微几何查询”迈向“可微物理仿真”的关键一步，直接支撑机器人软体仿真、材料参数反演与 RL 训练中的梯度回传；配套设计文档（design/fem-energy-differentiation.md）与 API 文档更新表明该能力已具备对外承诺的稳定性，可作为仿真基础设施的核心卖点。

7/10-Add new tetrahedral quadrature rules [GH-2425]（8ef72d8）
- 评分：7/10
- 一句话总结：新增多种四面体积分规则，扩展 FEM 单元积分的精度与适用阶次选择。
- 链接：https://github.com/NVIDIA/warp/commit/8ef72d82cc74632906d4b311ff066032fde95715
- 变更规模：+1436 -297
- 提交者：Benjamin Pachev
- 解决的问题：原有四面体积分规则覆盖不足，难以在精度与计算成本之间灵活权衡，限制了高阶 FEM 单元与复杂本构模型的数值精度。
- 产品启示：积分规则是 FEM 求解器的数值基石，规则库扩充直接提升仿真精度可控性；同步新增 asv/benchmarks/fem/integrate.py 基准，说明团队在扩展功能的同时保持性能可度量，符合基线中“基准与回归信号体系完善”的方向。

### ⚡️ 性能/架构优化

（本周高价值提交中无明确归类为性能/架构优化的条目。）

### 🐛 Bug修复 / 其他

8/10-Keep work from streams outside a CUDA APIC capture out of saved graphs [GH-2374]（ec92735）
- 评分：8/10
- 一句话总结：将 CUDA APIC 捕获范围之外的流工作排除在保存的图之外，修复跨流工作被错误纳入图捕获的正确性问题。
- 链接：https://github.com/NVIDIA/warp/commit/ec927359f1199dc5e444dacda45499a1096119b8
- 变更规模：+1387 -64
- 提交者：Christopher Crouzet
- 解决的问题：在 CUDA APIC 图捕获期间，捕获范围外其他流上的工作可能被误纳入保存的图，导致图重放时执行非预期操作或产生错误依赖，属于基线中“条件子图与跨流场景仍存在潜在正确性隐患”的具体体现。
- 产品启示：图捕获是 Warp 跨设备可重放执行路径的核心，流隔离修复提升了 APIC 在复杂多流仿真场景下的可靠性；配套设计文档（design/api-capture-and-cpu-graphs.md）与运行时文档更新表明该语义被正式化，有助于下游用户理解捕获边界，但也提示图捕获与 APIC 内存生命周期管理仍是高复杂度、高回归风险区域。

7/10-Validate NanoVDB index leaf offsets [GH-2456]（1be039c）
- 评分：7/10
- 一句话总结：为 NanoVDB 索引叶节点偏移增加校验，防止越界或损坏的叶偏移导致未定义行为。
- 链接：https://github.com/NVIDIA/warp/commit/1be039c87c37670d0f2f83efd1892646ef8b317b
- 变更规模：+507 -230
- 提交者：Eric Shi
- 解决的问题：NanoVDB 索引叶偏移缺乏校验，损坏或异常的体素数据可能引发越界访问与崩溃，影响体积仿真与空间查询的稳健性。
- 产品启示：体积数据是 Warp 几何与仿真栈的重要输入，原生层（volume.cpp/volume.h）校验加固提升了面对真实扫描数据与外部资产时的鲁棒性；改动集中在 C++ 原生层，符合基线中“底层 CUDA/C++ 路径回归风险与测试覆盖压力大”的风险画像，需关注跨平台一致性验证成本。

6/10-Fix tetrahedron quadrature with an explicit family [GH-2459]（1d1ec75）
- 评分：6/10
- 一句话总结：通过显式指定积分族修复四面体积分计算错误，纠正此前规则选择不当导致的数值偏差。
- 链接：https://github.com/NVIDIA/warp/commit/1d1ec7502a9689200fd856320a906c4c0d08d2f8
- 变更规模：+27 -3
- 提交者：Gilles Daviet
- 解决的问题：四面体积分在未显式指定积分族时可能选用错误规则，产生不正确的积分结果，影响 FEM 单元刚度矩阵与内力计算的准确性。
- 产品启示：该修复与 8ef72d8 新增积分规则形成配套，体现 FEM 数值内核在快速扩展期的正确性收敛需求；改动规模小但影响面广（element.py 为公共路径），并补充 test_fem_quadrature.py 测试，说明团队正通过测试治理保障数值正确性，符合基线中“文档与测试治理为保障”的演进格局。

---

### [RLinf/RLinf] 具身智能周报

#### 📊 提交分析
- 本周总提交: 12 条
- 高价值提交（≥6分）: 7 条
- 代码更新规模: +99682 / -60182 行
- 主要贡献者: Andy Lin, 上坂 茅羽耶, Yuchen Yan

## 🧭 趋势点评
本周高价值提交延续了基线中“生态扩张领先、工程治理跟进”的主线，并进一步向多模型族、多训练范式与 agent 长时序能力集中：Qwen3.5 权重同步、SuperMimic 运动模仿、DexJoCo 仿真器与 OpenPI 工作流、可插拔在线 RL/STEAM 路由、agent 轨迹 session server 等大体积新功能提交，正好对应基线预测的“模型与仿真器矩阵扩张”“记忆与长时序能力成为新增长点”方向；同时 Megatron 熵/梯度与温度应用位置的修复，印证了基线所指出的“分布式训练数值正确性仍是薄弱环节”。值得注意的是，本周高价值提交几乎全部为新功能（6/7），性能/架构优化类缺席，这与基线中“性能提交仅约 5%、功能增速远高于性能投入”的结构性失衡判断一致，说明本周在能力堆叠上继续加速，而未同步补强统一基准与回归门禁，长期通信与内存债务风险仍在累积。

## 🔍 关键更新解析

### 🚀 新功能/特性
9/10-feat(qwen): support Qwen3.5 weight synchronization (#1862)（1ddb94f）
  - 评分：9/10
  - 一句话总结：为 Qwen3.5 新增权重同步支持，扩展了仓库可承载的模型族。
  - 链接：https://github.com/RLinf/RLinf/commit/1ddb94fa27ea8447e83f6c11ceb2475ed8cc3c74
  - 变更规模：+5208 -223
  - 提交者：诸葛向文 (Zhu Gexiangwen)
  - 解决的问题：此前权重同步链路未覆盖 Qwen3.5，新模型无法在 RL 训练中完成 actor 与推理端权重对齐。
  - 产品启示：权重同步是 RL 训练正确性的关键路径，模型族扩张必须同步打通同步机制，建议将权重同步纳入统一回归门禁以覆盖后续新模型。

9/10-feat(supermimic): integrate motion imitation training (#1767)（9d1d5b5）
  - 评分：9/10
  - 一句话总结：集成 SuperMimic 运动模仿训练，新增一种训练范式。
  - 链接：https://github.com/RLinf/RLinf/commit/9d1d5b5bf7ce798fe46cbd306814f326b8f6c3e1
  - 变更规模：+13265 -88
  - 提交者：JiaRanwen
  - 解决的问题：仓库此前缺乏运动模仿类训练能力，无法覆盖模仿学习与 RL 之外的动作生成范式。
  - 产品启示：训练范式多元化提升平台通用性，但万行级新增需配套 E2E 与文档，避免成为“可发现、可复现”产品化阶段的盲区。

9/10-feat(dexjoco): add DexJoCo simulator and OpenPI workflows (#1755)（96357ba）
  - 评分：9/10
  - 一句话总结：新增 DexJoCo 仿真器与 OpenPI 工作流，扩展仿真与工作流矩阵。
  - 链接：https://github.com/RLinf/RLinf/commit/96357ba07b7b118ec22122a43e9458659e9fee6f
  - 变更规模：+3243 -11
  - 提交者：matthewmzy
  - 解决的问题：仿真器覆盖不足，缺少 DexJoCo 环境及配套 OpenPI 流程。
  - 产品启示：仿真器矩阵扩张需伴随环境侧渲染与内存开销治理，建议将新仿真器纳入 E2E 与资源占用基线，防止评测成本失控。

8/10-feat(rollout): add a session server for agent trajectories (#1848)（3b98d93）
  - 评分：8/10
  - 一句话总结：为 agent 轨迹新增 session server，支撑长时序轨迹管理。
  - 链接：https://github.com/RLinf/RLinf/commit/3b98d93b0c8be5bb8764935c7e9d04cfa2658d62
  - 变更规模：+11467 -173
  - 提交者：sherlockcooper
  - 解决的问题：agent 多轮轨迹缺乏统一会话管理，长时序训练与回放难以组织。
  - 产品启示：session server 是 agent 长时序能力的基础设施，与基线预测的“记忆与长时序成为新增长点”吻合，应尽早定义其与 replay buffer 的边界与数据一致性契约。

8/10-feat(prefix): add pluggable online RL and STEAM routing (#1671)（d7c4b65）
  - 评分：8/10
  - 一句话总结：新增可插拔的在线 RL 与 STEAM 路由机制。
  - 链接：https://github.com/RLinf/RLinf/commit/d7c4b65602bea8a32d56789e7d46a1e428ec89f5
  - 变更规模：+10941 -521
  - 提交者：上坂 茅羽耶
  - 解决的问题：在线 RL 与 STEAM 流水线此前耦合固定，难以按配置切换与组合。
  - 产品启示：可插拔路由提升范式组合灵活性，但配置面扩大易加剧基线所述“配置碎片化”，需同步完善默认值与文档说明。

### ⚡️ 性能/架构优化
- 本周无符合评分门槛的性能/架构优化类提交，与基线中性能提交占比偏低的结构性特征一致。

### 🐛 Bug修复 / 其他
7/10-fix(megatron): correct response entropy and its gradient (#1929)（b999176）
  - 评分：7/10
  - 一句话总结：修正 Megatron 响应熵及其梯度计算错误。
  - 链接：https://github.com/RLinf/RLinf/commit/b99917680e0df17998bf2e0ba64d3205ae13d4f1
  - 变更规模：+184 -27
  - 提交者：Yuchen Yan
  - 解决的问题：响应熵与梯度计算不正确，影响 RL 目标数值正确性与训练稳定性。
  - 产品启示：数值正确性修复印证基线“分布式正确性仍是薄弱环节”，应补充单元测试与数值对照基准，防止同类问题在多后端复现。

6/10-fix(megatron): apply temperature only on the final pipeline stage (#1928)（b2ad2f7）
  - 评分：6/10
  - 一句话总结：温度仅在最终流水线阶段应用，避免重复施加。
  - 链接：https://github.com/RLinf/RLinf/commit/b2ad2f76b88d0ffc88f1672449405ed1fec26794
  - 变更规模：+45 -3
  - 提交者：Yuchen Yan
  - 解决的问题：温度在流水线各阶段被重复应用，导致采样分布与预期不符。
  - 产品启示：流水线语义边界需明确文档化，此类小改动影响采样正确性，建议在流水线配置层增加断言与测试覆盖。

---


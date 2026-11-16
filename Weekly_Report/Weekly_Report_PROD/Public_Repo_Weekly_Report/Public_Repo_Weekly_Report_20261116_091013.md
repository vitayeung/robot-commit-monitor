# 具身智能周报 (2026年11月16日 09:10:13)

- 统计窗口: 2026-11-09 09:11:08 +0800 至 2026-11-16 09:10:13 +0800（左闭右开）

## 行业风向总览

本周具身智能行业风向呈现三大焦点：**感知模态扩张、仿真内核提速与训练栈一体化**。技术焦点上，mjlab引入触觉传感器与Sharpa Wave灵巧手（+10964行），将感知从视觉/本体感受扩展至触觉；MuJoCo主引擎与MJWarp同步优化Cholesky分解与稀疏预条件器，GPU侧柔性体求解能力显著增强；Warp落地前向模式自动微分（JetSpace）与几何相交谓词，补齐可微仿真与碰撞查询原语；IsaacLab推进ovphysx原生克隆与Newton CPU图捕获，多后端抽象持续收敛。合成数据方面，本周无直接合成数据管线更新，但mjlab关节限位跟随DR、实体朝向使用配置重力等改动强化了域随机化下训练分布的可复现性，RLinf新增BWM世界模型后端为RoboTwin提供合成环境选项，均为合成数据质量与一致性提供底层支撑。产品经理需关注：触觉与灵巧手资产正成为灵巧操作标配，需同步扩充测试矩阵；异步agent runner与openpi短记忆/LIBERO-Mem落地，标志agentic与长时序记忆训练进入工程化阶段；真机机型（ARX X5、lekiwi）与仿真运动控制并行扩张，维护成本与文档同步压力上升；Warp tile_matmul竞态修复提示性能优化密集区仍是正确性风险高发带。

---

## 各仓库详细分析

### [mujocolab/mjlab] 具身智能周报

#### 📊 提交分析
- 本周总提交: 21 条
- 高价值提交（≥6分）: 5 条
- 代码更新规模: +13915 / -1251 行
- 主要贡献者: Kevin Zakka, Miguel Villa Floran, Sai Kishor Kothakota

## 🧭 趋势点评
本周高价值更新延续了仓库“功能扩张 + 生态对齐 + 数值正确性治理”的长期主线，并进一步向多模态感知与训练一致性深化。触觉传感器与 Sharpa Wave 手的引入（+10964 行）延续了 11 月以来感知模态与灵巧操作覆盖的扩张趋势；关节限位跟随 DR、实体朝向使用配置重力两项改动，则延续了 9~11 月域随机化与观测一致性打磨的方向，强化训练分布的可复现性。MuJoCo/MuJoCo Warp 升级至 4.0.1 与基线中“持续绑定上游最新版本”的判断一致，但版本跨度较此前 3.10→3.11 更大，属于对既有节奏的加速而非偏离。传感器缓存失效修复则延续了 7 月 raycast 缓存问题的治理脉络，将修复从单一传感器推广到仿真数据变更的通用场景。整体看，本周在保持功能驱动高活跃的同时，正确性修复占比提升，与基线“性能专项投入有限、正确性修复常态化”的画像吻合。

## 🔍 关键更新解析

### 🚀 新功能/特性
9/10-Add a tactile sensor and the Sharpa Wave hand. (#1322)（51d54fc）
  - 一句话总结：新增触觉传感器与 Sharpa Wave 灵巧手资产，并配套演示脚本与常量定义。
  - 链接：https://github.com/mujocolab/mjlab/commit/51d54fcc029dbf537a4f090413be0ba07d78e9a9
  - 变更规模：+10964 -2
  - 提交者：Kevin Zakka
  - 解决的问题：此前仓库缺乏触觉感知模态与对应灵巧手硬件支持，灵巧操作任务无法覆盖接触力/触觉反馈。
  - 产品启示：感知模态从视觉/本体感受扩展至触觉，配合 asset_zoo 机器人注册机制，为灵巧手操作任务与真实硬件对齐奠定基础；万行级变更也提示需同步扩充测试矩阵与文档。

7/10-Read joint limits from the model so they follow DR. (#1365)（6ab9846）
  - 一句话总结：关节限位改为从模型读取，使其跟随域随机化后的实际限位。
  - 链接：https://github.com/mujocolab/mjlab/commit/6ab9846ea068714678fd0e9f791f898c6b697b20
  - 变更规模：+71 -43
  - 提交者：Kevin Zakka
  - 解决的问题：此前关节限位可能使用静态配置值，DR 修改模型限位后观测/终止判定与实际模型不一致，破坏训练一致性。
  - 产品启示：DR 覆盖面从动力学参数扩展到约束边界，提升训练分布与仿真模型的一致性；但会改变既有基线结果的可比性，需在 changelog 中明确提示。

### ⚡️ 性能/架构优化
- 本周无对应分类的高价值提交。

### 🐛 Bug修复 / 其他
7/10-Upgrade MuJoCo and MuJoCo Warp to 4.0.1 (#1319)（c855b31）
  - 一句话总结：将 MuJoCo 与 MuJoCo Warp 升级至 4.0.1，并同步调整 DR body 相关实现与文档。
  - 链接：https://github.com/mujocolab/mjlab/commit/c855b31638422abf6f10f044534ede0e2cf3ed86
  - 变更规模：+1676 -729
  - 提交者：Kevin Zakka
  - 解决的问题：上游 4.0.1 带来 API 与行为变更，需适配 dr/body.py 等实现并更新随机化文档，避免版本落后导致的兼容与功能缺失。
  - 产品启示：版本跨度较此前 3.10→3.11 明显加大，属生态对齐的加速；大规模改动（+1676/-729）提示需强化回归测试与迁移说明，防范上游破坏性变更传导。

6/10-Use configured gravity for entity orientation (#1325)（91d898c）
  - 一句话总结：实体朝向计算改用配置的重力方向，而非硬编码假设。
  - 链接：https://github.com/mujocolab/mjlab/commit/91d898cdc2e474044eaca569ece975746c887e8e
  - 变更规模：+105 -21
  - 提交者：Miguel Villa Floran
  - 解决的问题：实体朝向（及终止/观测相关逻辑）此前未考虑配置的重力，在非默认重力场景下语义错误。
  - 产品启示：提升非标准重力/域随机化场景下的观测与终止判定正确性，属语义一致性修复；涉及 observations 与 terminations 文档，需同步更新用户指引。

6/10-Invalidate sensor caches whenever the simulation data changes. (#1316)（01f2994）
  - 一句话总结：仿真数据变更时统一失效传感器缓存，修复陈旧读数问题。
  - 链接：https://github.com/mujocolab/mjlab/commit/01f2994bcf1876fb2f36f5ec932ab62e0754e579
  - 变更规模：+93 -42
  - 提交者：Kevin Zakka
  - 解决的问题：此前仅在 sense 后失效 raycast 缓存，仿真数据其他途径变更时缓存仍可能返回陈旧数据，导致传感器读数错误。
  - 产品启示：将缓存失效从单一传感器推广到 manager_based_rl_env 与 scene 层的通用数据变更路径，提升传感器数据正确性；也提示缓存一致性应作为传感器框架的通用契约而非局部补丁。

---

### [google-deepmind/mujoco] 具身智能周报

#### 📊 提交分析
- 本周总提交: 25 条
- 高价值提交（≥6分）: 4 条
- 代码更新规模: +7008 / -1680 行
- 主要贡献者: Michael Moss, Haroon Qureshi, Alessio Quaglino

## 🧭 趋势点评
本周高价值提交延续了仓库“数值内核提速 + 可变形体建模深化 + 生态工具链扩展”的长期主线，并进一步向 MJWarp/MJX 的 GPU 侧线性代数与柔性体能力倾斜：a2db328 将稀疏分块 Cholesky 预条件器引入 MJWarp 并为 1D rod 提供精确快速路径，4df7b82 在主引擎侧消除 mju_cholFactorNumeric 的稠密工作区与批量更新，二者共同印证了基线中“稀疏/稠密 Cholesky 与稀疏 Newton 持续优化”的方向；bcc80d5 以技能文档、基准脚本与 claim tests 的形式把 deformable/flex 建模能力产品化，呼应了柔性体成为主攻方向的判断；65bd33b 修复 hfield 整数溢出则属于基线所警示的“数值与内存安全缺陷仍较密集”的典型代表，说明在高速优化推进的同时，正确性与边界安全仍是必要的对冲投入。

## 🔍 关键更新解析

### 🚀 新功能/特性
9/10-MJWarp: Add sparse 3x3-blocked Cholesky preconditioner and exact fast path for 1D rods.（a2db328）
  - 评分：9/10
  - 一句话总结：为 MJWarp 引入稀疏 3x3 分块 Cholesky 预条件器，并为 1D rod 提供精确快速路径，显著强化 GPU 侧柔性体求解能力。
  - 链接：https://github.com/google-deepmind/mujoco/commit/a2db3285bc700a6fab8ebd76c1708fce8cca87c5
  - 变更规模：+1087 -319
  - 提交者：Alessio Quaglino
  - 解决的问题：MJWarp 在柔性体与杆状结构求解中缺乏高效预条件手段，收敛速度与大规模场景可用性受限。
  - 产品启示：GPU 仿真生态的竞争力正从“能跑”转向“收敛快、规模大”，预条件器与专用快速路径可作为 MJX/MJWarp 面向学习与大规模场景的核心卖点。
7/10-Add MuJoCo deformables modeling skill, benchmarks, and claim tests.（bcc80d5）
  - 评分：7/10
  - 一句话总结：新增可变形体建模技能文档、基准脚本与 claim tests，把 flex/deformable 能力沉淀为可复用、可验证的官方资产。
  - 链接：https://github.com/google-deepmind/mujoco/commit/bcc80d5b09277c0e5728544f127204b9f499e1fb
  - 变更规模：+3690 -22
  - 提交者：Google DeepMind
  - 解决的问题：可变形体建模缺少系统化文档、可复现基准与断言式验证，用户上手与结果可信度不足。
  - 产品启示：以“技能包 + 基准 + claim tests”的形式交付能力，可同时降低新用户门槛并建立性能/正确性回归防线，值得推广到其他建模领域。

### ⚡️ 性能/架构优化
8/10-Eliminate dense workspace and batch updates in mju_cholFactorNumeric.（4df7b82）
  - 评分：8/10
  - 一句话总结：在 mju_cholFactorNumeric 中消除稠密工作区分配与批量更新，降低分解过程的内存开销与冗余计算。
  - 链接：https://github.com/google-deepmind/mujoco/commit/4df7b828db60bfc4740ca41807b19221fb25c977
  - 变更规模：+407 -133
  - 提交者：Alessio Quaglino
  - 解决的问题：数值 Cholesky 分解路径存在稠密 workspace 分配与批量更新带来的内存与性能浪费。
  - 产品启示：线性代数内核的内存布局优化与主引擎稀疏 Cholesky 提速形成合力，直接改善大规模约束与柔性体模型的仿真吞吐，但需配套基准防止回归。

### 🐛 Bug修复 / 其他
6/10-Fix integer overflows with hfields.（65bd33b）
  - 评分：6/10
  - 一句话总结：修复高度场（hfield）相关的整数溢出问题，覆盖引擎 IO、用户模型与 XML 解析路径。
  - 链接：https://github.com/google-deepmind/mujoco/commit/65bd33b525ff95d1fbbcd591899ecd20f5509a04
  - 变更规模：+193 -13
  - 提交者：Kyle Bayes
  - 解决的问题：hfield 在大尺寸或极端参数下可能触发整数溢出，导致数据错误或未定义行为。
  - 产品启示：在性能优化高频推进的背景下，边界数值安全仍需专项投入；此类修复应纳入回归测试与模糊测试覆盖，避免下游用户遭遇静默错误。

---

### [isaac-sim/IsaacLab] 具身智能周报

#### 📊 提交分析
- 本周总提交: 32 条
- 高价值提交（≥6分）: 4 条
- 代码更新规模: +7427 / -4040 行
- 主要贡献者: isaaclab-bot[bot], Ege Sekkin, Antoine RICHARD

## 🧭 趋势点评
本周高价值提交延续了仓库“多后端并行演进 + 3.0 架构重构 + 性能专项”的长期主线，并进一步向纵深推进：ovphysx 共享 stage 绑定与原生克隆、Newton CPU 图捕获分别从渲染/物理后端侧强化了可插拔后端能力，Warp id/mask 选择统一辅助重构则呼应了 9 月以来 core 子包与选择逻辑的集中清理，Asimov-1 人形资产与速度任务则延续了 7-9 月新功能集中爆发期的资产生态扩充节奏。整体未偏离基线趋势，反而在“后端抽象收敛”与“资产/任务标准化”两个方向上更趋明确，重构与性能优化并重的特征依旧显著。

## 🔍 关键更新解析

### 🚀 新功能/特性
8/10-attach ovphysx to shared stage first and use ovphysx native cloning (#9004)（47af01e）
  - 评分：8/10
  - 一句话总结：将 ovphysx 优先绑定到共享 stage，并改用 ovphysx 原生克隆路径。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/47af01eff32613d13518042c9b0fc2db88233104
  - 变更规模：+774 -102
  - 提交者：Richard Schmitt
  - 解决的问题：此前 OV 克隆与 stage 所有权路径不统一，共享 stage 绑定与克隆语义存在割裂，影响多后端下克隆行为的一致性与正确性。
  - 产品启示：共享 stage 绑定与原生克隆的落地，意味着 ovphysx 后端在克隆语义上进一步对齐原生能力，为后续多后端可插拔与克隆性能/正确性统一奠定基础，下游需关注克隆路径行为变化带来的兼容性影响。

7/10-Add Asimov-1 humanoid asset and velocity task (#7071)（de92598）
  - 评分：7/10
  - 一句话总结：新增 Asimov-1 人形机器人资产配置及其速度跟踪任务。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/de92598dfe4d8548cf52e62d17f744a7f786e7b5
  - 变更规模：+1431 -0
  - 提交者：Ishneet Sukhvinder Singh
  - 解决的问题：人形资产与速度任务库覆盖不足，缺少 Asimov-1 这一人形平台的标准化资产与任务入口。
  - 产品启示：人形资产与速度任务的补充扩充了 RL 训练任务谱系，配合资产注册与导出结构（`__init__.pyi`、robots 模块）标准化，有利于下游直接复用与基准对比，延续了任务/资产库“新增与清理并行”的演进方向。

6/10-Capture the Newton physics step on CPU with Warp graph capture (#8959)（5571528）
  - 评分：6/10
  - 一句话总结：为 Newton 物理步进引入基于 Warp 图捕获的 CPU 图捕获能力。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/5571528743968e20f4a50b07d19a060fc3ee2390
  - 变更规模：+83 -26
  - 提交者：Antoine RICHARD
  - 解决的问题：Newton 后端物理步进缺少 CPU 侧图捕获支持，Kamino/MPM 等求解器在步进开销与图捕获一致性上存在优化空间。
  - 产品启示：CPU 图捕获补齐了 Newton 后端在 CUDA graph 之外的图捕获路径，与 10 月 CUDA graph 显存预留、Warp 内存操作统一等优化形成呼应，表明 Newton 后端的图捕获与性能调优正从 GPU 侧扩展到 CPU 侧，提升异构部署下的步进效率。

### ⚡️ 性能/架构优化
6/10-[Warp] Part 1a/8: Resolve id and mask selections through shared helpers (#8821)（3e5ceeb）
  - 评分：6/10
  - 一句话总结：通过共享辅助函数统一解析 id 与 mask 选择逻辑，作为 Warp 系列重构的第 1a/8 步。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/3e5ceeb2ecca928b6bcb4ece667e1765e85722d4
  - 变更规模：+772 -954
  - 提交者：hujc
  - 解决的问题：id/mask 选择逻辑在 deformable 等资产实现中重复分散，存在一致性与维护性问题，且不利于后续统一优化。
  - 产品启示：净删除约 180 行的统一辅助重构，延续了 3.0 core 子包清理与选择逻辑收敛的主线，为后续 8 步系列重构铺路；下游需关注选择语义统一后可能带来的行为细微变化与 API 调整。

### 🐛 Bug修复 / 其他
- 本周高价值提交中无归入此类别的条目。

---

### [NVIDIA/warp] 具身智能周报

#### 📊 提交分析
- 本周总提交: 48 条
- 高价值提交（≥6分）: 7 条
- 代码更新规模: +26855 / -1152 行
- 主要贡献者: Eric Shi, Alec Jacobson, Christopher Crouzet

## 🧭 趋势点评

本周高价值提交延续了基线中“几何与空间查询能力扩展”“自动微分基础设施强化”“编译与运行时控制增强”三条主线，并出现明显的功能密度上升：`warp.geometry` 一次性补齐相交谓词与 SO(3) 采样/OBB（91e390a、63bf199），forward-mode jets 正式落地（37b3a99），说明仓库正从“性能优化为主线”的阶段性节奏，转向“以新能力扩展带动性能与正确性配套”的演进方式。与此同时，`wp.empty()` 内建、外部函数契约强化与 FEM 约束压缩，分别对应基线中“内建函数与文档完善”“C++/CUDA 工作流说明”“FEM 构建加速”的长期方向；而 tile_matmul 输出覆盖竞态的修复，则印证了基线风险提示中“性能优化密集触及 codegen 与共享内存、正确性与性能耦合度高”的判断。整体看，本周更新在保持底层性能治理惯性的同时，明显向几何、微分与 API 完备性倾斜，属于对长期趋势的延续性扩展而非偏离。

## 🔍 关键更新解析

### 🚀 新功能/特性

9/10-Add forward-mode jets (wp.JetSpace / wp.JetSpace2) [GH-1813]（37b3a99）
  - 评分：9/10
  - 一句话总结：引入 `wp.JetSpace` / `wp.JetSpace2`，将前向模式自动微分作为原生能力落地。
  - 链接：https://github.com/NVIDIA/warp/commit/37b3a99222b2064579861d3299a86ce02877d4f5
  - 变更规模：+9672 -1
  - 提交者：Alec Jacobson
  - 解决的问题：此前雅可比传播与灵敏度分析缺乏原生前向模式支持，用户需依赖有限差分或手写导数，精度与性能均受限。
  - 产品启示：为可微仿真、轨迹优化与参数灵敏度分析提供一等公民支持，扩大 Warp 在强化学习与优化工作流中的适用范围，并与既有 Adjoint 反向路径形成完整微分体系。

8/10-Add intersection predicates to warp.geometry [GH-2150]（91e390a）
  - 评分：8/10
  - 一句话总结：为 `warp.geometry` 新增一组几何相交谓词，补齐碰撞与空间查询的基础判定能力。
  - 链接：https://github.com/NVIDIA/warp/commit/91e390a5f7ef24f0b91a4123a280032e81f0ed7b
  - 变更规模：+2711 -0
  - 提交者：Alec Jacobson
  - 解决的问题：此前几何模块缺少统一的相交判定接口，用户需自行组合底层几何运算，易出错且难以优化。
  - 产品启示：相交谓词是碰撞检测、接触生成与场景查询的核心原语，直接提升机器人仿真与物理交互负载的可用性，并可与后续 BVH/射线优化形成协同。

8/10-Super-fibonacci SO(3) sampling + optimized oriented bounding boxes in warp.geometry [GH-1950]（63bf199）
  - 评分：8/10
  - 一句话总结：在 `warp.geometry` 中引入 super-fibonacci SO(3) 采样与优化的有向包围盒实现。
  - 链接：https://github.com/NVIDIA/warp/commit/63bf199ed48cc6f8bb90bc15fd8ce632eb190081
  - 变更规模：+2451 -0
  - 提交者：Alec Jacobson
  - 解决的问题：姿态采样均匀性与 OBB 构建效率不足，影响碰撞检测、抓取位姿生成与场景包围体质量。
  - 产品启示：均匀 SO(3) 采样与高效 OBB 是机器人抓取、位姿估计与空间加速结构的共性需求，强化 `warp.geometry` 作为高性能几何模块的定位。

6/10-Add a wp.empty() kernel built-in [GH-1073]（82dab03）
  - 评分：6/10
  - 一句话总结：新增 `wp.empty()` 内核内建，用于在内核中构造未初始化的小型数组/结构。
  - 链接：https://github.com/NVIDIA/warp/commit/82dab030eeb6088e180922bc60aa167a2038e457
  - 变更规模：+381 -41
  - 提交者：Christopher Crouzet
  - 解决的问题：内核内缺少显式的“未初始化分配”语义，用户被迫使用零初始化或绕行写法，带来不必要的开销与语义模糊。
  - 产品启示：完善内核内建函数族与语言参考文档，降低高性能内核编写门槛，同时为后续内建函数的惰性编译与冷启动优化提供新的覆盖对象。

6/10-Harden external function contracts [GH-2056]（a656ebd）
  - 评分：6/10
  - 一句话总结：强化外部函数调用的契约校验，补充 C++/CUDA 工作流文档与相关修复。
  - 链接：https://github.com/NVIDIA/warp/commit/a656ebd1c78b4cc3a34d5eda11ae9ba66630aa22
  - 变更规模：+2261 -110
  - 提交者：Zach Corse
  - 解决的问题：外部函数在参数类型、生命周期与调用约定上缺乏严格约束，易在 codegen 与原生扩展场景产生隐蔽错误。
  - 产品启示：提升 C++/CUDA 扩展开发的可靠性，降低用户自定义算子接入门槛，与基线中“C++/CUDA 工作流说明”文档建设方向一致。

### ⚡ 性能/架构优化

6/10-Compact FEM restrictions with unique node incidence [GH-2266]（746ec1a）
  - 评分：6/10
  - 一句话总结：利用唯一节点关联关系压缩 FEM 约束（restriction）结构，降低存储与构建开销。
  - 链接：https://github.com/NVIDIA/warp/commit/746ec1a0ae95e277c2a1ee181c3e6aa64cbbe68d
  - 变更规模：+459 -1
  - 提交者：Maximilian Krause
  - 解决的问题：FEM 约束中存在重复节点关联，导致冗余存储与构建时的重复处理。
  - 产品启示：延续基线中 BSR/FEM 构建加速主线，压缩约束结构可降低大规模软体与有限元仿真的内存占用与装配时间。

### 🐛 Bug修复 / 其他

7/10-Fix tile_matmul() output overwrite race [GH-2299]（59392e3）
  - 评分：7/10
  - 一句话总结：修复 `tile_matmul()` 在共享内存写入路径上的输出覆盖竞态。
  - 链接：https://github.com/NVIDIA/warp/commit/59392e3fd34939dbb1f3619c544fd70d03a6e604
  - 变更规模：+90 -0
  - 提交者：Eric Shi
  - 解决的问题：tile 矩阵乘在特定块配置下存在输出覆盖竞态，导致结果不确定或错误。
  - 产品启示：印证基线风险提示中“tile/共享内存改动易引入正确性回归”，需持续以针对性测试（`test_tile_matmul.py`）守护 tile 线性代数路径的数值正确性。

---

### [RLinf/RLinf] 具身智能周报

#### 📊 提交分析
- 本周总提交: 23 条
- 高价值提交（≥6分）: 9 条
- 代码更新规模: +31946 / -6229 行
- 主要贡献者: panhe1818, Andy Lin, 上坂 茅羽耶

## 🧭 趋势点评
本周更新延续了 RLinf 基线中“功能扩张优先”的主线，并在具身智能的广度上进一步外扩：mujoco_warp 运动控制、ARX X5 与 lekiwi 移动底盘、BWM 世界模型后端、diffusionART 训练等提交，把仓库从 VLA/RL 训练框架继续推向“仿真-真机-世界模型-扩散模型”多栈一体化，与过去 6 个月持续接入新模型、新环境、新硬件后端的演进方向高度一致。同时，async agent runner 与 openpi 短记忆/LIBERO-Mem 的加入，呼应了基线中异步 PPO 数据、长时记忆与 agentic 训练的趋势。偏离之处在于本周性能/架构类提交仅 1 条（CI 降耗时与 NFS 争用），延续了基线中性能优化占比偏低（约 4%）的结构性特征，而 gr00t critic 隔离与 BF16 稳定性修复则延续了基线里 FSDP/低精度数值稳定性治理的脉络。整体看，本周是“新功能密集、性能治理点状”的典型一周，与基线“高活跃、强生态导向”的判断吻合。

## 🔍 关键更新解析

### 🚀 新功能/特性
9/10-feat(runner): add async agent runner with rollout buffer (#1763)（73301e9）
  - 评分：9/10
  - 一句话总结：新增带 rollout buffer 的异步 agent runner，支撑 agentic 训练的异步采样。
  - 链接：https://github.com/RLinf/RLinf/commit/73301e96e107c23465fb73414468ae8f19f4093a
  - 变更规模：+7685 -103
  - 提交者：sherlockcooper
  - 解决的问题：同步 runner 难以支撑 search-r1/GLM 等 agentic 场景的高吞吐异步 rollout 与数据缓冲需求。
  - 产品启示：异步 agent 训练是 agentic RL 的关键能力，配套 async_agentic 指南与示例文档有助于降低上手门槛，但异步竞态与调试复杂度需重点治理。

8/10-feat(embodiment): add mujoco_warp locomotion support (#1820)（6a7dcbd）
  - 评分：6/10
  - 一句话总结：为具身模块新增 mujoco_warp 运动（locomotion）支持，扩展仿真运动控制能力。
  - 链接：https://github.com/RLinf/RLinf/commit/6a7dcbd88c4b4f166e31144f63fd6959f4cac3a5
  - 变更规模：+2399 -5
  - 提交者：Shining Zhang
  - 解决的问题：此前仓库缺少基于 mujoco_warp 的运动控制仿真支持，难以覆盖 locomotion 类具身任务。
  - 产品启示：把运动控制纳入统一仿真栈，可吸引足式/移动机器人用户，但需同步维护 Docker 与 E2E 工作流，测试矩阵成本上升。

8/10-feat(diffusion): add diffusionART training for SD3 and Wan2.2 (#1740)（da2deac）
  - 评分：8/10
  - 一句话总结：为 SD3 与 Wan2.2 新增 diffusionART 训练支持。
  - 链接：https://github.com/RLinf/RLinf/commit/da2deac511589c2517ed30eecb6662cd1ba2b9b2
  - 变更规模：+3736 -1098
  - 提交者：上坂 茅羽耶
  - 解决的问题：扩散模型训练路径此前主要围绕 NFT，缺少 diffusionART 这一训练范式及对应文档。
  - 产品启示：扩散/视频模型训练能力扩展与基线中 Cosmos3、NFT 传输削减方向一致，但 -1098 的删除量提示存在接口调整，下游需关注兼容性。

8/10-feat(openpi): add short memory and LIBERO-Mem support (#1780)（ecf71f1）
  - 评分：8/10
  - 一句话总结：为 openpi 增加短记忆与 LIBERO-Mem 基准支持。
  - 链接：https://github.com/RLinf/RLinf/commit/ecf71f1acbdc3f26bc4724339225df26d183e4f0
  - 变更规模：+3002 -317
  - 提交者：cc
  - 解决的问题：openpi 缺少短时记忆机制与 LIBERO-Mem 记忆类评测，难以评估长时序记忆任务表现。
  - 产品启示：记忆能力是 VLA 长时序任务的关键卖点，配套 CI 与文档更新利于可复现评测，但记忆缓存会带来显存与状态管理压力。

7/10-feat(embodied): add ARX X5 data collection support (#1753)（2ab3692）
  - 评分：7/10
  - 一句话总结：新增 ARX X5 机械臂的数据采集支持。
  - 链接：https://github.com/RLinf/RLinf/commit/2ab369270b0d0a0f3d88d845d8d215088cacddf7
  - 变更规模：+2933 -91
  - 提交者：lllllcccccc
  - 解决的问题：真机数据采集此前缺少 ARX X5 硬件适配，限制该机型用户的 sim-to-real 数据闭环。
  - 产品启示：持续扩充真机机型（继 Franky、双 Franka 之后）强化真机链路，但每增一款硬件都抬高维护与文档同步成本。

7/10-feat(robotics): add lekiwi mobile base and setup tools (#1761)（e6b6b66）
  - 评分：7/10
  - 一句话总结：新增 lekiwi 移动底盘及配套安装工具。
  - 链接：https://github.com/RLinf/RLinf/commit/e6b6b66ad2dc4cc7ae26ca7b0dcd7287f5dcced6
  - 变更规模：+3420 -21
  - 提交者：QuanluZhang
  - 解决的问题：仓库此前缺少移动底盘类真机支持与开箱即用的安装工具链。
  - 产品启示：移动操作是具身落地的重要形态，setup tools 降低部署门槛，但移动底盘与 mujoco_warp locomotion 并存需注意能力边界与文档区分。

7/10-feat(envs): add a BWM world-model backend for RoboTwin (#1714)（681f7ad）
  - 评分：7/10
  - 一句话总结：为 RoboTwin 新增 BWM 世界模型后端。
  - 链接：https://github.com/RLinf/RLinf/commit/681f7ad3d5a5960c35a90f8dd29ba1c6b3ff1c89
  - 变更规模：+1519 -20
  - 提交者：zhengjia
  - 解决的问题：RoboTwin 环境缺少世界模型后端选项，限制基于世界模型的训练与奖励建模实验。
  - 产品启示：延续基线中“统一世界模型后端”的方向，扩展 reward_model 扩展文档，利于生态共建，但多后端并存增加测试与语义一致性成本。

### ⚡️ 性能/架构优化
6/10-ci: reduce test runtime and NFS contention (#1838)（8c8bba7）
  - 评分：6/10
  - 一句话总结：通过压缩测试运行时间与缓解 NFS 争用来加速 CI。
  - 链接：https://github.com/RLinf/RLinf/commit/8c8bba7fbe89dad5ce5597f0d9c591746462a574
  - 变更规模：+480 -971
  - 提交者：Andy Lin
  - 解决的问题：CI 测试耗时长、NFS 争用导致流水线不稳定与排队，影响合并效率。
  - 产品启示：与基线中 2bb2e7f 的 CI 加速一脉相承，净删除近千行说明在精简冗余流程；但需警惕以降低并行度或覆盖换取速度，掩盖分布式竞态问题。

### 🐛 Bug修复 / 其他
6/10-fix(gr00t): isolate critic and stabilize BF16 scoring (#1834)（638f872）
  - 评分：6/10
  - 一句话总结：隔离 gr00t 的 critic 并稳定 BF16 打分。
  - 链接：https://github.com/RLinf/RLinf/commit/638f8727ea25346d00bcbe9028632098ab48aea4
  - 变更规模：+114 -0
  - 提交者：minminzi-creator
  - 解决的问题：gr00t 中 critic 与策略耦合导致相互干扰，BF16 打分存在数值不稳定。
  - 产品启示：延续基线中低精度数值稳定性治理（如 FSDP 低精度梯度裁剪）的脉络，纯新增 +114 且带单测，风险可控，但 BF16 稳定性仍需回归门禁保障。

---


# 具身智能周报 (2026年11月23日 09:12:05)

- 统计窗口: 2026-11-16 09:10:13 +0800 至 2026-11-23 09:12:05 +0800（左闭右开）

## 行业风向总览

本周具身智能行业风向呈现三条主线。**技术焦点**上，仿真引擎正从零散优化转向平台化基础设施：MuJoCo 引入 `mjtNum4` 四宽 SIMD 虚拟向量层，为 Cholesky、约束求解等热点内核提供统一向量化抽象；Warp 将前向模式 jets 扩展至四元数流形，补足姿态优化自动微分能力；mjlab 则聚焦训练语义与资产保真，修正跟踪奖励坐标系并对齐 G1 踝关节耦合限位。**合成数据**方面，IsaacLab 本周动作最密集：OVXR 相机面板、G1 反馈相机、kitless XR 下的 G1/GR1T2 任务与 SO101 遥操作成组落地，配合 GPU 选择能力，XR 遥操作数据采集链路趋于完整；RLinf 支持单次运行异构环境并行，为真实-仿真混合训练与多源数据配比铺路。**产品经理需关注**：一是仿真保真度正成为差异化竞争点，资产建模需向真实机械约束收敛；二是遥操作与数据采集的运行时依赖在降低（kitless 路径），硬件门槛下探利好低成本平台；三是性能治理进入量化护栏阶段（IsaacLab PR 级性能对比、RLinf rollout-to-training 通路优化），多后端与异构调度能力正从文档走向可调度实体，部署弹性提升但 CI 与回归成本同步上升。

---

## 各仓库详细分析

### [mujocolab/mjlab] 具身智能周报

#### 📊 提交分析
- 本周总提交: 3 条
- 高价值提交（≥6分）: 2 条
- 代码更新规模: +109 / -33 行
- 主要贡献者: Qiayuan Liao, Huamnanx

## 🧭 趋势点评
本周两条高价值提交延续了仓库“仿真保真度与训练语义精细化”的长期主线：55182f0 将跟踪奖励改为相对锚点朝向，属于训练目标语义的修正，呼应了此前对姿态标准差与关节顺序对齐、事件计时器重置等“语义正确性”类修复的一贯取向；5e3b2e6 通过 fixed tendons 为 G1 增加踝关节耦合限位，则延续了 6ab9846 从模型读取关节限位、0b963a9 原生 dcmotor 封装所体现的“仿真贴近真实硬件”的资产与执行器演进路径。两者均非性能优化，符合仓库性能类提交占比仅约 2.4% 的基线特征，也未偏离依赖快速跟进与域随机化扩张的主线，而是继续在任务奖励定义与机器人资产建模两个细节层面补齐正确性。

## 🔍 关键更新解析

### 🚀 新功能/特性
7/10-Add G1 ankle coupled limits via fixed tendons (#1367)（5e3b2e6）
  - 评分：7/10
  - 一句话总结：通过固定肌腱为 Unitree G1 实现踝关节耦合限位，提升仿真与真实硬件一致性。
  - 链接：https://github.com/mujocolab/mjlab/commit/5e3b2e6cf1f00b37515a6658d1972e47e6059da0
  - 变更规模：+36 -0
  - 提交者：Qiayuan Liao
  - 解决的问题：G1 踝关节在真实硬件上存在耦合限位约束，原 XML 模型未表达该约束，导致仿真行为与实机不符。
  - 产品启示：机器人资产建模需持续向真实机械约束收敛，fixed tendon 方案可作为其他耦合关节的复用范式，并应与关节限位域随机化（6ab9846）协同考虑。

6/10-Score tracking body velocities relative to the anchor heading. (#1274)（55182f0）
  - 评分：6/10
  - 一句话总结：将跟踪任务中的机体速度奖励改为相对锚点朝向计算，修正奖励语义。
  - 链接：https://github.com/mujocolab/mjlab/commit/55182f0903b8359033fca90560aab871c417465d
  - 变更规模：+42 -30
  - 提交者：Qiayuan Liao
  - 解决的问题：此前机体速度跟踪奖励未考虑锚点朝向，导致奖励与实际期望的跟踪目标不一致，影响跟踪任务训练信号的正确性。
  - 产品启示：跟踪类任务的奖励定义需与参考坐标系严格对齐，此类语义修正应配套测试（本次已更新 tests/test_tracking_task.py），提示后续新增任务时应将坐标系约定纳入测试覆盖。

### ⚡️ 性能/架构优化
- 本周无对应提交。

### 🐛 Bug修复 / 其他
- 本周无对应提交。

---

### [google-deepmind/mujoco] 具身智能周报

#### 📊 提交分析
- 本周总提交: 78 条
- 高价值提交（≥6分）: 1 条
- 代码更新规模: +15489 / -3980 行
- 主要贡献者: Yuval Tassa, Matija Kecman, Haroon Qureshi

## 🧭 趋势点评

本周唯一的高价值提交（6a6595c，新增 `mjtNum4` 四宽虚拟向量层）延续了仓库自 2026 年下半年以来“引擎内核性能攻坚 + 底层基础设施工程化”的主线：此前数月已围绕稀疏/带状 Cholesky、boxQP、PGS/CG 求解器、碰撞派发等取得 1.2–2x 级提速，并配套建立 Tier 1/Tier 2 基准套件与 testspeed JSON 输出；本次引入 SIMD 虚拟向量层，正是把零散的手写内核优化收敛为可复用的向量化抽象，属于从“点状提速”向“平台化性能基础设施”演进的关键一步，与基线中预测的“沿 SIMD 虚拟向量层（mjtNum4）与单精度稳定性方向推进”高度吻合，未见偏离长期趋势。

## 🔍 关键更新解析

### 🚀 新功能/特性

9/10-Add `mjtNum4` 4-wide virtual-vector layer in `engine_simd.h`（6a6595c）
  - 评分：9/10
  - 一句话总结：在 `engine_simd.h` 中新增 `mjtNum4` 四宽虚拟向量层，为引擎数值内核提供统一的 SIMD 抽象。
  - 链接：https://github.com/google-deepmind/mujoco/commit/6a6595c1132815a105d2790d456373b4d821f6ac
  - 变更规模：+1109 -43
  - 提交者：Yuval Tassa
  - 解决的问题：此前引擎性能优化多为针对具体内核（求解器、BLAS、碰撞）的零散手写改动，缺乏可复用的向量化抽象层，导致优化难以横向推广且平台可移植性受限；该提交通过 `mjtNum4` 虚拟向量层统一封装四宽向量运算，并在 `engine_core_constraint.c`、`engine_support.c` 等核心路径接入，同时更新 Bazel/CMake 构建配置。
  - 产品启示：SIMD 抽象层的建立意味着后续 Cholesky、sqrMatTD、约束求解等热点内核可基于统一向量接口批量向量化，降低逐内核手写优化的维护成本；但需注意基线提示的可移植性与单精度稳定性风险，应配套 Tier 1/Tier 2 基准与跨平台（含 ARM64、WASM）回归验证，确保向量化收益在目标硬件上可复现。

### ⚡️ 性能/架构优化

（本周无对应提交）

### 🐛 Bug修复 / 其他

（本周无对应提交）

---

### [isaac-sim/IsaacLab] 具身智能周报

#### 📊 提交分析
- 本周总提交: 68 条
- 高价值提交（≥6分）: 11 条
- 代码更新规模: +73952 / -10943 行
- 主要贡献者: isaaclab-bot[bot], Richard Schmitt, Henry Hu

## 🧭 趋势点评
本周高价值提交延续了仓库“多后端并行 + 感知/遥操作生态扩张 + CI 性能治理”的长期主线，并明显向 XR/遥操作与 Newton 后端成熟化倾斜：OVXR 渲染器、相机面板、kitless XR 任务与 SO101 遥操作形成成组落地，呼应了基线中“感知与遥操作向完整 XR 数据采集流程演进”的预测；Newton 侧求解器故障检测泛化、执行器 USD 覆盖语义收敛，体现从实验路径走向可调优一等后端的持续投入；CI 侧 PR 性能对比基线则把性能治理从“优化提交”推进到“量化护栏”阶段。同时传送带控制器 API、GR00T 训练示例等新功能扩展了从训练到部署的闭环能力，整体与 3.0 重构、可插拔运行时的大方向一致，未出现明显偏离。

## 🔍 关键更新解析

### 🚀 新功能/特性
7/10-Add the Isaac Lab conveyor controller API (#9069)（5c40dd7）
  - 评分：6
  - 一句话总结：新增传送带控制器 API，补齐工业传送带类任务的控制器抽象与使用文档。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/5c40dd797baac01eb0dd3d0022eea6873db852d3
  - 变更规模：+1003 -20
  - 提交者：Maximilian Krause
  - 解决的问题：此前缺少统一的传送带控制器接口，用户需自行实现带速控制与任务集成。
  - 产品启示：扩展工业场景任务覆盖，为物流/分拣类 benchmark 与控制器复用提供标准入口。
7/10-Add GR00T Training Examples: Pick and place apple and pack AGX orin (#7776)（5fc0a6a）
  - 评分：6
  - 一句话总结：新增 GR00T 抓放苹果与打包 AGX Orin 两个训练示例。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/5fc0a6a1f6ce28b5eb716c4cd046a2d422471dd6
  - 变更规模：+2559 -3
  - 提交者：Fanxing-LI
  - 解决的问题：缺少面向 GR00T/VLA 后训练的端到端示例，用户上手成本高。
  - 产品启示：强化从训练到策略部署的闭环示例生态，推动 VLA 后训练流程标准化。
7/10-Add OVXR camera panels, G1 feedback cameras and desktop mirror (#8790)（03bde8f）
  - 评分：6
  - 一句话总结：新增 OVXR 相机面板、G1 反馈相机与桌面镜像。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/03bde8fd07a3500f795acebe52d7aa354b33c0f7
  - 变更规模：+3372 -318
  - 提交者：hougantc-nvda
  - 解决的问题：XR 遥操作缺乏机器人视角反馈与桌面可视化，数据采集体验不完整。
  - 产品启示：完善 XR 数据采集与可视化流程，提升遥操作示教质量与可用性。
7/10-Enable G1 and GR1T2 tasks with kitless XR (#8789)（68c0de2）
  - 评分：6
  - 一句话总结：在 kitless XR 下启用 G1 与 GR1T2 任务。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/68c0de2800217897991817b4ba6e04e83cd147f7
  - 变更规模：+5407 -130
  - 提交者：hougantc-nvda
  - 解决的问题：G1/GR1T2 任务此前依赖 Kit 运行时，无法在 kitless XR 路径下运行。
  - 产品启示：推进 kitless 架构在真实机器人任务上的覆盖，降低对 Kit 的部署依赖。
7/10-Add kitless teleoperation and replay with SO101 support (#8788)（2925045）
  - 评分：6
  - 一句话总结：新增 kitless 遥操作与回放，并支持 SO101。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/29250459f0cbae821b7b96705c9324dd7318980a
  - 变更规模：+5925 -530
  - 提交者：hougantc-nvda
  - 解决的问题：遥操作与数据回放强依赖 Kit，SO101 等低成本平台缺少轻量路径。
  - 产品启示：扩展 kitless 遥操作生态，降低数据采集硬件与运行时门槛。
6/10-[Newton] Generalize solver fault detection and replace NIST reset workaround (#8917)（81c3302）
  - 评分：6
  - 一句话总结：泛化 Newton 求解器故障检测并替换 NIST reset 临时方案。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/81c33022e9d2b7bd73576f40fabcfc657f589616
  - 变更规模：+651 -252
  - 提交者：Fanxing-LI
  - 解决的问题：原故障检测与 reset 处理依赖特定场景 workaround，缺乏通用性与运行时语义一致性。
  - 产品启示：提升 Newton 后端稳定性与可测试性，降低新任务接入时的故障处理成本。
6/10-Add GPU selection for OVXR rendering and scene updates (#8791)（85362ac）
  - 评分：6
  - 一句话总结：为 OVXR 渲染与场景更新增加 GPU 选择能力。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/85362ac33d8b44f4b3eaa3823d30f50854cd0c78
  - 变更规模：+1548 -85
  - 提交者：hougantc-nvda
  - 解决的问题：多 GPU 环境下 XR 渲染无法指定 GPU，易与训练/仿真争抢资源。
  - 产品启示：支撑多 GPU 训练与 XR 采集并行的部署形态，提升资源调度灵活性。
6/10-Add a teleop-owned OVXR renderer and session adapter (#8787)（50c25d2）
  - 评分：6
  - 一句话总结：新增遥操作自有的 OVXR 渲染器与会话适配器。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/50c25d21ebf2b6a99ec07ec1ad94f2f3d5cb27c3
  - 变更规模：+5843 -36
  - 提交者：hougantc-nvda
  - 解决的问题：OVXR 渲染与会话管理耦合在通用路径中，遥操作场景难以独立定制。
  - 产品启示：推动渲染与会话解耦，为 XR 遥操作提供可插拔的渲染所有权模型。
6/10-Add an RTX renderer toggle to the Newton visualizer and remove Newton RTX visualizer (#9051)（5e25205）
  - 评分：6
  - 一句话总结：为 Newton 可视化器增加 RTX 渲染开关并移除独立 Newton RTX 可视化器。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/5e25205b8eb8066a2cdd08f8bbd8e87db9836204
  - 变更规模：+4273 -1332
  - 提交者：matthewtrepte
  - 解决的问题：Newton 可视化存在重复实现，渲染路径切换不统一。
  - 产品启示：收敛可视化实现，简化渲染器选择语义，降低维护负担。
6/10-[Newton] Override only configured values of USD-authored actuators (#8596)（2d2efe1）
  - 评分：6
  - 一句话总结：Newton 执行器仅覆盖 USD 中已配置的值。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/2d2efe1c5aa7864e290fe0a61a138f4ca3939062
  - 变更规模：+1028 -463
  - 提交者：Antoine RICHARD
  - 解决的问题：执行器配置会无条件覆盖 USD 资产属性，导致资产作者意图丢失。
  - 产品启示：提升 USD 资产与配置的声明式一致性，减少资产导入后的隐式改写。

### ⚡️ 性能/架构优化
6/10-[CI] Compare PR performance against its base (#8922)（27987f9）
  - 评分：6
  - 一句话总结：CI 将每个 PR 的性能与其 base 分支对比。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/27987f99bb3b7311899b2d6cd15ce7ffde0e66b4
  - 变更规模：+3988 -512
  - 提交者：fanes
  - 解决的问题：性能回归缺乏逐 PR 的量化基线对比，回退难以及时发现。
  - 产品启示：把性能治理升级为持续护栏，为多后端与相机重构提供回归可观测性。

### 🐛 Bug修复 / 其他
- 本周高价值提交中无归入此类别的条目。

---

### [NVIDIA/warp] 具身智能周报

#### 📊 提交分析
- 本周总提交: 61 条
- 高价值提交（≥6分）: 1 条
- 代码更新规模: +17981 / -4505 行
- 主要贡献者: Eric Shi, Christopher Crouzet, Alec Jacobson

## 🧭 趋势点评
本周唯一的高价值提交（d182530，四元数前向模式 jets）延续了仓库“以机器人仿真与 RL 训练需求牵引数值能力建设”的长期主线，并与基线中 6 月 Adjoint 代码生成加速、7 月四元数 twist-angle 精度改进、11 月 super-fibonacci SO(3) 采样与优化 OBB 形成连贯的旋转/姿态优化技术脉络；它属于新功能而非性能优化，因此在一定程度上偏离了“性能提交常态化（约 9.3%）”的节奏，但方向上是把 jets 自动微分从既有标量/向量路径扩展到四元数流形，补足了姿态优化这一高频工作负载的差异化能力，同时配套设计文档与测试编译裁剪，呼应了基线中“功能扩张需同步治理编译与 CI 成本”的工程取向。

## 🔍 关键更新解析

### 🚀 新功能/特性
9/10-Add quaternion forward-mode jets for rotation optimization [GH-1847]（d182530）
  - 评分：6
  - 一句话总结：为四元数引入前向模式 jets 支持，使旋转/姿态优化可直接走前向自动微分路径。
  - 链接：https://github.com/NVIDIA/warp/commit/d1825302acdb78f1ac45f447b8a162e6cd00da6d
  - 变更规模：+1628 -39
  - 提交者：Alec Jacobson
  - 解决的问题：此前前向模式 jets 缺少四元数流形上的导数支持，姿态优化只能依赖其他微分路径或手工推导，限制了旋转参数（如形状对齐、姿态估计）场景的易用性与效率。
  - 产品启示：直接强化 Warp 作为机器人 RL 与几何优化后端的能力，四元数姿态优化可与既有 SO(3) 采样、OBB、mesh 查询等几何栈组合；配套设计文档（design/forward-mode-jets.md）与示例图（optim_quat_shape_align.png）表明该特性面向可教学、可复现的优化工作流，有助于降低下游用户采用门槛，并为后续把 jets 扩展到更多流形参数化提供范式。

### ⚡️ 性能/架构优化
- 无

### 🐛 Bug修复 / 其他
- 无

---

### [RLinf/RLinf] 具身智能周报

#### 📊 提交分析
- 本周总提交: 17 条
- 高价值提交（≥6分）: 9 条
- 代码更新规模: +33826 / -4458 行
- 主要贡献者: Andy Lin, JinHe-102, 上坂 茅羽耶

## 🧭 趋势点评

本周高价值提交延续了基线中“功能扩张优先、性能优化为辅”的主线，但在结构上出现了值得注意的偏移：一方面，异构环境单次运行（dcf00fd）、Intel GPU Level Zero 支持（1a94cd7）、AMD EGL 按 worker 绑定（bcfc994）等提交，把基线中“多加速器与异构调度”的长期方向从零散适配推进到运行时能力层；另一方面，ReFL+ImageReward（51c2eb2）、R2 机器人与故障恢复（da9e683）、pi05 原生评测（13e44c6）继续扩充 VLA/扩散模型与真实机器人矩阵，符合基线预测的“多模态奖励与记忆机制”主线。性能侧本周仅两条（927c7d4、0d17425），但均为千行级改动、直指 rollout-to-training 数据通路与 Ascend 训练推理路径，与基线“性能工作随成熟度前置、集中在通信与内存瓶颈”的判断一致，且杠杆效应明显高于此前零散修补。总体看，本周是“异构能力落地 + 大颗粒性能优化”并行的一周，偏离之处在于性能提交虽少却体量显著放大，暗示项目开始从局部修补转向系统性通路优化。

## 🔍 关键更新解析

### 🚀 新功能/特性

9/10-feat(envs): support heterogeneous envs in one run (#1796)（dcf00fd）
  - 一句话总结：在单次运行内支持异构环境并行，打破此前同构环境限制。
  - 链接：https://github.com/RLinf/RLinf/commit/dcf00fd6b5ea213718bbb6f1af6d3a3ce8c3fdeb
  - 变更规模：+6465 -1269
  - 提交者：Andy Lin
  - 解决的问题：此前一次训练/评测只能运行同构环境，无法混合不同仿真器或任务配置，限制了多环境并行与真实-仿真混合训练。
  - 产品启示：为多环境并行与混合训练铺路，是平台化能力的关键一步；但 +6465 行的大改动同时触及 CI 工作流与配置文档，需关注异构调度下的资源隔离与回归覆盖。

8/10-feat(diffusion): add ReFL training with ImageReward (#1807)（51c2eb2）
  - 一句话总结：新增基于 ImageReward 的 ReFL 扩散模型训练能力。
  - 链接：https://github.com/RLinf/RLinf/commit/51c2eb2ec2048fcac54bd7c031e569213d305c0f
  - 变更规模：+2766 -210
  - 提交者：上坂 茅羽耶
  - 解决的问题：扩散模型缺少以奖励模型驱动的 ReFL 训练路径，无法利用 ImageReward 做偏好优化。
  - 产品启示：补齐扩散/视频模型的 RL 微调闭环，与基线中 Cosmos3、NFT 传输削减形成组合；奖励模型接入后需关注奖励黑客与数值稳定性。

8/10-feat(robotics): add R2 robot and fault recovery (#1745)（da9e683）
  - 一句话总结：新增 R2 机器人支持及故障恢复机制。
  - 链接：https://github.com/RLinf/RLinf/commit/da9e683ce7bf3e49bd04b4cc63f367de03fb6b09
  - 变更规模：+10480 -287
  - 提交者：Andy Lin
  - 解决的问题：真实机器人侧缺少 R2 机型接入，且运行中故障缺乏恢复手段，影响长时任务稳定性。
  - 产品启示：真实机器人矩阵继续扩张并首次系统性地引入故障恢复，提升长时运行可靠性；万行级改动需关注平台特化回归风险。

7/10-feat(scheduler): enable Intel GPU workers via Level Zero and oneCCL (#1832)（1a94cd7）
  - 一句话总结：通过 Level Zero 与 oneCCL 启用 Intel GPU worker。
  - 链接：https://github.com/RLinf/RLinf/commit/1a94cd717a21f1f48a9eb16df30cd674da0572ed
  - 变更规模：+524 -19
  - 提交者：beckwen
  - 解决的问题：调度层此前无法将 Intel GPU 作为可用 worker 纳入，硬件支持矩阵缺位。
  - 产品启示：多硬件后端从文档矩阵走向可调度实体，增强部署弹性；但新增后端会抬高 CI 矩阵与维护成本，需配套基准验证。

7/10-feat(robolab): add native pi05 evaluation support (#1758)（13e44c6）
  - 一句话总结：为 robolab 增加 pi05 模型的原生评测支持。
  - 链接：https://github.com/RLinf/RLinf/commit/13e44c6ba87fc5b5d434229bb924f964ee032eb3
  - 变更规模：+2024 -147
  - 提交者：pear-tree
  - 解决的问题：pi05 模型缺少原生评测入口，需依赖外部流程，评测一致性与可复现性不足。
  - 产品启示：VLA 模型矩阵与评测体系进一步对齐，利于横向对比；同时改动 Dockerfile 与 e2e 工作流，需关注镜像体积与构建时长。

### ⚡️ 性能/架构优化

8/10-perf: optimize rollout-to-training batch handling (#1823)（927c7d4）
  - 一句话总结：优化 rollout 到训练的批次搬运与转换路径。
  - 链接：https://github.com/RLinf/RLinf/commit/927c7d46a7e4da9ed790e2850ad1694cb7c89ad2
  - 变更规模：+3095 -1107
  - 提交者：诸葛向文 (Zhu Gexiangwen)
  - 解决的问题：rollout 产出到训练消费之间的批次处理存在额外搬运/转换开销，成为数据通路瓶颈。
  - 产品启示：直击基线预测的“rollout 与训练数据通路”优化主线，杠杆效应高；但改动触及 advantages 等算法侧文件，需确认语义等价性。

8/10-perf(ascend): optimize embodied inference and training (#1622)（0d17425）
  - 一句话总结：优化 Ascend 平台上的具身推理与训练路径。
  - 链接：https://github.com/RLinf/RLinf/commit/0d17425db3af41efe4ccb3a8141122ddf70f1546
  - 变更规模：+6031 -507
  - 提交者：Andy Lin
  - 解决的问题：Ascend 后端推理与训练路径存在效率瓶颈，且示例文档与实现未同步覆盖多模型。
  - 产品启示：国产加速器路径从“可用”走向“高效”，是部署弹性的关键；但 +6031 行且横跨多份示例文档，需警惕平台特化回归与文档漂移。

### 🐛 Bug修复 / 其他

6/10-fix(amd): pin EGL rendering to each worker's GPU (#1884)（bcfc994）
  - 一句话总结：将 AMD 场景下 EGL 渲染绑定到各 worker 对应 GPU。
  - 链接：https://github.com/RLinf/RLinf/commit/bcfc9942f6dfe7dbfe6bc3259bf00c0c268a2c76
  - 变更规模：+235 -22
  - 提交者：JinHe-102
  - 解决的问题：多 worker 下 EGL 渲染未绑定各自 GPU，导致渲染设备错配与潜在串扰。
  - 产品启示：多加速器渲染隔离是异构并行的前提，此类平台特化修复会随后端扩张而增多，需纳入统一回归用例。

6/10-fix(reward): correct terminal GT and align video inference (#1724)（8e7e860）
  - 一句话总结：修正奖励模型的终端 ground truth 并对齐视频推理逻辑。
  - 链接：https://github.com/RLinf/RLinf/commit/8e7e8601f267333d6abd0e2654f32b0281ec51b8
  - 变更规模：+706 -64
  - 提交者：Tianxing Zhou
  - 解决的问题：终端 GT 计算错误且视频推理路径与训练不一致，影响奖励信号正确性。
  - 产品启示：奖励正确性直接决定 RL 训练质量，此类修复价值高于行数；建议补充奖励一致性单测以防回归。

---


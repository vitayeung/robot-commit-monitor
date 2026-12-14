# 具身智能周报 (2026年12月14日 08:00:00)

- 统计窗口: 2026-12-07 09:15:54 +0800 至 2026-12-14 08:00:00 +0800（左闭右开）

## 行业风向总览

本周具身智能行业风向：**仿真引擎跨后端统一与求解器加速进入深水区，训练框架向平台级编排与显存治理收敛，合成数据能力以几何查询与地形资产形式补齐。**

**技术焦点**：MuJoCo 统一 SDF/Mesh-SDF/Flex-SDF 窄相并引入 `opt.sdf_iterations` 精修开关，PGS Nesterov 动量循环向量化；Warp 以 sum factorization 加速无矩阵 FEM 节点遍历，混合精度 Krylov 接入 FSAI 预条件器；IsaacLab 清理 Newton 过时兼容层、统一求解器监控诊断并修复世界关节根状态。跨后端行为对齐与可测量性能收益成为共同主线。

**合成数据动态**：Warp 新增点/线段/三角形解析最近点查询 API（配套 ASV 基准），直接服务碰撞检测与距离场生成；IsaacLab 新增 Trail 地形（+2577 行）扩展训练场景多样性；RLinf 接入 Cosmos3 NFT+SGLang rollout 闭环，并新增 UR5e 真机采集与 OpenPI SFT 评测，合成与真实数据管线同步扩张。

**产品经理信号**：①显存治理工具箱成型（StreamedAdamW、激活 CPU 卸载、选择性梯度检查点、Muon 复合优化器），需统一文档化组合建议；②调度器动态扩缩容与故障恢复、统一 CLI 标志平台从研究代码走向可用产品，但单提交万行级新增抬高回归成本；③跨后端资产语义对齐（吸盘/夹爪附着点）与确定性渲染是复现性前提；④配置语义统一（PPO 裁剪、动态批归一化）比单点性能优化更能降低用户认知成本。

---

## 各仓库详细分析

### [mujocolab/mjlab] 本周无新提交。


---

### [google-deepmind/mujoco] 具身智能周报

#### 📊 提交分析
- 本周总提交: 185 条
- 高价值提交（≥6分）: 3 条
- 代码更新规模: +55663 / -30818 行
- 主要贡献者: Yuval Tassa, Matija Kecman, Alessio Quaglino

## 🧭 趋势点评

本周三条高价值提交延续了仓库“引擎内核深度优化 + 物理建模能力扩展 + 工程稳健性治理”的三线并行态势，但重心明显偏向碰撞窄相架构的统一与求解器向量化：`8d5d385` 将 SDF、Mesh-SDF 与 Flex-SDF 窄相在 MuJoCo C 与 MuJoCo Warp 之间统一，并引入零存储表面种子与 `opt.sdf_iterations` 可控局部精修，直接呼应基线中“MJX/mujoco_warp 与原生引擎功能对齐”和“碰撞检测全链路提速”两条长期主线，属于架构级整合而非单点优化；`dc61002` 对 PGS Nesterov 动量循环做向量化，是对 2026-06 引入 Nesterov 动量与 O'Donoghue-Candès 重启（约 2 倍加速）的后续深化，符合求解器持续加速的趋势；`ed6d7d3` 修复 `mj_stackBytesAvailable` 的数据竞争与潜在下溢，则延续了基线中“底层数值与内存代码改动需持续测试覆盖”的风险治理方向。整体看，本周更新未偏离长期趋势，反而在“跨后端统一”与“可测量性能收益”两个维度上进一步收敛，但 `8d5d385` 逾 4000 行新增、跨 C 与 Warp 双实现的规模也放大了回归与行为一致性风险，需依赖持续测试与文档同步来兜底。

## 🔍 关键更新解析

### 🚀 新功能/特性

- **9/10-统一 SDF、Mesh-SDF 与（MuJoCo C 中）Flex-SDF 窄相碰撞架构（8d5d385）**
  - 评分：9/10
  - 一句话总结：在 MuJoCo 与 MuJoCo Warp 中统一 SDF、Mesh-SDF 与 Flex-SDF 窄相，引入零存储表面种子与由 `opt.sdf_iterations` 控制的可选局部精修。
  - 链接：https://github.com/google-deepmind/mujoco/commit/8d5d3859c2471356a511106cb708b17759146463
  - 变更规模：+4122 -1669
  - 提交者：Alessio Quaglino
  - 解决的问题：此前 SDF、Mesh-SDF 与 Flex-SDF 窄相在原生引擎与 Warp 后端间实现分散、行为不一致，且表面种子需要额外存储、局部精修缺乏统一开关；本次统一架构并新增 `opt.sdf_iterations` 配置项，使跨后端碰撞行为可对齐、精修强度可调。
  - 产品启示：跨后端（C 引擎与 MJWarp）窄相统一是 GPU 化仿真与原生引擎能力对齐的关键一步，零存储种子降低了内存开销，`opt.sdf_iterations` 为精度/性能权衡提供了用户可调旋钮；但逾 4000 行新增与双实现同步意味着需强化回归测试与文档（XMLreference、changelog、computation、mjwarp 文档已同步更新）以控制行为差异风险。

### ⚡️ 性能/架构优化

- **7/10-向量化 engine_solver.c 中的 PGS Nesterov 动量循环（dc61002）**
  - 评分：7/10
  - 一句话总结：对 PGS 求解器的 Nesterov 动量循环进行向量化，进一步释放此前引入的 Nesterov 动量与重启机制的加速潜力。
  - 链接：https://github.com/google-deepmind/mujoco/commit/dc610028a9355d9f9b178191a6d718ee6375ce65
  - 变更规模：+109 -33
  - 提交者：Yuval Tassa
  - 解决的问题：PGS Nesterov 动量循环此前以标量方式逐元素处理，未能充分利用向量化指令；本次将动量更新循环向量化，减少循环开销并提升求解器吞吐。
  - 产品启示：这是对 2026-06 PGS Nesterov 动量与 O'Donoghue-Candès 重启（约 2 倍加速）的延续性深化，体现“先算法改进、再底层向量化”的性能工程路径；对机器人仿真与强化学习训练场景，求解器吞吐提升可直接转化为更短的仿真步耗时，建议配套基准测试以量化向量化收益并防止编译器/平台差异导致回退。

### 🐛 Bug修复 / 其他

- **6/10-修复 `mj_stackBytesAvailable` 中的数据竞争与潜在下溢（ed6d7d3）**
  - 评分：6/10
  - 一句话总结：修复 `mj_stackBytesAvailable` 中的数据竞争与潜在整数下溢问题，并补充对应单元测试。
  - 链接：https://github.com/google-deepmind/mujoco/commit/ed6d7d3f29f30e0d886680d198770dd9be26f86a
  - 变更规模：+36 -3
  - 提交者：Yuval Tassa
  - 解决的问题：`mj_stackBytesAvailable` 在多线程场景下存在数据竞争，且字节可用量计算可能出现下溢，可能导致内存栈状态判断错误；本次在 `engine_crossplatform.h`、`engine_memory.c/.h` 中修复并新增 `engine_io_test.cc` 测试覆盖。
  - 产品启示：内存栈可用量是引擎内存管理与多线程安全的基础设施，此类底层竞争与下溢缺陷隐蔽但影响面广；修复同时补充测试，符合基线中“底层数值与内存代码改动需持续测试覆盖”的治理要求，也提示跨平台头文件与内存模块的并发正确性应纳入常规审查重点。

---

### [isaac-sim/IsaacLab] 具身智能周报

#### 📊 提交分析
- 本周总提交: 157 条
- 高价值提交（≥6分）: 7 条
- 代码更新规模: +31642 / -42637 行
- 主要贡献者: ooctipus, hujc, Ege Sekkin

## 🧭 趋势点评

本周高价值提交延续了仓库“多后端并行演进、性能与CI效率优先、任务与资产持续清理”的长期主线，并进一步向 Newton 后端收敛：一方面通过移除 Newton 子包中过时的 Kit/求解器兼容代码（e042942）、统一求解器监控诊断（b47385e）以及修复世界关节 articulation 根状态（41eeb38），持续降低 Newton 路径的历史包袱与行为不一致风险；另一方面以 Warp 1.20.1 升级保障相机渲染确定性（08aaa44）、移除 isaacsim extra 以解锁 imgui-bundle 升级（5bc66ec），延续了依赖治理与渲染/可视化栈现代化的节奏。新增 Trail 地形（7a65afd）与 Newton 吸盘对齐 Isaac Sim 夹爪附着点（356ed16）则补充了任务与资产生态，符合基线中“任务与资产管线趋于标准化和精简”的方向。整体看，本周更新与长期趋势高度一致，且清理类变更占比偏高，反映出 3.0 重构与 Newton 后端成熟化进入收尾阶段。

## 🔍 关键更新解析

### 🚀 新功能/特性

- **6/10-Newton吸盘对齐Isaac Sim夹爪附着点（356ed16）**
  - 评分：6/10
  - 一句话总结：在 Newton 后端为 Isaac Sim 夹爪的附着点放置吸盘，打通跨后端夹爪资产对齐。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/356ed16b8f183862b580468c61b37e659ebc14f9
  - 变更规模：+240 -61
  - 提交者：ooctipus
  - 解决的问题：Newton 吸盘与 Isaac Sim 夹爪附着点位置不一致，导致跨后端抓取任务行为差异。
  - 产品启示：跨后端资产语义对齐是 Newton 生态可用的前提，需持续建立 Isaac Sim 与 Newton 之间的资产映射规范。

- **7/10-Trail（7a65afd）**
  - 评分：7/10
  - 一句话总结：新增 Trail 地形功能，带来大规模地形代码与文档扩展。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/7a65afdd78dd9c696fc7e9840c08cc8f4ced0005
  - 变更规模：+2577 -13
  - 提交者：Fabian Jenelten
  - 解决的问题：缺少 Trail 类地形资产，限制了复杂地形训练场景的构建。
  - 产品启示：地形库扩展直接提升训练场景多样性，应同步完善 API 文档与环境浏览器入口以降低使用门槛。

- **6/10-Unify Newton solver monitoring and diagnostics（b47385e）**
  - 评分：6/10
  - 一句话总结：统一 Newton 求解器的监控与诊断接口，并补充扩展求解器与调参文档。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/b47385e31eae16db7cf3e233418be542d632dd7b
  - 变更规模：+348 -164
  - 提交者：ooctipus
  - 解决的问题：Newton 求解器监控与诊断分散、缺乏统一可观测接口，调参与问题定位困难。
  - 产品启示：可观测性是多求解器后端成熟的关键，统一监控接口有助于降低用户调参成本并支撑性能回归分析。

### ⚡️ 性能/架构优化

- **6/10-Bump Warp to 1.20.1 for deterministic camera rendering（08aaa44）**
  - 评分：6/10
  - 一句话总结：将 Warp 升级至 1.20.1，以保证相机渲染的确定性。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/08aaa440ccb99b06a2ef604278c49e9456756941
  - 变更规模：+7 -7
  - 提交者：Kelly Guo
  - 解决的问题：相机渲染结果不确定，影响复现性与基准对比可信度。
  - 产品启示：确定性渲染是性能基准与回归监控的基础，依赖版本锁定应服务于可复现性目标。

- **7/10-Remove obsolete Kit and solver compatibility code from Newton Subpackage（e042942）**
  - 评分：7/10
  - 一句话总结：移除 Newton 子包中过时的 Kit 与求解器兼容代码，大幅精简实现。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/e042942bc50cdda384d570f2c795044dda477f40
  - 变更规模：+111 -640
  - 提交者：Mustafa H
  - 解决的问题：Newton 子包残留过时兼容层，增加维护负担并可能掩盖 API 语义差异。
  - 产品启示：后端成熟化需要主动清理历史兼容代码，但应通过 changelog 与迁移说明管理破坏性影响。

- **6/10-Drop the isaacsim extra so the Newton viewer gets imgui-bundle 1.93.101（5bc66ec）**
  - 评分：6/10
  - 一句话总结：移除 isaacsim extra 依赖，使 Newton 查看器可使用 imgui-bundle 1.93.101。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/5bc66ecbb855a5e84038cc25211bb072f796dd8e
  - 变更规模：+253 -1397
  - 提交者：ooctipus
  - 解决的问题：isaacsim extra 锁定旧版 imgui-bundle，阻碍 Newton 查看器依赖升级。
  - 产品启示：依赖解耦可释放可视化栈升级空间，但需同步调整 CI、wheel 与安全依赖检查流程。

### 🐛 Bug修复 / 其他

- **7/10-Fix Newton root state for world-jointed articulations（41eeb38）**
  - 评分：7/10
  - 一句话总结：修复世界关节 articulation 在 Newton 后端下的根状态计算错误。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/41eeb382e22f195d84ecc447c31c989cbaf67f6b
  - 变更规模：+199 -53
  - 提交者：c1oud
  - 解决的问题：世界关节 articulation 的根状态不正确，影响事件处理与物理状态一致性。
  - 产品启示：跨后端物理语义一致性是隐性回归高发区，需针对关节类型补充专项测试与回归用例。

---

### [NVIDIA/warp] 具身智能周报

#### 📊 提交分析
- 本周总提交: 33 条
- 高价值提交（≥6分）: 5 条
- 代码更新规模: +12480 / -1881 行
- 主要贡献者: Eric Shi, Alec Jacobson, Christopher Crouzet

## 🧭 趋势点评

本周高价值提交延续了仓库“性能工程与数值能力并行推进”的长期主线：FEM 无矩阵节点遍历的 sum factorization 加速（GH-2359）与混合精度 Krylov 求解器接入 FSAI 预条件器（GH-2451）直接呼应基线中 FEM/稀疏线性代数持续优化的方向；解析最近点查询 API（GH-2360）则延续了 warp.geometry 空间查询能力扩充与 ASV 基准同步建设的趋势。与此同时，APIC 捕获保存失败处理（GH-2134）与捕获内建调用目标哈希（GH-2019）属于运行时/代码生成正确性加固，与基线中“APIC 图捕获与内存生命周期管理是高风险区、需持续修复”的判断一致。整体看，本周更新未偏离长期趋势，而是集中在 FEM 性能、稀疏求解器能力、几何查询 API 与捕获/代码生成稳健性四条既有主线上，且新功能提交均附带基准或测试，符合仓库“优化与回归验证配套”的工程治理特征。

## 🔍 关键更新解析

### 🚀 新功能/特性

8/10-Add analytic closest-point queries for points, segments and triangles [GH-2360]（42409b9）
  - 评分：8/10
  - 一句话总结：为点、线段与三角形新增解析最近点查询 API，并配套 ASV 基准与文档。
  - 链接：https://github.com/NVIDIA/warp/commit/42409b995014ced66f5a7427c20786335638d599
  - 变更规模：+1096 -0
  - 提交者：Alec Jacobson
  - 解决的问题：此前几何模块缺少点/线段/三角形之间最近点的解析查询能力，用户需自行实现或依赖数值近似，影响碰撞检测、距离场与空间查询类负载的精度与效率。
  - 产品启示：解析查询 API 可直接服务机器人碰撞检测、接触生成与几何约束求解等具身智能高频场景；配套 ASV 基准表明该能力被纳入性能回归门禁，后续可向更多图元组合与 BVH 加速查询扩展。

6/10-Allow mixed-precision `KrylovSolve` to use FSAI preconditioners [GH-2451]（f43498c）
  - 评分：6/10
  - 一句话总结：允许混合精度 KrylovSolve 使用 FSAI 预条件器，扩展稀疏求解器的精度/性能组合。
  - 链接：https://github.com/NVIDIA/warp/commit/f43498cefc01997ad8ad761b873b81495c9121d6
  - 变更规模：+175 -15
  - 提交者：Alec Jacobson
  - 解决的问题：混合精度 Krylov 求解路径此前无法搭配 FSAI 预条件器，限制了在保持低精度计算吞吐的同时改善收敛性的能力。
  - 产品启示：为 FEM/稀疏求解负载提供更灵活的精度-收敛权衡，有助于在训练与仿真中降低求解成本；与基线中 CG/CR restart、block-Jacobi 等求解器增强形成连续演进，后续可关注多右端项基准（cg_multi_rhs）上的实际收益。

### ⚡️ 性能/架构优化

9/10-Speed up the matrix-free FEM node pass with sum factorization (GH-2359)（0e2fc89）
  - 评分：9/10
  - 一句话总结：以 sum factorization 加速无矩阵 FEM 节点遍历，覆盖 matrix_free、tensor 与立方体形函数路径。
  - 链接：https://github.com/NVIDIA/warp/commit/0e2fc891bb8248e575014e2dd8c85d095d0dd31d
  - 变更规模：+566 -4
  - 提交者：Debyte404
  - 解决的问题：无矩阵 FEM 节点 pass 在高阶单元上计算开销大，逐节点张量收缩未利用可分离结构，成为 FEM 仿真吞吐瓶颈。
  - 产品启示：sum factorization 是基线中 FEM 性能主线的核心延续（与 GH-2359 dispatch assembly、matrix-free 集成优化同源），可显著降低高阶单元仿真成本，对软体/可变形体仿真与物理强化学习负载有直接吞吐价值；后续应关注其向更高阶单元与 GPU 端装配的扩展及 ASV 回归覆盖。

### 🐛 Bug修复 / 其他

6/10-Fix API Capture save failure handling [GH-2134]（3a214a0）
  - 评分：6/10
  - 一句话总结：修复 APIC 捕获保存失败时的错误处理路径，并补充 APIC 与 APIC mesh 测试。
  - 链接：https://github.com/NVIDIA/warp/commit/3a214a0b050aab32a8807759a51f00f77dab7f37
  - 变更规模：+196 -29
  - 提交者：Nicolas Capens
  - 解决的问题：APIC 捕获保存失败时处理不当，可能导致状态不一致或错误未被正确上报，影响图捕获与回放流程的可靠性。
  - 产品启示：APIC/graph capture 与内存池状态耦合较深，是基线明确标注的高风险区；此类失败处理加固可提升捕获流程在异常场景下的可诊断性与稳定性，对依赖图捕获降低启动开销的训练/推理管线尤为重要。

6/10-Hash the built-in that a captured host function or Python built-in calls [GH-2019]（3d47c20）
  - 评分：6/10
  - 一句话总结：对被捕获主机函数或 Python 内建所调用的内建目标进行哈希，纳入代码生成唯一性判定。
  - 链接：https://github.com/NVIDIA/warp/commit/3d47c2037c3a92977e60de909a3d7bb001a61963
  - 变更规模：+232 -6
  - 提交者：Christopher Crouzet
  - 解决的问题：捕获的主机函数/Python 内建调用目标未被纳入哈希，可能导致不同调用目标生成相同模块标识，引发缓存命中错误或代码生成冲突。
  - 产品启示：与基线中“内建调用开销优化、描述符冷启动、kernel 缓存与 mangled name 缓存”方向互补，属于代码生成正确性加固；可避免缓存身份混淆带来的隐蔽错误，对依赖模块缓存加速编译启动的负载具有稳定性价值。

---

### [RLinf/RLinf] 具身智能周报

#### 📊 提交分析
- 本周总提交: 12 条
- 高价值提交（≥6分）: 11 条
- 代码更新规模: +63827 / -9780 行
- 主要贡献者: guozhen, Andy Lin, Zengwen2001

## 🧭 趋势点评

本周高价值提交延续了仓库近半年“功能扩张为主、性能优化为辅”的主线，但在结构上出现明显偏移：FSDP 训练栈的内存与优化器效率（StreamedAdamW、Muon 复合优化器、激活 CPU 卸载、选择性梯度检查点）集中落地，与基线中 2026-11 至 2026-12 的性能优化密集期高度一致，说明项目正把此前分散的显存治理实验收敛为可配置的正式能力；同时调度器动态扩缩容与故障恢复、统一 CLI、Cosmos3 NFT+SGLang rollout 等提交，把能力边界从“单训练引擎优化”推向“平台级编排与运维”，这是对基线中跨节点 SGLang server、session server、weight reshard 等系统侧工作的自然延伸。偏离之处在于：本周新功能提交的体量显著放大（Cosmos3 单提交 +20233 行、调度器 +13956 行、CLI +12511 行），而基线中占比约 28% 的修复类提交本周仅有一条动态批归一化修复，性能/优化类提交也以“新功能形态”出现而非独立 perf 提交，意味着性能收益仍缺乏统一基准度量，且大规模新增代码会进一步抬高多后端、多引擎并存下的维护与回归成本。

## 🔍 关键更新解析

### 🚀 新功能/特性

9/10-feat(cosmos3): add NFT training with SGLang rollout (#1937)（5f0fa97）
  - 评分：9/10
  - 一句话总结：为 Cosmos3 接入 NFT 训练流程并打通 SGLang rollout 后端，形成从训练到推理采样的完整闭环。
  - 链接：https://github.com/RLinf/RLinf/commit/5f0fa979a9da2e75e73cc0f50c112f6ab8528954
  - 变更规模：+20233 -6151
  - 提交者：Zengwen2001
  - 解决的问题：此前 Cosmos3 仅有 SFT/评测路径，缺少 NFT 训练与 SGLang rollout 的联合支持，无法在统一框架内完成扩散类模型的 RL 训练闭环。
  - 产品启示：把“模型族 + 训练算法 + rollout 后端”打包成可复用配方，是平台化扩张的关键动作；但单提交两万行量级也提示需要配套的端到端回归与性能基线，避免新模型族成为维护孤岛。

9/10-feat(scheduler): add dynamic worker scaling and fault recovery (#2068)（7faf0ce）
  - 评分：9/10
  - 一句话总结：调度器支持 worker 动态扩缩容与故障恢复，提升长时训练任务的弹性与容错能力。
  - 链接：https://github.com/RLinf/RLinf/commit/7faf0ce46b39a4484cad272d427c307825ca63a5
  - 变更规模：+13956 -646
  - 提交者：Andy Lin
  - 解决的问题：固定 worker 拓扑下，节点故障或负载波动会导致任务中断或资源浪费，缺少运行时弹性调整与自动恢复机制。
  - 产品启示：调度层弹性是具身智能长时训练与多任务并发的刚需；配套新增 scheduler-tests 工作流说明该能力需要独立测试矩阵支撑，后续应关注故障注入场景的覆盖度。

9/10-feat(fsdp): add host-resident FP32 StreamedAdamW optimizer (#1995)（718d0aa）
  - 评分：9/10
  - 一句话总结：新增主机驻留 FP32 的 StreamedAdamW 优化器，将优化器状态放到主机内存以压低 GPU 显存峰值。
  - 链接：https://github.com/RLinf/RLinf/commit/718d0aa7531cbcc493915f319cccf4f0d2569226
  - 变更规模：+1485 -103
  - 提交者：guozhen
  - 解决的问题：大模型 RL 训练中 AdamW 优化器状态占用大量显存，限制了可训练模型规模与 batch 大小。
  - 产品启示：以主机内存换显存是当前显存瓶颈下的高杠杆手段，但需关注 PCIe 带宽与数值精度对收敛的影响，建议补充吞吐与收敛性对比数据。

8/10-feat(cli): add unified rlinf CLI and adapt e2e tests (#1916)（0c605df）
  - 评分：8/10
  - 一句话总结：引入统一的 `rlinf` 命令行入口并适配端到端测试，收敛此前分散的启动与配置方式。
  - 链接：https://github.com/RLinf/RLinf/commit/0c605dfbea0b23d013163b3d8e64c00e6b4a3fd2
  - 变更规模：+12511 -2189
  - 提交者：Andy Lin
  - 解决的问题：多引擎、多示例配置下用户需记忆大量脚本与参数组合，入口不统一导致上手成本高、e2e 测试难以复用。
  - 产品启示：统一 CLI 是平台从“研究代码库”走向“可用产品”的分水岭；同时应提供旧脚本的迁移指引，避免基线中已提示的配置迁移成本问题。

8/10-feat(fsdp): add activation CPU offload with pinned pool (#1996)（7a15069）
  - 评分：8/10
  - 一句话总结：新增带固定内存池的激活值 CPU 卸载能力，进一步释放 GPU 显存用于更大模型或更大 batch。
  - 链接：https://github.com/RLinf/RLinf/commit/7a150695fb9a8b7750a316a408c0c9c7f76f8d47
  - 变更规模：+1714 -0
  - 提交者：guozhen
  - 解决的问题：激活值在长序列与大 batch 下成为显存主要占用之一，缺少可控的 CPU 卸载与高效 pinned 内存复用机制。
  - 产品启示：pinned pool 设计说明团队已意识到卸载路径的拷贝开销问题；该能力与 StreamedAdamW、选择性检查点共同构成显存治理工具箱，应统一文档化其组合使用建议。

8/10-feat(fsdp): add FSDP2 Muon and composite optimizer (#2047)（1776730）
  - 评分：8/10
  - 一句话总结：为 FSDP2 新增 Muon 优化器及复合优化器支持，扩展可用优化器族与参数分组策略。
  - 链接：https://github.com/RLinf/RLinf/commit/17767306bf4c4d9874264610263178f7b4017013
  - 变更规模：+1271 -95
  - 提交者：guozhen
  - 解决的问题：FSDP2 路径此前优化器选择有限，无法对不同类型的参数（如矩阵参数与其余参数）采用差异化优化策略。
  - 产品启示：复合优化器为后续按参数类型定制更新规则打开空间，但需明确与现有 checkpoint、权重同步及精度语义的兼容性。

7/10-feat(fsdp): add selective gradient checkpointing ratio (#2085)（56b85bb）
  - 评分：7/10
  - 一句话总结：新增可配置的选择性梯度检查点比例，在显存占用与重算开销之间提供连续可调的权衡旋钮。
  - 链接：https://github.com/RLinf/RLinf/commit/56b85bbc7ae87089d6b10e73552a038c8273feb1
  - 变更规模：+313 -19
  - 提交者：guozhen
  - 解决的问题：原有梯度检查点只有全开/全关的粗粒度选择，难以在显存紧张与算力受限场景间精细平衡。
  - 产品启示：把内存-算力权衡暴露为配置项而非硬编码策略，能让同一套 FSDP 配置覆盖更多硬件与模型规模，降低用户调参门槛。

7/10-feat(realworld): add UR5e collection and OpenPI SFT eval (#1815)（d5de8fb）
  - 评分：7/10
  - 一句话总结：新增 UR5e 真机数据采集与 OpenPI SFT 评测流程，扩展真实机器人工作流覆盖的硬件型号。
  - 链接：https://github.com/RLinf/RLinf/commit/d5de8fb06259c5b45a243bdd27229b55ca4593c9
  - 变更规模：+3958 -32
  - 提交者：Harold Lu
  - 解决的问题：真机采集与评测此前主要围绕 Franka 等平台，UR5e 用户缺少开箱即用的采集与 SFT 评测路径。
  - 产品启示：真机工作流的可复制性直接决定平台在具身社区的采纳度；每新增一种机械臂都应同步文档与 e2e 测试，避免形成“示例孤岛”。

7/10-feat(embodiment): add OpenWAM SFT support (#1597)（8a2e808）
  - 评分：7/10
  - 一句话总结：新增 OpenWAM 模型的 SFT 支持，并同步接入 CI 与 SFT e2e 测试及 Docker 镜像。
  - 链接：https://github.com/RLinf/RLinf/commit/8a2e808eb35351e9cecb2ca9eed15952b395d29e
  - 变更规模：+3655 -13
  - 提交者：Jiaqi Liang
  - 解决的问题：OpenWAM 模型缺少在 RLinf 内的标准 SFT 训练与评测入口，用户需自行拼装数据与配置。
  - 产品启示：新模型接入同时补齐 CI、e2e 与镜像，是值得推广的“完整接入模板”，可降低后续模型族扩张的回归风险。

### ⚡️ 性能/架构优化

6/10-refactor(algorithms): unify clip_ratio_c and PPO clipping across actors (#2057)（e33a868）
  - 评分：6/10
  - 一句话总结：统一各 actor 实现中的 `clip_ratio_c` 与 PPO 裁剪配置语义，消除跨引擎配置歧义。
  - 链接：https://github.com/RLinf/RLinf/commit/e33a868ebc811bc36a9505f7ef1f03d1ec3c2ff3
  - 变更规模：+1008 -261
  - 提交者：guozhen
  - 解决的问题：不同 actor 对 PPO 裁剪参数的解释与默认值不一致，导致同一配置在不同引擎下行为漂移、实验难以复现。
  - 产品启示：多引擎并存下，配置语义统一比单点性能优化更能降低用户认知成本；此类重构应配套配置迁移说明与文档同步。

### 🐛 Bug修复 / 其他

7/10-fix(actor): unify dynamic-batch loss and metric normalization (#2061)（b552787）
  - 评分：7/10
  - 一句话总结：统一动态批场景下的损失与指标归一化口径，修正不同 batch 组成下的统计偏差。
  - 链接：https://github.com/RLinf/RLinf/commit/b5527871e8c46c2e1b8331d6aa2a7563f3bffe91
  - 变更规模：+3721 -269
  - 提交者：Yuchen Yan
  - 解决的问题：动态批处理下 loss 与指标按不同分母归一化，导致训练信号与监控指标不一致，影响算法对比与调参判断。
  - 产品启示：动态批是提升吞吐的常用手段，但归一化口径不统一会污染实验结论；建议将归一化规则写入算法参考文档并纳入回归测试。

---


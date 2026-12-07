# 具身智能周报 (2026年12月07日 09:15:54)

- 统计窗口: 2026-11-30 09:12:18 +0800 至 2026-12-07 09:15:54 +0800（左闭右开）

## 行业风向总览

本周具身智能行业风向呈现“物理引擎深水区攻坚、训练框架抽象化收敛、多后端一致性承压”三条主线。技术焦点上，MuJoCo 以 117 条提交推进引擎内核性能与可变形体扩展，凸包边 SoA 打包同时落地 C 引擎与 Warp 后端，形成 CPU/GPU 协同优化范式；IPC 连续碰撞宽相与 flex 候选过滤持续优化，软体与连续碰撞成为新投入重心；新增原始 NoSlip 求解器选项扩展接触语义。IsaacLab 完成渲染栈最终收敛，移除 Isaac RTX 相机渲染器并默认 OVRTX/OvPhysX，同时大规模清理 Kit-only 测试推进 kitless 轻量化。Warp 侧重正确性治理，新增 64 位启动索引突破大规模仿真上限，并集中修复 Tape、FEM 几何查询与图捕获回调生命周期。RLinf 泛化 policy loss 与 advantage hooks 算法抽象层，新增 RoboDojo/RoboLab 异构环境与 ARX5 真机支持，并以分块 LM head 降低显存。

合成数据方面，本周无直接合成数据管线更新，但 MuJoCo 软体+连续碰撞高保真仿真、IsaacLab 渲染栈统一与 RLinf 异构环境扩展，均为高质量仿真数据生成奠定物理与渲染基础。

产品经理需关注：一是求解器语义变更（NoSlip opt-in）与相机捕获路径收紧等破坏性接口调整，需提前规划迁移；二是多后端（PyTorch/JAX、CPU/GPU、Newton/PhysX）行为一致性回归风险持续释放，跨后端可复现性应纳入验收标准；三是训练侧显存与吞吐治理正从零散修补转向接口级系统治理，更大模型与更长轨迹训练扩展窗口打开。

---

## 各仓库详细分析

### [mujocolab/mjlab] 本周无高价值更新（≥6分）。

#### 📊 提交分析
- 本周总提交: 1 条
- 高价值提交: 0 条
- 代码更新规模: +1 / -1 行
- 主要贡献者: Nathan

#### 🧭 趋势点评
本周共有 1 条常规提交，主要涉及代码维护与小幅优化，无值得重点关注的功能或性能更新。


---

### [google-deepmind/mujoco] 具身智能周报

#### 📊 提交分析
- 本周总提交: 117 条
- 高价值提交（≥6分）: 9 条
- 代码更新规模: +66982 / -10769 行
- 主要贡献者: Yuval Tassa, Alessio Quaglino, Matija Kecman

## 🧭 趋势点评
本周更新高度延续了仓库基线中“引擎内核性能攻坚 + 可变形体物理扩展 + 多后端生态整合”三条主线，并进一步向 GPU/Warp 后端与 IPC 连续碰撞倾斜：一方面，凸包边块 SoA 打包同时落地 C 引擎（mjModel SIMD 爬山）与 MuJoCo Warp（4-wide 向量化），体现 CPU/GPU 双后端协同优化的成熟范式；另一方面，IPC 连续碰撞宽相与 flex 候选过滤的连续优化、插值 flex 在 IPC 模式下的支持，说明软体与连续碰撞正成为新的投入重心。同时，primal NoSlip 这类求解器语义级新选项与肌腱 armature、椭圆锥 QCQP、无执行器重力补偿等缺陷修复并行，反映出在密集功能迭代中仍保持对物理正确性与数值鲁棒性的高投入，与基线“功能扩张同时偿还技术债”的判断一致，但也印证了求解器语义变更带来的兼容性与回归风险。

## 🔍 关键更新解析

### 🚀 新功能/特性
- **9/10-新增原始NoSlip求解器选项（c571a98）**
  - 一句话总结：为 Newton 与 CG 求解器新增 opt-in 的原始 NoSlip 可行性选项（mjENBL_PRIMALNOSLIP），大幅扩展接触求解语义。
  - 链接：https://github.com/google-deepmind/mujoco/commit/c571a981a6549447924cde0926f028b065726a44
  - 变更规模：+2891 -308
  - 提交者：Yuval Tassa
  - 解决的问题：原有求解器缺乏可选的原始空间 NoSlip 处理，难以在需要严格无滑移约束的场景下获得更稳定的接触行为。
  - 产品启示：为接触稳定性要求高的抓取、足式落地等场景提供可配置的高保真求解路径，但作为 opt-in 语义变更需在文档与迁移指引中明确其与默认行为的差异。
- **8/10-IPC接触模式支持插值flex（48eb564）**
  - 一句话总结：在 IPC 连续碰撞接触模式下支持插值 flex，使可变形体可与 IPC 管线协同仿真。
  - 链接：https://github.com/google-deepmind/mujoco/commit/48eb56408f56b8dcc7b3851812c4a4015743b335
  - 变更规模：+1880 -159
  - 提交者：Alessio Quaglino
  - 解决的问题：此前 IPC 接触模式无法处理插值 flex，限制了软体在连续碰撞高保真场景中的可用性。
  - 产品启示：强化了软体 + 连续碰撞的物理表达能力，为高精度可变形体仿真（如线缆、软组织）落地铺路，需关注其与既有 flex 管线的数值一致性。
- **7/10-在mjModel中打包4宽凸包边块供SIMD（6c84be2）**
  - 一句话总结：在 mjModel 中打包 4-wide SoA 凸包边块，为 SIMD 爬山提供数据布局基础。
  - 链接：https://github.com/google-deepmind/mujoco/commit/6c84be2ee9c6ca2d3ab36b7be2adc633a8cfc1f8
  - 变更规模：+421 -28
  - 提交者：Yuval Tassa
  - 解决的问题：原有凸包边数据布局不利于 SIMD 向量化爬山，限制了凸碰撞查询的吞吐。
  - 产品启示：模型层数据布局的改动是性能优化的结构性前提，同时涉及 mjmodel.h 与 introspect 结构，需保证 Python 绑定与序列化兼容。

### ⚡️ 性能/架构优化
- **7/10-MuJoCo Warp网格支持采用4宽SoA凸包边块（5d3f30f）**
  - 一句话总结：在 MuJoCo Warp 网格碰撞中采用 4-wide SoA 凸包边块，实现 GPU 侧凸包查询向量化加速。
  - 链接：https://github.com/google-deepmind/mujoco/commit/5d3f30f2f164a5049f02c9e5840922feae171512
  - 变更规模：+248 -49
  - 提交者：Yuval Tassa
  - 解决的问题：Warp 后端凸包边处理未充分利用 SoA 向量化，网格碰撞吞吐受限。
  - 产品启示：与 C 引擎侧 mjModel 打包形成 CPU/GPU 协同优化闭环，强化强化学习训练吞吐这一核心指标。
- **7/10-优化IPC连续碰撞宽相mjc_candidates（77deeae）**
  - 一句话总结：优化 IPC 连续碰撞宽相候选筛选，显著降低宽相开销。
  - 链接：https://github.com/google-deepmind/mujoco/commit/77deeae4a8d49e532375c356508a82c0522c7670
  - 变更规模：+909 -378
  - 提交者：Alessio Quaglino
  - 解决的问题：IPC 连续碰撞宽相在大规模场景下候选生成成本高，成为性能瓶颈。
  - 产品启示：连续碰撞宽相优化直接作用于 IPC 主循环热点，配合基准可形成可度量的性能收益闭环。
- **6/10-加速mjc_candidates中的BVH遍历与flex-flex候选过滤（73a565f）**
  - 一句话总结：加速连续碰撞候选生成中的 BVH 遍历与 flex-flex 候选过滤。
  - 链接：https://github.com/google-deepmind/mujoco/commit/73a565f63770a44e19c31368a5b43df49e78011b
  - 变更规模：+198 -102
  - 提交者：Alessio Quaglino
  - 解决的问题：BVH 遍历与 flex-flex 候选过滤在连续碰撞中开销偏高，影响软体场景性能。
  - 产品启示：与 IPC 宽相优化形成连续碰撞性能组合拳，需持续基准看护以防后续功能迭代侵蚀收益。

### 🐛 Bug修复 / 其他
- **6/10-修复无执行器重力补偿与动能传感器滞后（39d2eb2）**
  - 一句话总结：修复无执行器情形下的执行器级重力补偿，以及 e_kinetic 传感器滞后问题。
  - 链接：https://github.com/google-deepmind/mujoco/commit/39d2eb2a9f234f94fb9378ebcebe46bacf16551e
  - 变更规模：+109 -20
  - 提交者：Yuval Tassa
  - 解决的问题：无执行器时重力补偿逻辑错误，且动能传感器读数滞后于实际状态。
  - 产品启示：涉及 forward/inverse 引擎核心路径，修复提升控制与传感一致性，需关注对既有模型行为的细微影响。
- **6/10-修复三个肌腱armature缺陷（d6f805f）**
  - 一句话总结：修复三处肌腱 armature 相关缺陷，并同步到 MJX 与 Warp 后端。
  - 链接：https://github.com/google-deepmind/mujoco/commit/d6f805fc5ccf3e72d9bb90d71b4742fd921f86d0
  - 变更规模：+616 -94
  - 提交者：Yuval Tassa
  - 解决的问题：肌腱 armature 计算存在三处错误，影响含肌腱模型的动力学正确性。
  - 产品启示：C 引擎与 MJX/Warp 同步修复体现多后端语义一致性维护成本，也凸显肌腱系统正确性的重要性。
- **6/10-修复椭圆锥QCQP病态接触停滞（e966075）**
  - 一句话总结：修复椭圆锥 QCQP 在病态缩放接触下停滞不收敛的问题。
  - 链接：https://github.com/google-deepmind/mujoco/commit/e96607583bb83807d74b74da1b792cb19e402cde
  - 变更规模：+328 -69
  - 提交者：Yuval Tassa
  - 解决的问题：病态缩放的接触会导致椭圆锥 QCQP 求解停滞，影响接触求解鲁棒性。
  - 产品启示：直接针对数值鲁棒性隐患，与基线中“数值内核鲁棒性风险”判断呼应，需配套回归测试防止复发。

---

### [isaac-sim/IsaacLab] 具身智能周报

#### 📊 提交分析
- 本周总提交: 86 条
- 高价值提交（≥6分）: 7 条
- 代码更新规模: +21973 / -36380 行
- 主要贡献者: Mustafa H, hujc, Kelly Guo

## 🧭 趋势点评

本周高价值提交延续了仓库“性能优先、后端多元化、工程化收敛”的长期主线，并进一步向“渲染栈最终收敛”与“核心子包重构收尾”推进：`95c3aab` 移除 Isaac RTX 相机渲染器并默认 OVRTX/OvPhysX，正是基线中 12 月渲染栈收敛趋势的落地；`60672c8` 大规模删除 Kit-only 测试与退役 CI 工作流（-24741 行），呼应了 kitless 轻量化运行模式与 CI 效率优化的长期方向；`54859ac`、`061fa8b`、`b27d099` 则延续了缓冲区加速、克隆视图路径与集合回调等核心子包 3.0 重构后的稳定性修复。同时 `3da3d4c` 要求相机捕获由调用方提供路径、`56d1043` 为 Newton 可视化器新增跟踪相机，属于对相机/可视化抽象接口的主动调整，带有一定破坏性，偏离了此前以“兼容层与迁移指南为主”的收敛预期，提示后端切换期的 API 行为一致性风险仍在释放。

## 🔍 关键更新解析

### 🚀 新功能/特性

9/10-Remove the Isaac RTX camera renderer and default to OVRTX and OvPhysX (#9428)（95c3aab）
  - 评分：9/10
  - 一句话总结：移除 Isaac RTX 相机渲染器，将默认渲染路径切换为 OVRTX 与 OvPhysX。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/95c3aab534abcb2b0b2b54c11cf06d151acf7c7b
  - 变更规模：+303 -2255
  - 提交者：Alex Temirov
  - 解决的问题：消除旧 Isaac RTX 相机渲染器与新 OVRTX 渲染栈并存的冗余路径，统一相机渲染默认行为。
  - 产品启示：渲染栈完成最终收敛，用户需按 OVRTX 语义迁移相机配置；文档与示例图同步更新，降低切换成本。

7/10-Add a tracking camera to the Newton visualizer (#9050)（56d1043）
  - 评分：7/10
  - 一句话总结：为 Newton 可视化器新增跟踪相机能力。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/56d104355c91b8fecafde5f060761e7f30a0121b
  - 变更规模：+1746 -130
  - 提交者：matthewtrepte
  - 解决的问题：Newton 后端可视化缺乏跟随目标的相机视角，影响调试与视频录制体验。
  - 产品启示：补齐 Newton 可视化生态，配合录制视频与流式相机视图文档，提升多后端调试一致性。

6/10-Require caller-supplied paths for camera captures (#9431)（3da3d4c）
  - 评分：6/10
  - 一句话总结：相机捕获改为必须由调用方显式提供输出路径。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/3da3d4cf59c079234161817bc86c6791c488de9d
  - 变更规模：+96 -74
  - 提交者：Piotr Barejko
  - 解决的问题：避免渲染器内部隐式生成/管理捕获路径带来的不确定性与资源归属模糊。
  - 产品启示：属于接口契约收紧的破坏性变更，需在迁移指南中明确调用方职责，影响依赖默认路径的相机采集脚本。

### ⚡️ 性能/架构优化

7/10-Fix collection deletion callbacks and COM caches, and speed up buffers (#9421)（54859ac）
  - 评分：7/10
  - 一句话总结：修复集合删除回调与 COM 缓存问题，并加速缓冲区操作。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/54859ac1c0ab6c17c2d3f4bde3852190675938c0
  - 变更规模：+195 -81
  - 提交者：Mustafa H
  - 解决的问题：集合删除回调失效与质心缓存陈旧导致的错误，以及缓冲区路径的性能开销。
  - 产品启示：延续核心子包 3.0 重构后的收尾修复，兼顾正确性与性能，降低大规模并行仿真的单位成本。

6/10-Remove Kit-only tests, shader-cache plumbing, and retired CI workflows (#9400)（60672c8）
  - 评分：6/10
  - 一句话总结：移除仅依赖 Kit 的测试、shader 缓存管线与已退役 CI 工作流。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/60672c8b8325da6e38a0b628f759d04a8e1a67e3
  - 变更规模：+1315 -24741
  - 提交者：Ege Sekkin
  - 解决的问题：清理 kitless 化后遗留的 Kit 专属测试与冗余 CI 配置，减少维护面与 CI 资源浪费。
  - 产品启示：大幅净删除代码，推进无 Kit 依赖的轻量化运行模式；需确认下游仍依赖旧 CI 工作流的团队完成迁移。

### 🐛 Bug修复 / 其他

6/10-Resolve contact filter bodies and cloned view paths (#8642)（061fa8b）
  - 评分：6/10
  - 一句话总结：修复接触过滤体解析与克隆视图路径问题。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/061fa8bd3be5c2a51e76158bd9c8fcfec62dc47d
  - 变更规模：+212 -199
  - 提交者：Zeng Qingcheng
  - 解决的问题：接触传感器在克隆视图路径下过滤体解析不正确，影响接触检测准确性。
  - 产品启示：克隆与视图路径代数化重构后的关键正确性修复，保障接触传感器在多环境克隆场景下的行为一致。

6/10-Fix stale joint offsets, Newton gravity drift and indexed curriculum addresses (#9404)（b27d099）
  - 评分：6/10
  - 一句话总结：修复关节偏移陈旧、Newton 重力漂移与索引化课程地址错误。
  - 链接：https://github.com/isaac-sim/IsaacLab/commit/b27d0998fdfc71da3ae8f6951338f224a40ed8e2
  - 变更规模：+256 -152
  - 提交者：Mustafa H
  - 解决的问题：关节动作偏移未及时更新、Newton 后端重力漂移以及课程学习索引地址错位。
  - 产品启示：跨动作、物理后端与课程 MDP 的多点修复，反映后端切换期行为一致性风险，需以回归测试固化。

---

### [NVIDIA/warp] 具身智能周报

#### 📊 提交分析
- 本周总提交: 13 条
- 高价值提交（≥6分）: 7 条
- 代码更新规模: +4039 / -1865 行
- 主要贡献者: Eric Shi, Gilles Daviet, Eric Heiden

## 🧭 趋势点评
本周高价值提交延续了仓库“稳定性治理与底层性能并行”的长期主线，但重心明显偏向正确性修复：Tape 残留记录、FEM 最近点距离、捕获常量哈希、CPU 索引 Fabric 拷贝等均属自动微分、几何查询与内存/编译路径的缺陷修补，与基线中“图捕获与内存管理趋于成熟、稀疏/FEM 数值内核精度与性能并重”的判断高度一致。同时，`wp.tid_linear()` 的 64 位启动索引与条件图回调分配保留，分别对应基线预测的“大规模仿真基础能力”和“图捕获能力继续补全”两个方向；FEM 积分规则改进则延续了 9 月以来 FEM/BSR 性能与数值稳健性同步推进的态势。整体看，本周未出现偏离趋势的新方向，而是对既有演进路线中高风险区域（Tape、图捕获、FEM 几何、编译常量）的集中加固。

## 🔍 关键更新解析

### 🚀 新功能/特性
9/10-Add wp.tid_linear() for 64-bit launch indexing [GH-2389]（e5dc229）
  - 评分：9/10
  - 一句话总结：新增 64 位线性启动索引 API，突破 32 位网格索引范围限制。
  - 链接：https://github.com/NVIDIA/warp/commit/e5dc2299e439708ec65529dffb08bba7554954b3
  - 变更规模：+339 -93
  - 提交者：Eric Shi
  - 解决的问题：原有启动索引受 32 位范围约束，无法支撑超大规模网格与高分辨率仿真。
  - 产品启示：这是面向大规模仿真的基础能力扩展，配合文档与限制说明同步更新，为高分辨率网格类机器人/物理仿真负载打开上限，属于高价值 API 增量。

8/10-Retain conditional graph callback allocations [GH-2269]（ebc394d）
  - 评分：8/10
  - 一句话总结：在条件图捕获中保留回调分配，避免回调内存被提前释放导致的图重放异常。
  - 链接：https://github.com/NVIDIA/warp/commit/ebc394da436cd0bbadedd5c7cabc40d4bac7e901
  - 变更规模：+1595 -783
  - 提交者：Maximilian Krause
  - 解决的问题：条件子图捕获场景下回调分配的生命周期管理不完善，易引发图重放时的内存失效问题。
  - 产品启示：CUDA Graph/条件图是长时仿真与训练回放的关键路径，此类加固直接提升 APIC、稀疏等图捕获负载的可靠性，应作为图捕获能力补全的重点持续投入。

### ⚡️ 性能/架构优化
6/10-Use per-axis Duffy rules and sample simplex bounds directly [GH-2459]（115f6ea）
  - 评分：6/10
  - 一句话总结：改用逐轴 Duffy 积分规则并直接采样单纯形边界，改进 FEM 积分精度与效率。
  - 链接：https://github.com/NVIDIA/warp/commit/115f6eac5d6d4fb4b696fefe107383b62c1d2518
  - 变更规模：+108 -18
  - 提交者：Gilles Daviet
  - 解决的问题：原有 FEM 积分规则在变形几何与单纯形边界采样上存在精度/效率不足。
  - 产品启示：延续 FEM 数值内核“性能与精度并重”的演进方向，对变形几何与有限元仿真负载的数值稳健性有直接收益，需配合几何测试持续验证。

### 🐛 Bug修复 / 其他
6/10-Fix stray records on wp.Tape [GH-2285]（9e3943d）
  - 评分：6/10
  - 一句话总结：修复 wp.Tape 上残留的杂散记录，保证自动微分记录的正确性。
  - 链接：https://github.com/NVIDIA/warp/commit/9e3943d0a83e876f05cf7327681daf84b0d02bd7
  - 变更规模：+84 -9
  - 提交者：Eric Heiden
  - 解决的问题：Tape 在特定场景下残留多余记录，影响梯度计算的正确性与可复现性。
  - 产品启示：自动微分正确性是强化学习与可微仿真训练的根基，此类 Tape 层修复优先级高，应配套回归测试防止复发。

6/10-Fix FEM grid side closest-point distance [GH-2477]（4dc03c3）
  - 评分：6/10
  - 一句话总结：修复 FEM 网格侧面最近点距离计算错误。
  - 链接：https://github.com/NVIDIA/warp/commit/4dc03c37297885b7848139803892ed40a66bc6e9
  - 变更规模：+183 -37
  - 提交者：Gilles Daviet
  - 解决的问题：自适应 Nanogrid 与 2D/3D 网格的侧面最近点距离计算存在偏差，影响碰撞/接触查询精度。
  - 产品启示：几何查询精度直接关系碰撞检测与接触仿真可信度，FEM 几何路径的修复需与几何测试同步加固。

6/10-Hash captured constants by type [GH-2057]（73263a4）
  - 评分：6/10
  - 一句话总结：按类型对捕获常量做哈希，修复编译常量捕获的一致性问题。
  - 链接：https://github.com/NVIDIA/warp/commit/73263a44afc14e6d0d9196095be441263c01f148
  - 变更规模：+251 -18
  - 提交者：Zach Corse
  - 解决的问题：捕获常量未按类型区分哈希，可能导致不同常量被错误合并或缓存命中异常。
  - 产品启示：编译常量与内核缓存是运行时降本的关键环节，此类修复保障缓存正确性，避免“优化引入错误”的反复循环风险。

6/10-Fix CPU indexed Fabric copies [GH-2465]（8d2017a）
  - 评分：6/10
  - 一句话总结：修复 CPU 上索引式 Fabric 数组拷贝的错误。
  - 链接：https://github.com/NVIDIA/warp/commit/8d2017a3aa3a3724430b283788c2306085e5afdf
  - 变更规模：+115 -17
  - 提交者：Eric Shi
  - 解决的问题：CPU 索引 Fabric 拷贝路径存在数据错误，影响跨设备/互操作数据一致性。
  - 产品启示：Fabric 与互操作数据路径是生态集成的薄弱环节，需持续以专项测试覆盖 CPU 侧拷贝语义。

---

### [RLinf/RLinf] 具身智能周报

#### 📊 提交分析
- 本周总提交: 16 条
- 高价值提交（≥6分）: 11 条
- 代码更新规模: +24692 / -4527 行
- 主要贡献者: sherlockcooper, guozhen, Andy Lin

## 🧭 趋势点评
本周高价值提交延续了 RLinf 在基线期确立的“多环境多模型扩张 + 算法抽象层泛化 + 训练/显存效率治理”三条主线，并进一步向纵深推进：一方面 RoboDojo/RoboLab 异构环境、ARX5 真机、DiffusionART、FSDP2 异步训练与 HTTP 网关等提交继续横向铺开生态边界，与基线中“仿真与具身平台大幅扩展”“多后端推理生态扩张”的预测方向高度吻合；另一方面 policy loss/advantage hooks 的泛化（c554a1a、db0a529）与分块 LM head 降显存（bcaf3a2）正好落在基线指出的“算法抽象层泛化”与“训练侧内存与吞吐优化将成为主线”两条预测上，说明优化投入正从零散修补转向接口级与显存级的系统性治理。略微偏离之处在于本周性能类提交仍以单点优化为主（仅 2 条），而新功能与基础设施类提交占据主导，与基线提示的“性能优化占比仅约 5.6%、功能增速快于性能验证节奏”的风险一致；同时 openpi PyTorch/JAX 对齐修复（4bea45f）也印证了多后端并行带来的正确性回归压力。

## 🔍 关键更新解析

### 🚀 新功能/特性
9/10-feat(embodiment): support RoboDojo, RoboLab, and hetero env RL (#1930)（e58534e）
  - 评分：9/10
  - 一句话总结：新增 RoboDojo、RoboLab 仿真环境与异构环境 RL 支持。
  - 链接：https://github.com/RLinf/RLinf/commit/e58534e81a02f47f7399a1ff94dbfaf3a8cee265
  - 变更规模：+4251 -723
  - 提交者：guozhen
  - 解决的问题：可评测的机器人形态与任务范围受限，缺乏异构环境并行 RL 能力。
  - 产品启示：显著拓宽仿真评测矩阵，是基线“仿真环境横向扩展”趋势的核心落地，需关注随之上升的 E2E 测试与维护成本。
8/10-feat(algorithms): generalize policy loss and aggregation hooks (#1989)（c554a1a）
  - 评分：8/10
  - 一句话总结：将策略损失与聚合钩子抽象为可复用接口，降低新 RL 算法接入成本。
  - 链接：https://github.com/RLinf/RLinf/commit/c554a1a7e8616b5070a3133a5823ea1713d607d9
  - 变更规模：+2526 -286
  - 提交者：sherlockcooper
  - 解决的问题：此前不同 RL 算法的 policy loss 与聚合逻辑耦合，新增算法需重复实现，扩展成本高。
  - 产品启示：统一算法接口后，外部贡献者可基于文档（new_algorithm.rst）快速接入新算法，强化平台可组合性与生态吸引力。
8/10-feat(diffusion): add DiffusionART support for LIBERO (#1793)（64d6d0b）
  - 评分：8/10
  - 一句话总结：为 LIBERO 新增 DiffusionART 扩散策略支持并配套文档与 CI。
  - 链接：https://github.com/RLinf/RLinf/commit/64d6d0b0804ada59898f90e72b8ca978004392e0
  - 变更规模：+3914 -438
  - 提交者：上坂 茅羽耶
  - 解决的问题：扩散类策略在 LIBERO 评测中缺乏原生支持，限制模型族覆盖。
  - 产品启示：扩展扩散模型训练评测能力，配合 README 与示例文档更新，降低用户上手扩散策略的门槛。
8/10-feat(agentic): support FSDP2 async training and session server (#1958)（836948e）
  - 评分：8/10
  - 一句话总结：新增 FSDP2 异步训练与面向 agent 轨迹的 session server。
  - 链接：https://github.com/RLinf/RLinf/commit/836948e47e954f8494216a5883befed8d55b8c46
  - 变更规模：+2048 -671
  - 提交者：sherlockcooper
  - 解决的问题：agentic 场景缺乏异步训练与轨迹会话管理基础设施，大规模 rollout 调度受限。
  - 产品启示：补齐异步 agentic 训练架构（含 session server 架构文档），支撑长轨迹与高并发 agent 训练。
7/10-feat(algorithms): generalize dynamic advantage hooks (#1977)（db0a529）
  - 评分：7/10
  - 一句话总结：泛化动态优势估计钩子，使不同优势函数可插拔复用。
  - 链接：https://github.com/RLinf/RLinf/commit/db0a529cefa2e2423d9f08adc0f52751750a02c2
  - 变更规模：+1062 -121
  - 提交者：QuanluZhang
  - 解决的问题：优势计算逻辑与具体算法绑定，难以在不同 RL 变体间复用与替换。
  - 产品启示：与 policy loss 泛化形成配套的算法抽象层，为后续 GRPO/STEAM 等算法统一接入奠定接口基础。
7/10-feat(embodied): add ARX5 SFT and evaluation support (#1869)（e8e673a）
  - 评分：7/10
  - 一句话总结：新增 ARX5 真机的 SFT 训练与评测支持。
  - 链接：https://github.com/RLinf/RLinf/commit/e8e673a665f8ef229c8d619badc4671a028a2d7a
  - 变更规模：+1994 -141
  - 提交者：lllllcccccc
  - 解决的问题：真机管线缺少 ARX5 机型的 SFT/评测闭环，sim-to-real 工具链不完整。
  - 产品启示：与 Franka/Franky 形成多机型真机覆盖，推动真实机器人与仿真评测对齐。
7/10-feat(phyai): add HTTP gateway (#1818)（162ea9c）
  - 评分：7/10
  - 一句话总结：新增 HTTP 网关，为 phyai 提供统一对外服务入口。
  - 链接：https://github.com/RLinf/RLinf/commit/162ea9cdec2eed7e2fd70c85a6af656fbb19bf45
  - 变更规模：+3751 -272
  - 提交者：xuxiaofengz
  - 解决的问题：外部系统缺乏标准化 HTTP 接入方式，服务化部署与集成不便。
  - 产品启示：提升平台对外服务化能力，为真实业务系统集成与部署提供标准接口。

6/10-feat(qdrant): support Ascend NPU retrieval (#1925)（0488c53）
  - 评分：6/10
  - 一句话总结：Qdrant 检索后端支持昇腾 NPU 加速。
  - 链接：https://github.com/RLinf/RLinf/commit/0488c53be432f76233f83d6429bd4bd65a732138
  - 变更规模：+437 -88
  - 提交者：SII-Yongkang Zhou
  - 解决的问题：agentic 检索场景在昇腾硬件上缺乏加速路径，异构硬件适配不完整。
  - 产品启示：延续 Ascend 生态适配主线，提升国产硬件上 agentic 工作流的可用性。
### ⚡️ 性能/架构优化
8/10-perf(megatron): reduce actor memory with chunked LM head (#1886)（bcaf3a2）
  - 评分：8/10
  - 一句话总结：采用分块 LM head 降低 Megatron actor 显存占用。
  - 链接：https://github.com/RLinf/RLinf/commit/bcaf3a2c33cefce65539abbb511c5ef005d6af01
  - 变更规模：+1591 -24
  - 提交者：Yuchen Yan
  - 解决的问题：大词表 LM head 在 actor 侧显存峰值高，限制更大模型与更长轨迹训练。
  - 产品启示：直接支撑“更大模型 + 更长轨迹”的训练扩展，是训练侧内存治理主线的关键落点，需配套数值正确性回归验证。

6/10-feat(robodojo): host the runtime bridge in process (#1986)（35b9cbc）
  - 评分：6/10
  - 一句话总结：将 RoboDojo 运行时桥接改为进程内托管，减少跨进程通信开销。
  - 链接：https://github.com/RLinf/RLinf/commit/35b9cbc139d1ddb2000ce5af34de08c722a2e3da
  - 变更规模：+532 -61
  - 提交者：Jiyuan Liu
  - 解决的问题：跨进程 runtime bridge 带来额外通信与调度开销，影响仿真环境集成效率。
  - 产品启示：对应基线“低开销集成”预测，为异构环境统一到低开销运行时桥接层提供范式。
### 🐛 Bug修复 / 其他
6/10-fix(openpi): align pytorch sft/dagger with jax (#1965)（4bea45f）
  - 评分：6/10
  - 一句话总结：对齐 OpenPI 的 PyTorch SFT/DAgger 实现与 JAX 版本行为。
  - 链接：https://github.com/RLinf/RLinf/commit/4bea45f91d69c850f71bf450e1312194297941f7
  - 变更规模：+1690 -710
  - 提交者：guozhen
  - 解决的问题：PyTorch 与 JAX 两条 OpenPI 路径在 SFT/DAgger 上行为不一致，导致结果不可比与复现困难。
  - 产品启示：印证多后端并行演进下的正确性回归风险，统一实现语义是保障跨后端可复现性的必要投入。

---


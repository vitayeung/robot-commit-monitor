# mujocolab/mjlab Release Roadmap

- 仓库: `mujocolab/mjlab`
- 统计窗口: 最近一年
- 最新版本: demo-assets (2026-11-28 07:53:05 CST)
- 纳入统计的最早版本: v1.0.0 (2026-01-29 13:38:09 CST)
- 版本概况: 最近一年共 13 个版本，其中正式版 12 个、预发布版 1 个
- 详细证据索引: `mujocolab_mjlab_release_roadmap_reference.md`

## 核心判断

- mjlab 在过去一年从早期 beta 版本演进为稳定的 GPU 加速机器人学习框架，核心定位是提供轻量级、可组合的环境和最小化设置摩擦。框架已从 v0.1.0 发展到 v1.6.1，依赖链从需要手动指定 git 修订版变为完全通过 PyPI 安装，大幅降低了用户入门门槛。

- 产品演进的核心驱动力是持续对齐上游 MuJoCo 和 MuJoCo Warp 的版本更新，同时围绕 sim-to-real 转移的关键技术（域随机化、地形生成、执行器建模）进行深度重构。v1.2.0 的域随机化重写和 v1.3.0 的地形系统重设计是两条最重要的产品主线，v1.6.0 将域随机化扩展到光照和纹理维度。

- 框架已获得初步的生态系统认可，Unitree Robotics 和 PAL Robotics 等厂商已发布基于 mjlab 的官方 RL 环境。这表明 mjlab 正在从学术原型向行业可用的训练基础设施过渡，但 Windows 支持和 macOS 训练能力仍是明确的平台限制。

- 最新标签 `demo-assets` 不是框架功能版本，而是为 `uv run demo` 提供预训练检查点和动作数据的资产标签。其代码侧变化集中在触觉感知方向：新增 `tactile_sensor` 传感器模块、`tactile_sensor` 与 `tactile_braille` 两个演示脚本，以及 Sharpa Wave 机器人的左右手 XML 资产。这说明 mjlab 的能力边界正从本体运动控制向接触/触觉感知延伸。

## 产品演进主线

- **从手动依赖管理到一键安装**：v0.1.0 需要用户手动指定 `mujoco-warp` 的 git 修订版，v1.1.0 实现所有依赖从 PyPI 直接安装，v1.5.0 进一步移除对 `py.mujoco.org` 夜间索引的依赖，v1.6.0 升级到 MuJoCo 和 MuJoCo Warp 3.11。v1.6.1 表明这条主线的下一阶段挑战是传递依赖的版本冲突治理，而非安装步骤本身。

- **域随机化从手动字段操作到类型化、自动一致的系统**：v1.2.0 用类型化的 `dr` 模块替换了旧的 `randomize_field` 接口，自动处理物理一致性（如质量变化后自动更新惯性）。v1.4.0 和 v1.5.0 持续扩展随机化覆盖范围，新增材质属性、几何对摩擦、以及每轴随机化事件的正确组合。v1.5.2 修复了多环境域随机化中 `actuator_acc0` 的 CUDA 非法内存访问问题。v1.5.3 进一步修复了大规模域随机化在特定 GPU 架构上的 CUDA 700 崩溃。v1.6.0 将随机化扩展到光照（`dr.light_*` 系列）和纹理（`dr.mat_texid`）维度。这对 sim-to-real 转移的质量至关重要。

- **地形系统从基础生成到预设化、确定性课程**：v1.3.0 引入 `@terrain_preset` 装饰器和预设配置，v1.5.0 确保课程难度在行间确定且达到配置端点，并修复了多个边缘情况。v1.5.3 修复了 `terrain_levels_vel` 课程在初始重置时忽略 `max_init_terrain_level=0` 的问题。这使得复杂地形训练可复现，对四足和人形机器人运动策略训练是核心能力。

- **执行器建模从基础 PD 到完整的电机模型**：v1.3.0 简化了执行器配置（延迟内联化、XML 类型自动检测），v1.4.0 添加原生隐式 PD 执行器，v1.5.0 引入完整的直流电机执行器（支持电压/位置/速度模式、反电动势、热模型、LuGre 摩擦）。v1.5.1 新增 `MeshCfg` 网格编辑能力和 `SimulationCfg.broadphase` 碰撞配置，并修复了融合执行器命令延迟的共享问题。这使 mjlab 能够更准确地模拟真实机器人硬件。

- **感知能力从本体状态向接触/触觉扩展**：`demo-assets` 标签新增 `src/mjlab/sensor/tactile_sensor.py` 传感器模块，并配套 `tactile_sensor` 与 `tactile_braille` 两个演示脚本，以及 Sharpa Wave 机器人的左右手 XML 资产。这使 mjlab 的传感器体系在 RayCast、接触、相机之外增加了触觉维度，对灵巧操作和接触密集型任务的训练具有直接价值。

## 版本演进解读

### demo-assets（2026-11-28）

- 该标签为 `uv run demo` 提供预训练检查点和动作数据，属于演示资产发布而非框架功能版本。代码侧同时新增触觉感知能力：`src/mjlab/sensor/tactile_sensor.py` 传感器模块、`scripts/demos/tactile_sensor.py` 与 `scripts/demos/tactile_braille.py` 两个演示脚本，以及 Sharpa Wave 机器人的 `left_hand.xml` 和 `right_hand.xml` 手部资产。
- 对产品价值而言，触觉传感器模块把手部接触信号纳入 mjlab 的传感器体系，配合 Sharpa Wave 手部模型和盲文（braille）演示，为灵巧操作与接触密集型任务提供了可直接运行的示例入口；预训练检查点则降低了首次体验 `uv run demo` 的门槛。
- 兼容性说明：该标签未提供破坏性变更说明，`tactile_sensor` 的具体 API 形态与配置方式细节证据不足。Viser 查看器场景代码（`src/mjlab/viewer/viser/scene.py`）与事件测试（`tests/test_events.py`）同期有改动，但改动意图细节证据不足，升级前需自行验证查看器与自定义事件项的行为。

### v1.6.1（2026-11-15）

- 修复全新安装时 MuJoCo 被破坏的问题：`mjviser` 0.0.17 将依赖从 `mujoco` 改为 `mujoco-core`，pip 和 uv 会在固定的 `mujoco` 3.11 旁额外安装 `mujoco-core` 4.0.1，两者写入同一 `mujoco/` 目录。v1.6.1 将 `mjviser` 上限锁定在 0.0.17 以下。
- 该问题只影响全新安装，已存在的可用环境不受影响；对依赖干净环境做 CI、Docker 镜像或新机器部署的团队，这是必须升级的版本。
- 兼容性说明：无 API 变更。仍停留在旧版 mjlab 的用户可在自身依赖中显式添加 `"mjviser<0.0.17"` 获得同等修复，无需升级框架。

### v1.6.0（2026-08-09）

- 升级到 MuJoCo 和 MuJoCo Warp 3.11，`rsl-rl-lib` 升级到 5.4.2。域随机化新增六个 `dr.light_*` 函数（漫反射、镜面、环境光、衰减、截止、指数）和 `dr.mat_texid` 纹理随机化，`TextureCfg` 支持从图像文件加载纹理。`GeomCfg` 作为 `EntityCfg.geoms` 字段暴露，可按名称匹配几何体并修补其属性。
- 修复了部分重置（`reset(env_ids=...)`）导致的环境间状态泄漏：命令额外步进、观测缓冲区重复帧、间隔事件计时器跨 episode 残留。`auto_reset` 和显式 `reset()` 现在产生一致的状态。离屏渲染器在模型副本上操作，渲染调整不再影响模拟模型。
- 破坏性变更：`CollisionCfg` 不再静默默认 `contype`、`conaffinity`、`condim` 和 `priority`，四项必须显式设置；`CommandTerm._update_command` 新增 `env_ids` 参数，自定义命令项必须添加；`ViewerConfig` 改为仅关键字构造。升级前需检查自定义命令项和碰撞配置。

### v1.5.3（2026-07-22）

- 将 `mujoco-warp` 升级至 3.10.0.3，修复了大规模域随机化在特定 GPU 架构上引发的 CUDA 700 崩溃。同时修复了射线传感器调试可视化滞后一步的问题。
- Viser 奖励条面板的术语上限现在可通过 `ViewerConfig.reward_bar_max_terms` 配置，默认值为 20，环境超过 20 个奖励项时不再静默丢弃。修复了 `terrain_levels_vel` 课程在初始重置时忽略 `max_init_terrain_level=0` 的问题，以及速度任务中 `joint_pos` 观测未被正确偏置的问题。
- 破坏性变更：无。建议所有使用 v1.5.x 的用户升级到此版本以获得稳定性改进和新的可配置性。

### v1.5.2（2026-07-18）

- 修复了多环境域随机化中 `set_const` 触发时的 CUDA 非法内存访问问题，`actuator_acc0` 现在被正确扩展。修复了 `MaterialCfg.reflectance` 在构建 MuJoCo 模型时被忽略的问题。
- 这些修复直接影响了大规模并行训练（4096+ 环境）的稳定性，确保域随机化在批量模拟中不会导致崩溃。
- 无破坏性变更，建议所有使用 v1.5.x 的用户升级到此版本以获得稳定性改进。

### v1.5.1（2026-07-16）

- 将最低 `mujoco-warp` 要求提升至 3.10.0.2，修复了向量化环境中 `qfrc_constraint` 填充错误的问题（issue #1086）。新增 `MeshCfg` 网格编辑能力，允许按名称匹配网格资产并编辑其属性；新增 `SimulationCfg.broadphase` 和 `broadphase_filter` 用于配置宽阶段碰撞算法和过滤器。
- 融合执行器（理想 PD、直流电机）的命令延迟现在跨所有共享延迟配置的融合执行器应用统一的每环境滞后，修复了 issue #1035。修复了 `TorchArray` 在 `mujoco_warp` 3.10.0.2 下不将世界共享模型字段扩展到 `nworld` 的问题，以及 `mdp.bad_orientation` 在 float32 舍入导致 `acos` 输入超出 [-1, 1] 时返回 NaN 的问题。
- 破坏性变更：不再支持 `mujoco-warp` 3.10.0.2 之前的版本。建议用户更新依赖并重新测试训练流程。

### v1.5.0 (2026-06-29)

- 将 MuJoCo 和 MuJoCo Warp 升级到 3.10，完全从 PyPI 固定版本，移除了对 `py.mujoco.org` 夜间索引的依赖。`SimulationCfg.ls_parallel` 被弃用并忽略，因为上游已移除并行线搜索。
- 新增 `BuiltinDcMotorActuator`，原生封装 MuJoCo 的 `<dcmotor>`，支持电压、位置、速度输入模式，以及可选的积分、电感、LuGre 摩擦和齿槽效应扩展。这对需要精确电机建模的 sim-to-real 场景是重要补充。
- 地形生成实现确定性课程：难度在行间确定且达到配置端点，高度场使用固定发散调色板按绝对高度着色。修复了多个难度为 0 的边缘情况（空边框、NaN 颜色、编译失败）。
- 域随机化新增材质属性（发射、镜面、光泽、纹理重复）的随机化，修复了针对同一模型字段不同轴的随机化事件正确组合的问题。

### v1.4.0 (2026-05-27)

- 引入每世界网格变体（`VariantEntityCfg`），允许在批量模拟中为同一逻辑实体使用不同网格资产。变体必须具有相同的运动学结构，但网格几何体可以不同。域随机化、原生查看器和 Viser 查看器自动使用分配的变体。这对训练策略的泛化能力有直接价值。
- 新增 `BuiltinPdActuator`，原生 MuJoCo PD 控制，支持位置和速度目标。与 `IdealPdActuator` 不同，它通过隐式积分实现更稳定的控制，`effort_limit` 通过 `jnt_actfrcrange` 或 `tendon_actfrcrange` 强制执行。
- 新增 `mdp.projected_gravity_from_sensor` 观测，从 IMU 站点的 `framezaxis` 传感器读取，正确反映 IMU 安装随机化。Go1 和 G1 机器人已包含所需的 `imu_upvector` 传感器。
- 奖励、终止和指标管理器现在在计算时验证项的输出形状，返回错误形状时引发 `ValueError` 并命名违规项，避免静默广播或训练时失败。
- 破坏性变更：从 `MujocoCfg.enableflags` 中移除 `"multiccd"`；`CameraSensorData.segmentation` 从 `[B, H, W]` 几何体 ID 改为 `[B, H, W, 2]` 类型化 `(object_id, object_type)` 对。

### v1.3.0 (2026-04-15)

- Viser 查看器内部重构为基于独立的 `mjviser` 包，新增可视化标签页（叠加控制）、组标签页（几何体和站点可见性）、奖励条面板、W&B 运行浏览、检查点热切换和运动参考擦除器。查看器架构的模块化降低了维护成本。
- 地形系统全面重设计：引入 `@terrain_preset` 装饰器用于组合可重用配置，课程模式每列分配一种地形类型，`proportion` 控制机器人分布。新增 `STAIRS_TERRAINS_CFG` 预设和 `TerrainHeightSensor`（基于 `RayCastSensor` 的垂直间隙传感器）。
- 执行器配置简化：延迟字段内联到任何 `ActuatorCfg` 子类，移除 `DelayedActuator` 和相关类。四个 XML 执行器配置类合并为单个 `XmlActuatorCfg`，自动从 XML 检测执行器类型。
- 新增 `RecorderManager`（记录观测/动作/环境数据）、`termination_curriculum`（调度终止参数变化）、`RelativeJointPositionAction`（相对当前配置的关节位置控制）、`dr.pair_friction`（几何对摩擦随机化）。
- 新增 cartpole 教程，从零开始构建环境，涵盖场景设置、动作和观测项、奖励、终止和训练。
- 破坏性变更：移除 `DelayedActuator`、`DelayedActuatorCfg`、`DelayedBuiltinActuatorGroup`；`delay_target` 移除；四个 XML 执行器配置类合并为 `XmlActuatorCfg`；`TerrainImporter` 和 `TerrainImporterCfg` 别名移除；`EntityData.generalized_force` 移除；`ActuatorCfg.armature` 和 `.frictionloss` 默认值从 `0.0` 改为 `None`。

### v1.2.0 (2026-03-07)

- 域随机化全面重设计：用类型化的 `dr` 模块替换 `randomize_field` 接口，自动处理物理一致性（质量变化后更新惯性，几何体大小变化后更新碰撞边界）。覆盖几何体、刚体、视觉、相机和光照。自定义操作和分布是一等公民。
- 查看器时序模型重写：单一模拟预算累加器配合挂钟时间截止，保持物理和渲染在任何速度倍率下同步。新增单步模式、错误恢复、力箭头可视化、实时因子显示。Viser 新增速度摇杆、改进的项绘图器和重新组织的控制面板。
- 新增 `"step"` 事件模式（每环境步触发）和 `apply_body_impulse`（训练期间向机器人施加外部力，可配置持续时间、大小和作用点）。
- 新增 SkyPilot 集成，支持单命令在 Lambda Cloud 上训练，文档涵盖设置、监控和成本管理。W&B 扫描脚本支持多 GPU 实例。
- 文档完全重写，新增 `export-scene` CLI、`rsl-rl-lib` 升级到 5.0.1、Docker 镜像、接触传感器历史记录。
- 破坏性变更：`randomize_field` 移除；`EventTermCfg` 不再接受 `domain_randomization`；`RslRlModelCfg` 使用 `distribution_cfg` 字典替代 `stochastic`/`init_noise_std`/`noise_std_type`。

### v1.1.1 (2026-02-15)

- 新增差分 IK 动作空间，用于基于逆运动学的控制。
- 原生查看器新增奖励可视化，Viser 查看器扩展支持指标绘图。
- 视频录制从 `moviepy` 切换到 `mediapy`，减少依赖问题。
- 此版本为小补丁，无破坏性变更。

### v1.1.0 (2026-02-13)

- mjlab 及其所有依赖（包括 mujoco-warp）现在可直接从 PyPI 安装，安装命令简化为 `pip install mjlab`。这是从 beta 到稳定版的关键里程碑。
- 新增 RGB 和深度相机传感器（BVH 加速光线投射）、MetricsManager（训练期间记录自定义指标）、地形可视化工具和多种新地形类型。
- `rsl-rl-lib` 升级到 4.0.0，支持原生 ONNX 导出。

### v1.0.0 (2026-01-29)

- mjlab 正式宣布稳定。新增 RayCastSensor（地形和障碍物检测）、接触传感器历史跟踪、肌肉执行器支持（生物力学模拟）、传感器缓存（大规模训练性能优化）和改进的 NaN 处理。
- 此版本标志着框架从 beta 阶段毕业，API 进入稳定状态。

### v0.1.0 (2025-09-29)

- mjlab 首次公开发布，在 GitHub 和 PyPI 上可用。提供预训练的 Unitree G1 人形机器人运动模仿策略演示。
- 明确标记为早期 beta 版本，API 可能随社区反馈演进。

## 采用与规划提示

- **采用时机**：mjlab 已从 v1.0.0 开始稳定，依赖链已完全通过 PyPI 管理。对于需要 GPU 加速机器人学习框架的团队，当前版本（v1.6.1）已具备生产级能力，包括完整的域随机化（物理、光照、纹理）、确定性地形课程和多种执行器模型。新项目应直接从 v1.6.1 开始，以同时获得 v1.6.0 的功能扩展与部分重置正确性修复，以及 v1.6.1 的安装可靠性修复。

- **迁移成本**：从 v1.2.0 到 v1.5.0 的每个主要版本都包含破坏性变更。域随机化接口在 v1.2.0 完全重写，执行器配置在 v1.3.0 简化，XML 执行器配置类合并。v1.6.0 引入了新的破坏性变更：`CollisionCfg` 必须显式设置四个碰撞字段、`CommandTerm._update_command` 必须添加 `env_ids` 参数、`ViewerConfig` 改为仅关键字构造。从 v1.5.x 升级到 v1.6.0 需要检查自定义命令项和碰撞配置；v1.6.0 到 v1.6.1 无 API 变更，可直接升级。`demo-assets` 为资产标签，不构成版本升级路径上的节点。

- **目标用户**：mjlab 最适合需要大规模并行训练（4096+ 环境）的机器人学习团队，特别是四足和人形机器人运动控制。框架已获得 Unitree Robotics 和 PAL Robotics 的官方支持，表明在行业应用中有实际价值。macOS 仅支持评估，Windows 支持可能滞后，训练必须在 Linux 上使用 NVIDIA GPU 进行。`demo-assets` 新增的触觉传感器与 Sharpa Wave 手部资产，使灵巧操作与接触感知方向的团队也具备可评估的入口。

- **生态系统观察点**：v1.5.0 的 research.rst 列出了多个基于 mjlab 的衍生项目（Asimov 双足机器人、H1 运动、MyoSuite 肌肉骨骼集成、LEAP Hand 灵巧操作等），表明社区正在围绕框架构建工具链。v1.6.0 新增的光照和纹理域随机化进一步扩展了 sim-to-real 的覆盖范围，`GeomCfg` 和 `ViewerConfig.geom_group`/`site_group` 增强了场景定制能力。v1.6.1 暴露的 `mjviser` 依赖切换问题提示需关注查看器相关传递依赖的版本锁定策略。`demo-assets` 中 `docs/source/research.rst` 有较大幅度更新，说明基于 mjlab 的学术工作仍在持续积累；建议关注 `unitreerobotics/unitree_rl_mjlab` 和 `pal-robotics/pal_mjlab` 等官方仓库的更新，它们反映了框架在真实机器人平台上的应用方向。

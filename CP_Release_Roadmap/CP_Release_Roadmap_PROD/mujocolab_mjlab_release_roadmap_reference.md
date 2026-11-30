# mujocolab/mjlab Release Roadmap Reference

- 仓库: `mujocolab/mjlab`
- 对应主报告: `mujocolab_mjlab_release_roadmap.md`
- 统计窗口: 最近一年
- 生成策略: GitHub release body + 外链文档摘录 + 相邻 release tag 的 GitHub compare 摘要 + tagged README/docs/examples/configs/高信号源码证据
- 版本总数: 13
- 正式版数量: 12
- 预发布版数量: 1
- 外链文档覆盖版本数: 3
- compare 摘要覆盖版本数: 12
- 最新版本: demo-assets (2026-11-28 07:53:05 CST)
- 最早纳入统计版本: v1.0.0 (2026-01-29 13:38:09 CST)

## 分析策略决策
- 请求模式: `auto`
- 最终策略: `L2: Source-enhanced`
- 证据充分性评分: 2/6
- 触发规则: linked_docs_weak, migration_risk_high
- 决策说明:
  - 采用条件、生态信号和破坏性变更更依赖仓库内证据，默认启用源码增强。
  - 证据充分性评分 2/6，触发规则: linked_docs_weak, migration_risk_high。
  - 因此主脚本自动升级为 L2，补充 tagged README/docs/examples/configs/高信号源码证据。

## Release 时间线
- 2026-11-28 07:53:05 CST | demo-assets | 预发布版
- 2026-11-15 09:34:00 CST | v1.6.1 | 正式版
- 2026-08-09 08:26:35 CST | v1.6.0 | 正式版
- 2026-07-22 23:54:36 CST | v1.5.3 | 正式版
- 2026-07-18 00:59:02 CST | v1.5.2 | 正式版
- 2026-07-16 01:15:38 CST | v1.5.1 | 正式版
- 2026-06-29 07:09:19 CST | v1.5.0 | 正式版
- 2026-05-27 06:52:20 CST | v1.4.0 | 正式版
- 2026-04-15 06:05:30 CST | v1.3.0 | 正式版
- 2026-03-07 06:22:37 CST | v1.2.0 | 正式版
- 2026-02-15 09:55:52 CST | v1.1.1 | 正式版
- 2026-02-13 13:41:02 CST | v1.1.0 | 正式版
- 2026-01-29 13:38:09 CST | v1.0.0 | 正式版

## 证据附录

### demo-assets
- 标题: Demo assets
- 类型: 预发布版
- 发布时间: 2026-11-28 07:53:05 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/demo-assets
- GitHub release body:
Pretrained checkpoint and motion for uv run demo.
- Compare 摘要: v1.6.1 -> demo-assets
  - commits: 85
  - files changed: 273
  - additions: 14884
  - deletions: 1407
  - top directories: .github, .pre-commit-config.yaml, CLAUDE.md, Makefile, README.md, docs/conf.py
  - representative files:
    - scripts/demos/tactile_braille.py (added, +592/-0)
    - tests/test_events.py (modified, +183/-193)
    - src/mjlab/asset_zoo/robots/sharpa_wave/xmls/left_hand.xml (added, +318/-0)
    - src/mjlab/asset_zoo/robots/sharpa_wave/xmls/right_hand.xml (added, +317/-0)
    - scripts/demos/tactile_sensor.py (added, +296/-0)
    - src/mjlab/sensor/tactile_sensor.py (added, +293/-0)
    - src/mjlab/viewer/viser/scene.py (modified, +198/-94)
    - docs/source/research.rst (modified, +209/-26)

### v1.6.1
- 标题: mjlab v1.6.1
- 类型: 正式版
- 发布时间: 2026-11-15 09:34:00 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.6.1
- GitHub release body:
This is a small compatibility release. Fresh installs of mjlab were getting a broken MuJoCo: mjviser 0.0.17 switched its dependency from `mujoco` to `mujoco-core`, and pip and uv installed `mujoco-core` 4.0.1 next to the pinned `mujoco` 3.11, with both writing into the same `mujoco/` directory (#1366). mjlab 1.6.1 caps mjviser below 0.0.17. Older mjlab releases can be fixed by adding `"mjviser<0.0.17"` to your dependencies.

Full changelog: https://github.com/mujocolab/mjlab/compare/v1.6.0...v1.6.1
- Compare 摘要: v1.6.0 -> v1.6.1
  - commits: 1
  - files changed: 3
  - additions: 373
  - deletions: 377
  - top directories: CITATION.cff, pyproject.toml, uv.lock
  - representative files:
    - uv.lock (modified, +369/-373)
    - CITATION.cff (modified, +2/-2)
    - pyproject.toml (modified, +2/-2)

### v1.6.0
- 标题: mjlab v1.6.0
- 类型: 正式版
- 发布时间: 2026-08-09 08:26:35 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.6.0
- GitHub release body:
This release bumps mjlab to MuJoCo and MuJoCo Warp 3.11, broadens visual domain randomization to lights and textures, and fixes a family of partial-reset bugs that caused state leakage between environments.

## Breaking changes

- `CollisionCfg` no longer silently defaults `contype`, `conaffinity`, `condim`, and `priority` to MuJoCo's values. All four must be set explicitly; add a `".*"` catch-all entry for dict values that should cover every matched geom.
- `CommandTerm._update_command` gains an `env_ids` parameter (`None` for the regular per-step call, reset ids when called from `reset()`). Custom command terms must add it; construction raises a `TypeError` with migration instructions if it is missing.
- `ViewerConfig` is now keyword-only.

## Visual domain randomization

Six new `dr.light_*` functions randomize light diffuse, specular, ambient, attenuation, cutoff, and exponent. `LightCfg` exposes the corresponding static fields. `TextureCfg` can now load textures from image files, and `dr.mat_texid` randomizes which texture fills a material slot. A new `GeomCfg` spec editor patches geom attributes (group, collision fields) by name pattern.

## Partial-reset correctness

`reset(env_ids=...)` previously leaked state into environments that were not reset: commands advanced an extra step, observation buffers received a duplicate frame, and interval-event timers carried over from the previous episode. All three are fixed. `auto_reset` and an explicit `reset()` now produce identical state.

## Quality of life

- The offscreen renderer operates on a model copy, so render-only tweaks (extent, shadows, reflections) no longer bleed into the simulation model.
- `ViewerConfig` gains `geom_group` and `site_group` for controlling which visualization groups the offscreen render...
- Compare 摘要: v1.5.3 -> v1.6.0
  - commits: 31
  - files changed: 72
  - additions: 3659
  - deletions: 925
  - top directories: .github, CITATION.cff, README.md, docs/source, pyproject.toml, src/mjlab
  - representative files:
    - src/mjlab/utils/spec_config.py (modified, +307/-145)
    - uv.lock (modified, +249/-192)
    - typings/mujoco/_specs.pyi (modified, +232/-197)
    - src/mjlab/viewer/offscreen_renderer.py (modified, +136/-131)
    - tests/test_domain_randomization.py (modified, +227/-0)
    - tests/test_spec_config.py (modified, +225/-1)
    - typings/mujoco/_structs.pyi (modified, +195/-9)
    - tests/test_command_manager.py (added, +179/-0)

### v1.5.3
- 标题: mjlab v1.5.3
- 类型: 正式版
- 发布时间: 2026-07-22 23:54:36 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.5.3
- GitHub release body:
Bumps mujoco-warp to 3.10.0.3, fixing CUDA 700 crashes from mass domain randomization on certain GPU architectures. Also fixes stale raycast sensor debug ray visualization.
- Compare 摘要: v1.5.2 -> v1.5.3
  - commits: 8
  - files changed: 21
  - additions: 485
  - deletions: 210
  - top directories: CITATION.cff, docs/source, pyproject.toml, src/mjlab, tests, uv.lock
  - representative files:
    - uv.lock (modified, +89/-183)
    - tests/test_velocity_terrain_curriculum.py (added, +79/-0)
    - tests/test_contact_sensor.py (modified, +74/-0)
    - docs/source/changelog.rst (modified, +59/-0)
    - tests/test_runner.py (modified, +43/-0)
    - tests/test_reward_bar_panel.py (added, +34/-0)
    - tests/test_terrain_utils.py (modified, +24/-0)
    - src/mjlab/sensor/contact_sensor.py (modified, +7/-12)

### v1.5.2
- 标题: mjlab v1.5.2
- 类型: 正式版
- 发布时间: 2026-07-18 00:59:02 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.5.2
- GitHub release body:
Fixes multi-env domain-randomization crashes (`actuator_acc0`) and ignored `MaterialCfg.reflectance`.
- Compare 摘要: v1.5.1 -> v1.5.2
  - commits: 3
  - files changed: 8
  - additions: 54
  - deletions: 9
  - top directories: CITATION.cff, docs/source, pyproject.toml, src/mjlab, tests, uv.lock
  - representative files:
    - tests/test_events.py (modified, +29/-0)
    - docs/source/changelog.rst (modified, +14/-1)
    - CITATION.cff (modified, +3/-3)
    - src/mjlab/managers/event_manager.py (modified, +3/-2)
    - docs/source/randomization.rst (modified, +2/-1)
    - pyproject.toml (modified, +1/-1)
    - uv.lock (modified, +1/-1)
    - src/mjlab/utils/spec_config.py (modified, +1/-0)

### v1.5.1
- 标题: mjlab v1.5.1
- 类型: 正式版
- 发布时间: 2026-07-16 01:15:38 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.5.1
- GitHub release body:
This is a small compatibility and bugfix release. The headline is that mjlab now requires MuJoCo Warp 3.10.0.2, which fixes `qfrc_constraint` being populated incorrectly across vectorized environments (#1086). Earlier 3.10.0.x releases are no longer supported.

Full changelog: https://github.com/mujocolab/mjlab/compare/v1.5.0...v1.5.1
- Compare 摘要: v1.5.0 -> v1.5.1
  - commits: 15
  - files changed: 37
  - additions: 1596
  - deletions: 108
  - top directories: .github, CITATION.cff, README.md, docs/source, pyproject.toml, src/mjlab
  - representative files:
    - tests/test_fused_group.py (added, +364/-0)
    - src/mjlab/actuator/fused_group.py (added, +223/-0)
    - tests/test_rl_exporter.py (modified, +164/-1)
    - tests/test_domain_randomization.py (modified, +121/-0)
    - tests/test_spec_config.py (modified, +104/-0)
    - src/mjlab/actuator/dc_actuator.py (modified, +56/-33)
    - src/mjlab/actuator/actuator.py (modified, +58/-8)
    - src/mjlab/rl/exporter_utils.py (modified, +52/-9)

### v1.5.0
- 标题: mjlab v1.5.0
- 类型: 正式版
- 发布时间: 2026-06-29 07:09:19 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.5.0
- GitHub release body:
This release moves mjlab onto MuJoCo and MuJoCo Warp 3.10, gives procedural terrain generation a broad pass for determinism and visual consistency, and corrects a longstanding staleness bug in motion tracking.

## MuJoCo 3.10

mjlab now depends on `mujoco` and `mujoco-warp` 3.10, both pinned from PyPI. The `py.mujoco.org` nightly index and the `mujoco-warp` git pin are gone, so dependency resolution no longer breaks when nightly wheels are garbage collected. `SimulationCfg.ls_parallel` is deprecated and now ignored, following the removal of parallel linesearch upstream.

## Terrain generation

Curriculum difficulty is now deterministic across rows and reaches its configured endpoints, making terrain curricula reproducible. Heightfields color by absolute height on a fixed diverging palette, so scenes read consistently across terrain types and low-amplitude noise no longer renders as high-contrast clutter. A family of difficulty-0 edge cases that produced empty borders, NaN colors, or outright compile failures is resolved, and `HfRandomUniformTerrainCfg` can now scale its noise with difficulty for curriculum training.

## Actuation and domain randomization

A new `BuiltinDcMotorActuator` wraps MuJoCo's native `<dcmotor>` with voltage, position, and velocity input modes, back-EMF, and optional thermal, LuGre, cogging, and inductance extensions. Material randomization gains `dr.mat_emission`, `dr.mat_specular`, `dr.mat_shininess`, and `dr.mat_texrepeat` for RGB rendering. Per-axis randomization events that target the same model field now compose instead of silently overwriting one another.

## Motion tracking

Motion tracking no longer re-anchors to a stale robot pose after a mid-episode resample. `MotionCommand` now refreshes simulation state before computing relative b...
- Compare 摘要: v1.4.0 -> v1.5.0
  - commits: 26
  - files changed: 66
  - additions: 4818
  - deletions: 1594
  - top directories: .github, CITATION.cff, Makefile, docs/source, pyproject.toml, scripts
  - representative files:
    - typings/mujoco/_enums.pyi (modified, +1722/-669)
    - tests/test_builtin_dcmotor_actuator.py (added, +653/-0)
    - typings/mujoco/_structs.pyi (modified, +203/-96)
    - src/mjlab/actuator/builtin_actuator.py (modified, +255/-11)
    - src/mjlab/terrains/primitive_terrains.py (modified, +173/-85)
    - uv.lock (modified, +149/-86)
    - tests/test_domain_randomization.py (modified, +142/-2)
    - typings/mujoco/_specs.pyi (modified, +131/-8)

### v1.4.0
- 标题: mjlab v1.4.0
- 类型: 正式版
- 发布时间: 2026-05-27 06:52:20 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.4.0
- GitHub release body:
mjlab 1.4.0 adds per-world mesh variants, a native implicit PD actuator, sensor-frame projected gravity, and stricter shape validation in reward, termination, and metrics managers. It also updates MuJoCo and mujoco-warp to 3.8 and fixes several issues around actuator delay, multi-node seeding, contact sensor frames, rough-terrain videos, and tracking metrics.

## MuJoCo 3.8

mjlab now uses MuJoCo 3.8 and requires mujoco-warp 3.8.0.3 or newer within the 3.8 series. The `multiccd` enable flag was removed upstream because it is now always enabled. If your config includes `"multiccd"` in `MujocoCfg.enableflags`, remove it.

## Per-World Mesh Variants

Batched simulations can now use different mesh assets for the same logical entity in different worlds. Define a `VariantEntityCfg` with named spec callables, then choose how worlds are assigned to variants:

```python
VariantEntityCfg(
    variants={
        "cube": make_cube_spec,
        "sphere": make_sphere_spec,
        "bunny": make_bunny_spec,
    },
    assignment={"cube": 0.5, "sphere": 0.3, "bunny": 0.2},
)
```

`assignment` can be:

- `None`, for a uniform assignment across variants
- a `dict[str, float]`, for weighted assignment
- a `Callable[[int], Sequence[int]]`, for a custom world-to-variant mapping

Variants must have the same kinematic structure: the same bodies, joints, and joint types. Mesh geoms may differ. Mesh-derived constants such as collision bounds, body inertials, subtree mass, and inverse weights are compiled per-variant and stored as per-world arrays in the Warp model. Domain randomization, the native viewer, the offscreen renderer, and the Viser viewer all use the assigned variant automatically.

Per-variant materials and textures are supported. Each variant can reference its own named materia...
- 外链文档摘录:
  - https://mujocolab.github.io/mjlab/main/source/entity/per_world_mesh.html
    worlds use different mesh assets for the same logical entity. World 0
    may simulate a cube, world 1 a sphere, world 2 a bowl. All worlds
    share the same compiled scene and the same body and joint structure;
    importmujocofrommjlab.entityimportEntityCfg,VariantEntityCfgdefmake_sphere_spec()->mujoco.MjSpec:spec=mujoco.MjSpec()mesh=spec.add_mesh(name="visual")mesh.make_sphere(subdivision=3)mesh.scale[:]=(0.05,)*3body=spec.worldbody.add_body(name="prop")body.add_freejoint()body.add_geom(type=mujoco.mjtGeom.mjGEOM_MESH,meshname="visual")returnspecdefmake_cone_spec()->mujoco.MjSpec:spec=mujoco.MjSpec()mesh=spec.add_mesh(name="visual")mesh.make_cone(nedge=16,radius=0.04)body=spec.worldbody.add_body(name="prop")body.add_freejoint()body.add_geom(type=mujoco.mjtGeom.mjGEOM_MESH,meshname="visual")returnspecobject_cfg=VariantEntityCfg(variants={"sphere":make_sphere_spec,"cone":make_cone_spec,},assignment={"cone":2.0},# twice as many cones as spheresinit_state=EntityCfg.InitialStateCfg(pos=(0.0,0.0,0.2)),)
    dict default to weight 1.0; omit
    primitive (non-mesh) geoms, and any actuators / sensors / tendons /
    name prefix on any element. Variant entities
    (not per-world), so a slot’s role is fixed across worlds by
    has 1 visual mesh geom and 2 collision mesh
    has 1 visual mesh geom
    and 4 collision mesh geoms on the same body.
    [coll]   sphere_col_0            [coll]   cone_col_0
    [coll]   sphere_col_1            [coll]   cone_col_1
    slot 0 plus four collision slots (the union of sphere’s two and
    cone’s four). At merge time, every variant’s mesh asset is added to
    The merged scene compiles once into a single canonical
    world W picks which compiled mesh each slot points at.
    reference compile. So if sphere’s collision geoms have
    adds a body that
    body.The prop body in the merged spec carries variant 0’s
    slot variant 0 doesn’t fill, a synthesized padding geom that has
    . Padding contributes nothing to
    and never affect the host compile’s inertial
    Per-world overrides come from per-variant source compiles.Even with the above, the merged-scene compile’s prop body inertia
    is only correct for variant 0. For every other variant, mjlab
    compiles that variant’s original source spec in isolation (one
    default to weight 1.0.
    across batch sizes (e.g. “world 0 is always variant 0, world 1 is
    always variant 1, regardless of how many envs I launch”), use a
    Variant assignment is fixed at
    >>>env.sim.world_to_variant["object"]tensor([0, 0, 0, 1, 1, 1, 1, 1, 1, 1])
    Stratified halves- first half is variant 0, second half is
    the per-world default array by environment, so a 10% mass scale
    applied across a batch containing a 100 g sphere variant and a 1 kg
    cube variant produces 10% perturbationsaround each variant’s own
    mass, not 10% of a shared template mass.
    the pseudo-inertia matrix factorization ofRucker and Wensing (2022). It is exact for any
    called; it is appropriate only for modeling a point mass added at the
    The native viewer, offscreen renderer, and Viser viewer all sync the
    compiles the merged scene once to produce the canonical
    then compiles each variant’s original (un-merged) source spec in
    fields. Each per-variant compile sees only that variant’s single body
    compiles. With multiple variant entities, compiles
    decouple across entities: two variant entities of 5 variants each cost
    compile takes around 1-2 ms, so a scene with 100 variants pays a few
    hundred milliseconds at startup and a scene with 1000 variants pays
    joint. Fixed-base variants are rejected; mocap auto-wrapping that
    are restored per-world during compile, but the
- Compare 摘要: v1.3.0 -> v1.4.0
  - commits: 61
  - files changed: 86
  - additions: 7804
  - deletions: 807
  - top directories: .github, AGENTS.md, CITATION.cff, Makefile, README.md, docs/source
  - representative files:
    - tests/test_variants.py (added, +1772/-0)
    - src/mjlab/entity/variants.py (added, +1442/-0)
    - src/mjlab/viewer/viser/scene.py (modified, +588/-0)
    - docs/source/entity/per_world_mesh.rst (added, +490/-0)
    - tests/test_builtin_pd_actuator.py (added, +468/-0)
    - uv.lock (modified, +212/-215)
    - src/mjlab/sensor/contact_sensor.py (modified, +158/-84)
    - tests/test_projected_gravity_sensor.py (added, +213/-0)

### v1.3.0
- 标题: mjlab v1.3.0
- 类型: 正式版
- 发布时间: 2026-04-15 06:05:30 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.3.0
- GitHub release body:
TLDR: A packed release with a viewer rebuilt on [mjviser](https://github.com/mujocolab/mjviser), a preset-based terrain system, simplified actuator configuration, and new MDP primitives like `RecorderManager` and `termination_curriculum`.

## Physics engine bump

mjlab 1.3.0 uses mujoco-warp 3.7.0.1 and mujoco 3.7.0.

## Viewer: Rebuilt on mjviser

The Viser viewer internals have been replaced with the standalone [mjviser](https://github.com/mujocolab/mjviser) package. Scene creation, mesh conversion, and overlay rendering (contacts, forces, inertia, tendons, joints, frames) now live in mjviser, while mjlab keeps debug visualization and warp tensor conversion in its `MjlabViserScene` subclass. The viewer exposes a new Visualization tab for overlay controls and a Groups tab for geom and site visibility.

https://github.com/user-attachments/assets/b42b33a6-bdbf-4e08-b956-3569083073f3

New panels and tabs:
- **Reward bar panel** showing horizontal bars for each reward term with a running mean over ~1 second
- **W&B run tab** for browsing recent runs and pulling checkpoints
- **Checkpoints tab** in play for hot-swapping checkpoints without restarting, with support for local directories and W&B runs
- **Motion reference scrubber** for tracking tasks
- **Per-pixel segmentation** camera data type for geom ID output alongside RGB and depth, with a new `Mjlab-Multi-Cube-Seg-Yam` task that uses it

## Terrain System, Revamped

Terrain configuration moves to a preset-based system with a new `@terrain_preset` decorator for composing reusable configurations. Curriculum mode now assigns exactly one column per terrain type, with `proportion` controlling robot spawning distribution rather than column counts. A new `STAIRS_TERRAINS_CFG` preset provides a progressive stair curriculum...
- 外链文档摘录:
  - https://mujocolab.github.io/mjlab/main/source/tutorials/cartpole.html
    The entire task lives in two files: an XML model and a Python module. We
    Every environment starts with a MuJoCo XML that defines the physical
    <!-- A cart on a rail with a pole attached by a hinge. --><bodyname="cart"pos="0 0 1"><jointname="slider"type="slide"axis="1 0 0"limited="true"range="-1.8 1.8"damping="5e-4"/><geomname="cart"type="box"size="0.2 0.15 0.1"mass="1"/><bodyname="pole_1"childclass="pole"><jointname="hinge_1"/><geomname="pole_1"/></body></body><!-- A motor that pushes the cart along the rail. --><actuator><motorname="slide"joint="slider"gear="10"ctrllimited="true"ctrlrange="-1 1"/></actuator>
    The motor has gear ratio 10 and control range [-1, 1], so the maximum
    force is 10 N.
    The full XML is at
    Entity: wrapping the XML#
    XML and, optionally, actuator and initial state configurations. At
    function that loads the XML, an actuator configuration, and an initial
    # Load the XML._CARTPOLE_XML=Path(__file__).parent/"cartpole.xml"def_get_spec()->mujoco.MjSpec:returnmujoco.MjSpec.from_file(str(_CARTPOLE_XML))# Tell mjlab to use the motor defined in the XML as is._CARTPOLE_ARTICULATION=EntityArticulationInfoCfg(actuators=(XmlActuatorCfg(target_names_expr=("slider",)),),)
    group; they share the same terms here, but when you add noise later
    (asymmetric actor-critic11Pinto, L., Andrychowicz, M., Welinder, P., Zaremba, W., & Abbeel, P. (2018).Asymmetric Actor Critic for Image-Based Robot Learning.Robotics: Science and Systems XIV.).
    buffer, which clamps it to [-1, 1] and multiplies by the gear ratio:
    \[r = \underbrace{\frac{\cos\theta + 1}{2}}_{\text{upright}}
    \times \underbrace{\frac{1 + g(x)}{2}}_{\text{centered}}
    \times \underbrace{\frac{4 + q(u)}{5}}_{\text{small control}}
    \times \underbrace{\frac{1 + g(\dot\theta)}{2}}_{\text{small velocity}}\]
    Each factor is between 0 and 1. The product is high only when all four
    giving a 20 Hz control frequency.
    a small network of two 64 unit hidden layers is plenty. The full RL
    Mean reward over 5 seeds (shaded: one standard deviation).#
    Add observation noise.The current config has no noise, so the
    policy is brittle. Add noise to any observation term to train a more
- Compare 摘要: v1.2.0 -> v1.3.0
  - commits: 95
  - files changed: 184
  - additions: 10605
  - deletions: 4569
  - top directories: .claude, .github, .gitignore, CITATION.cff, CLAUDE.md, README.md
  - representative files:
    - src/mjlab/viewer/viser/scene.py (modified, +429/-1569)
    - src/mjlab/viewer/viser/conversions.py (removed, +0/-698)
    - src/mjlab/sensor/raycast_sensor.py (modified, +339/-303)
    - tests/test_domain_randomization.py (modified, +457/-117)
    - tests/test_raycast_sensor.py (modified, +416/-140)
    - src/mjlab/terrains/config.py (modified, +313/-158)
    - tests/test_recorder_manager.py (added, +462/-0)
    - docs/source/tutorials/cartpole.rst (added, +439/-0)

### v1.2.0
- 标题: mjlab v1.2.0
- 类型: 正式版
- 发布时间: 2026-03-07 06:22:37 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.2.0
- GitHub release body:
Our biggest release yet. 60+ pull requests from 12 contributors. A ground up redesign of domain randomization, major viewer improvements, cloud training support, and many bug fixes.

```bash
pip install mjlab
```

https://github.com/user-attachments/assets/18fe2bde-5fa3-4a61-ac19-4e464991aed3

_Domain randomization on the yam lift cube task: cube color, cube size, cube mass, link orientations, link inertias, camera FOV, and lighting all randomized per environment on every reset._

## Domain Randomization, Redesigned

Domain randomization is a key technique for sim-to-real transfer. The new dr module replaces the previous `randomize_field` interface with typed, per-field randomization functions. These functions automatically recompute dependent physical quantities when a parameter is modified. For example, if body mass is randomized, the corresponding inertia values are updated to remain physically consistent. Similarly, when geom size parameters change, the broadphase collision bounds are recomputed. This design removes the need for manual `set_const` calls and reduces the risk of introducing inconsistent physics states.

```python
import mjlab.envs.mdp.dr as dr

dr.geom_friction(env, cfg, operation=dr.scale, distribution=dr.uniform, ranges=(0.8, 1.2))
dr.pseudo_inertia(env, cfg, alpha_range=(-0.3, 0.3), d_range=(-0.3, 0.3))
dr.mat_rgba(env, cfg, operation=dr.add, distribution=dr.gaussian, ranges=(-0.1, 0.1))
```

The full lineup covers geometry, bodies, visuals, cameras, and lights. Custom operations and distributions are first class: define your own and pass them anywhere a string is accepted. The native viewer syncs all randomized fields from the GPU model on every reset, so DR changes are immediately visible.

## Viewer Overhaul

https://github.com/user-attachmen...
- 外链文档摘录:
  - https://mujocolab.github.io/mjlab/main/index.html
    setup friction. It adopts the manager-based API introduced byIsaac Lab, where users compose
    - Sensors
    - API Reference
    - mjlab.sensor
    - Changelog
    mjlab is licensed under the Apache License, Version 2.0.
    @article{Zakka_mjlab_A_Lightweight_2026,author={Zakka, Kevin and Liao, Qiayuan and Yi, Brent and Le Lay, Louis and Sreenath, Koushil and Abbeel, Pieter},title={{mjlab: A Lightweight Framework for GPU-Accelerated Robot Learning}},url={https://arxiv.org/abs/2601.22074},year={2026}}
    mjlab would not exist without the excellent work of the Isaac Lab team, whose API design
- Compare 摘要: v1.1.1 -> v1.2.0
  - commits: 83
  - files changed: 208
  - additions: 13927
  - deletions: 3463
  - top directories: .claude, .dockerignore, .github, CITATION.cff, CONTRIBUTING.md, Dockerfile
  - representative files:
    - docs/source/randomization.rst (modified, +1101/-71)
    - src/mjlab/envs/mdp/events.py (modified, +196/-544)
    - src/mjlab/viewer/native/viewer.py (modified, +380/-142)
    - docs/source/actuators.rst (modified, +164/-324)
    - docs/source/environment_config.rst (added, +484/-0)
    - docs/source/entity/entity_data.rst (added, +481/-0)
    - src/mjlab/envs/mdp/dr/body.py (added, +456/-0)
    - src/mjlab/viewer/base.py (modified, +287/-146)

### v1.1.1
- 标题: mjlab v1.1.1
- 类型: 正式版
- 发布时间: 2026-02-15 09:55:52 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.1.1
- GitHub release body:
Minor patch release with bug fixes and small improvements. Highlights include a new differential IK action space, reward visualization in the native viewer, and a switch from `moviepy` to `mediapy` for video recording.

## What's Changed
* Enable reward plots in the native viewer. by @kevinzakka in https://github.com/mujocolab/mjlab/pull/629
* Extend Viser plotting to plot metrics by @saikishor in https://github.com/mujocolab/mjlab/pull/625
* Fix viser depth image display for vision example tasks by @pthangeda in https://github.com/mujocolab/mjlab/pull/627
* Add differential IK action space. by @kevinzakka in https://github.com/mujocolab/mjlab/pull/632
* fix(play): use MjlabOnPolicyRunner as default runner by @griffinaddison in https://github.com/mujocolab/mjlab/pull/626
* Remove unsafe body fields from domain randomization by @kevinzakka in https://github.com/mujocolab/mjlab/pull/631
* Replace moviepy with mediapy for video recording by @kevinzakka in https://github.com/mujocolab/mjlab/pull/637
* Use bleeding edge mujoco and mujoco_warp for dev. by @kevinzakka in https://github.com/mujocolab/mjlab/pull/638

## New Contributors
* @pthangeda made their first contribution in https://github.com/mujocolab/mjlab/pull/627
* @griffinaddison made their first contribution in https://github.com/mujocolab/mjlab/pull/626

**Full Changelog**: https://github.com/mujocolab/mjlab/compare/v1.1.0...v1.1.1
- Compare 摘要: v1.1.0 -> v1.1.1
  - commits: 10
  - files changed: 26
  - additions: 1711
  - deletions: 268
  - top directories: CITATION.cff, CLAUDE.md, Makefile, README.md, docs/source, pyproject.toml
  - representative files:
    - uv.lock (modified, +393/-124)
    - tests/test_differential_ik_action.py (added, +423/-0)
    - src/mjlab/envs/mdp/actions/differential_ik.py (added, +305/-0)
    - scripts/demos/differential_ik.py (added, +194/-0)
    - src/mjlab/viewer/native/viewer.py (modified, +94/-56)
    - tests/test_video_recorder.py (added, +83/-0)
    - docs/source/actuators.rst (modified, +66/-6)
    - src/mjlab/viewer/viser/term_plotter.py (renamed, +25/-23)

### v1.1.0
- 标题: mjlab v1.1.0
- 类型: 正式版
- 发布时间: 2026-02-13 13:41:02 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.1.0
- GitHub release body:
mjlab and all its dependencies (including mujoco-warp) are now available directly from [PyPI](https://pypi.org/project/mjlab/). Installation no longer requires pinning a specific mujoco-warp revision or custom indices and is now just:

```bash
pip install mjlab
```

or try it instantly with:

```bash
uvx --from mjlab demo
```

## What's new

- RGB and depth camera sensors with BVH-accelerated raycasting
- MetricsManager for logging custom metrics during training
- Terrain visualizer and many new terrain types
- Site group visualization in the Viser viewer
- Upgraded rsl-rl-lib to 4.0.0 with native ONNX export
- Various bug fixes

See the full [changelog](https://mujocolab.github.io/mjlab/source/changelog.html#version-1-1-0-february-12-2026) for details.
- Compare 摘要: v1.0.0 -> v1.1.0
  - commits: 111
  - files changed: 132
  - additions: 19695
  - deletions: 12836
  - top directories: .claude, .github, CITATION.cff, CLAUDE.md, Makefile, README.md
  - representative files:
    - typings/mujoco/_enums.pyi (modified, +9290/-6631)
    - typings/mujoco/_functions.pyi (modified, +973/-2741)
    - src/mjlab/terrains/primitive_terrains.py (modified, +1065/-32)
    - typings/mujoco/_render.pyi (modified, +482/-486)
    - typings/mujoco/__init__.pyi (modified, +103/-761)
    - typings/mujoco/_specs.pyi (modified, +758/-66)
    - scripts/benchmarks/generate_report.py (modified, +232/-288)
    - src/mjlab/scripts/visualize_terrain.py (added, +520/-0)

### v1.0.0
- 标题: mjlab v1.0.0
- 类型: 正式版
- 发布时间: 2026-01-29 13:38:09 CST
- 链接: https://github.com/mujocolab/mjlab/releases/tag/v1.0.0
- GitHub release body:
mjlab is now stable. Thank you to everyone who contributed code, reported issues, and provided feedback along the way. This release wouldn't have happened without you.

Some highlights:
  - RayCastSensor: Terrain and obstacle detection for navigation tasks
  - ContactSensor improvements: History tracking for better contact dynamics
  - Muscle actuator support: Biomechanical simulation capabilities
  - Sensor caching: Performance optimizations for large-scale training
  - Better NaN handling: Easier debugging with detection in observations and sensor data

v1.1 will follow shortly after mjwarp exits beta (imminent), adding RGB-D camera support (experimental https://github.com/mujocolab/mjlab/pull/511).

Cheers!

# Tagged Repository Source Evidence

## demo-assets
- README / repo positioning excerpt:
![Project banner](https://raw.githubusercontent.com/mujocolab/mjlab/main/docs/source/_static/mjlab-banner.jpg)
# mjlab
[![GitHub Actions](https://img.shields.io/github/actions/workflow/status/mujocolab/mjlab/ci.yml?branch=main)](https://github.com/mujocolab/mjlab/actions/workflows/ci.yml?query=branch%3Amain)
[![Documentation](https://github.com/mujocolab/mjlab/actions/workflows/docs.yml/badge.svg)](https://mujocolab.github.io/mjlab/)
[![License](https://img.shields.io/github/license/mujocolab/mjlab)](https://github.com/mujocolab/mjlab/blob/main/LICENSE)
[![MuJoCo Warp](https://img.shields.io/badge/MuJoCo_Warp-4.0.1-blue)](https://github.com/google-deepmind/mujoco_warp/releases/tag/v4.0.1)
[![Nightly Benchmarks](https://img.shields.io/badge/Nightly-Benchmarks-blue)](https://mujocolab.github.io/mjlab/nightly/)
[![PyPI](https://img.shields.io/pypi/v/mjlab)](https://pypi.org/project/mjlab/)
## Getting Started
mjlab requires an NVIDIA GPU for training. macOS is supported for evaluation only.
For alternative installation methods (PyPI, Docker), see the [Installation Guide](https://mujocolab.github.io/mjlab/main/source/installation.html).
## Training Examples
### 1. Velocity Tracking
Train a Unitree G1 humanoid to follow velocity commands on flat terrain:
uv run train Mjlab-Velocity-Flat-Unitree-G1 --env.scene.num-envs 4096
**Multi-GPU Training:** Scale to multiple GPUs using `--gpu-ids`:
uv run train Mjlab-Velocity-Flat-Unitree-G1 \
--gpu-ids "[0, 1]" \
--env.scene.num-envs 4096
uv run play Mjlab-Velocity-Flat-Unitree-G1 --wandb-run-path your-org/mjlab/run-id
### 2. Motion Imitation
uv run train Mjlab-Tracking-Flat-Unitree-G1 --registry-name your-org/motions/motion-name --env.scene.num-envs 4096
uv run play Mjlab-Tracking-Flat-Unitree-G1 --wandb-run-path your-org/mjlab/run...
- High-signal repository paths at this tag:
  - README.md
  - docs/conf.py
  - docs/index.rst
  - scripts/cloud/README.md
  - scripts/benchmarks/README.md
  - docs/source/faq.rst
  - docs/source/scene.rst
  - docs/source/events.rst
  - docs/source/actions.rst
  - docs/source/metrics.rst
  - docs/source/rewards.rst
  - docs/source/terrain.rst
- Changed high-signal files against previous included release:
  - [M] README.md
    Excerpt:
    ![Project banner](https://raw.githubusercontent.com/mujocolab/mjlab/main/docs/source/_static/mjlab-banner.jpg)
    # mjlab
    [![GitHub Actions](https://img.shields.io/github/actions/workflow/status/mujocolab/mjlab/ci.yml?branch=main)](https://github.com/mujocolab/mjlab/actions/workflows/ci.yml?query=branch%3Amain)
    [![Documentation](https://github.com/mujocolab/mjlab/actions/workflows/docs.yml/badge.svg)](https://mujocolab.github.io/mjlab/)
    [![License](https://img.shields.io/github/license/mujocolab/mjlab)](https://github.com/mujocolab/mjlab/blob/main/LICENSE)
    [![MuJoCo Warp](https://img.shields.io/badge/MuJoCo_Warp-4.0.1-blue)](https://github.com/google-deepmind/mujoco_warp/releases/tag/v4.0.1)
    [![Nightly Benchmarks](https://img.shields.io/badge/Nightly-Benchmarks-blue)](https://mujocolab.github.io/mjlab/nightly/)
    [![PyPI](https://img.shields.io/pypi/v/mjlab)](https://pypi.org/project/mjlab/)
    ## Getting Started
    mjlab requires an NVIDIA GPU for training. macOS is supported for evaluation only.
    For alternative installation methods (PyPI, Docker), see the [Installation Guide](https://mujocolab.github.io/mjlab/main/source/installation.html).
    ## Training Examples
    ### 1. Velocity Tracking
    Train a Unitree G1 humanoid to follow velocity commands on flat terrain:
    uv run train Mjlab-Velocity-Flat-Unitree-G1 --env.scene.num-envs 4096
    **Multi-GPU Training:** Scale to multiple GPUs using `--gpu-ids`:
    uv run train Mjlab-Velocity-Flat-Unitree-G1 \
    --gpu-ids "[0, 1]" \
    --env.scene.num-envs 4096
    uv run play Mjlab-Velocity-Flat-Unitree-G1 --wandb-run-path your-org/mjlab/run-id
    ### 2. Motion Imitation
    uv run train Mjlab-Tracking-Flat-Unitree-G1 --registry-name your-org/motions/motion-name --env.scene.num-envs 4096
    uv run play Mjlab-Tracking-Flat-Unitree-G1 --wandb-run-path your-org/mjlab/run...
  - [M] docs/conf.py
    Excerpt:
    Suppress the ugly __init__ signature for dataclass Cfg classes.
    Functions: skip_member, process_signature, process_docstring, setup
  - [M] docs/source/actuators.rst
    Excerpt:
    .. _actuators:
    Actuators
    =========
    Actuators convert high-level commands (position, velocity, effort) into
    low-level efforts that drive joints. They are configured through the
    ``articulation`` field of :ref:`EntityCfg <entity>`. mjlab provides
    **built-in** actuators that leverage the physics engine's implicit
    integration for best stability, and **explicit** actuators for custom
    robot_cfg = EntityCfg(
    spec_fn=lambda: load_robot_spec(),
    stiffness=80.0,
    damping=10.0,
    effort_limit=100.0,
    Add delay fields directly on any actuator config to model communication
    stiffness=80.0,
    damping=10.0,
    delay_min_lag=2,  # Minimum 2 physics steps
    delay_max_lag=5,  # Maximum 5 physics steps
    The key design decision when configuring actuators is whether to use
    All actuator configs share a few common fields inherited from
    - ``target_names_expr``: Tuple of regex patterns matched against joint
    - ``armature``: Reflected rotor inertia added to the target joint.
    - ``frictionloss``: Static friction (stiction) modeled as a constraint
    `frictionloss <https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-joint-frictionloss>`_.
    `<dcmotor> <https://mujoco.readthedocs.io/en/stable/XMLreference.html#actuator-dcmotor>`_
    voltage reaches Vmax. POSITION mode pins v_target = 0 (the kd term acts on
    thermal model with I^2R heating, cogging ripple, LuGre friction.
    # Mobile manipulator: PD for arm joints, velocity control for wheels.
    stiffness=100.0,
    damping=10.0,
    effort_limit=150.0,
    damping=20.0,
    effort_limit=50.0,
    # Ideal PD for hips, DC motor model with torque-speed curve for knees.
    stiffness=80.0,
    damping=10.0,
    effort_limit=100.0,
    stiffness=80.0,
    damping=10.0,
    effort_limit=25.0,       # Continuous torque limit
    saturation_effort=50.0,  # Peak torque at stall
    velocity_limit=30.0,     # No-load speed (r...
  - [M] docs/source/changelog.rst
    Excerpt:
    =========
    Changelog
    =========
    Upcoming version (not yet released)
    -----------------------------------
    Added
    ^^^^^
    - Added ``play --checkpoint-file latest`` to load the last checkpoint of the newest
    - Added ``GridPatternCfg.offset`` to shift the ray grid in frame-local XY.
    - ``GridPatternCfg.resolution`` accepts a per-axis ``(x, y)`` tuple.
    - Added a ``cu126`` extra (``uv sync --extra cu126``) that installs torch built for
    CUDA 12.6, for machines whose NVIDIA driver is older than 580. It does not include
    - Added ``SimulationCfg.graph_conditional`` to toggle MuJoCo Warp's CUDA graph
    conditional nodes, which require CUDA 12.4 or newer.
    - Added ``SimulationCfg.nccdmax`` to set the number of convex collision detection
    contacts allocated per world separately from ``nconmax``. Contribution by
    - ``RslRlBaseRunnerCfg.logger`` accepts the import path of an
    - Added ``RewardManager.term_rewards`` and ``RewardManager.get_term()`` for the
    per-term reward vector from the last step :issue:`1223`.
    - Added ``MjlabOnPolicyRunner.get_export_metadata()`` so custom runners can add
    - The Unitree G1 model limits ankle roll and pitch jointly, with fixed tendons that
    - Upgraded MuJoCo and MuJoCo Warp to 4.0.1. mjlab now depends on ``mujoco-core``
    - ``requires_model_fields`` no longer takes ``recompute``: the event manager infers
    - ``dr.geom_size`` now recomputes broadphase bounds with ``set_const`` after the event
    - Regex keys in ``init_state.joint_pos``/``joint_vel``, ``posture_target`` and spec
    config ``*_names_expr`` fields now match whole names, so ``"joint1"`` no longer
    matches ``joint10``. Keys in ``joint_pos``, ``joint_vel`` or ``posture_target`` that
    - Tracking body velocity rewards rotate the reference by the anchor yaw offset and
    - Heightfield terrains now lay hfield rows along y an...
  - [M] docs/source/contributing.rst
    Excerpt:
    Contributing
    ============
    Bug fixes and documentation improvements are always welcome.
    .. important::
    For new features, please
    `open an issue <https://github.com/mujocolab/mjlab/issues>`_ first so
    we can discuss whether it fits the project scope.
    Development setup
    Building the docs
    make docs
    The HTML output is written to ``docs/_build/``. For live reload during
    make docs-watch
    1. Fork the repository and create a feature branch.
    2. Make your changes.
    3. Run ``make test-all`` to verify formatting, type checking, and tests
    4. Add an entry to the "Upcoming version" section in
    ``docs/source/changelog.rst`` under the appropriate category
    5. Submit a pull request.
    /update-mjwarp e28c6038cdf8a353b4146974e4cf37e74dda809a
  - [M] docs/source/curriculum.rst
    Excerpt:
    .. _curriculum:
    Curriculum
    ==========
    The curriculum manager adjusts training conditions based on policy
    performance. Training begins with an easier problem and difficulty
    increases as the policy demonstrates it can handle the current
    conditions. Common uses include advancing robots to harder terrain,
    widening command velocity ranges, and ramping reward penalty weights
    :header-rows: 1
    :widths: 24 76
    - Description
    - Measures how far each robot traveled during the episode. Robots
    - Widens velocity command ranges based on training step count.
    - Adjusts a reward term's weight and/or params according to
    function and also supports modifying reward function parameters.
    - Adjusts a termination term's params according to training step
    {"step": 0, "weight": -0.01},
    {"step": 12000, "weight": -0.1},
    {"step": 24000, "weight": -1.0},
    example, tightening a tracking tolerance as training progresses:
    {"step": 0, "params": {"std": 0.5}},
    {"step": 20000, "params": {"std": 0.3}},
    {"step": 50000, "params": {"std": 0.1}},
    {"step": 24000, "weight": -1.0, "params": {"max_vel": 1.0}}
    {"step": 12000, "params": {"threshold": 1000.0}},
    {"step": 24000, "params": {"threshold": 700.0}},
    {"step": 36000, "params": {"threshold": 400.0}},
    type variants; rows represent difficulty levels, with row 0 being the
    easiest and row ``num_rows - 1`` the hardest. When
    starting row within ``[0, max_init_terrain_level]``. The
    episode: a robot moves up once it covers ``promotion_fraction`` of it
    :ref:`terrain` for details on configuring the terrain grid itself.
    relevant configuration in place, and returns the current difficulty
    level. See :ref:`env-config-term-pattern` for the general pattern.
  - [M] docs/source/installation.rst
    Excerpt:
    .. _installation:
    Installation Guide
    ==================
    This guide presents different installation paths so you can
    choose the one that best fits your use case.
    .. contents::
    :local:
    :depth: 1
    - **Training**: Linux + NVIDIA GPU (Turing or newer) with driver 580+
    (or driver 525+ with the ``cu126`` extra, which does not support Blackwell GPUs)
    - **Evaluation**: Linux, macOS, or Windows (WSL)
    - **Python**: 3.11 or higher
    See :ref:`faq` for more details on what is exactly supported.
    .. grid:: 2
    :gutter: 2
    .. grid-item-card:: Method 1 - Use mjlab as a dependency (uv)
    .. grid-item-card:: Method 2 - Develop / contribute (uv)
    .. grid-item-card:: Method 3 - Classic pip / venv / conda
    .. grid-item-card:: Method 4 - Docker / clusters
    :link: install-docker
    You are **running in containers or on clusters** and prefer a **Docker-based** setup.
    Method 1 - Use mjlab as a dependency (uv)
    your own project and want to use ``mjlab`` as a dependency
    1. Install uv
    2. Initialize your project
    # Create a new package-based project
    3. Add mjlab dependencies
    For a complete example of how to structure a project that integrates a custom robot
    Method 2 - Develop / contribute (uv)
    Method 3 - Classic pip / venv / conda
    .. _install-docker:
    Method 4 - Docker / clusters
    - Install Docker: `Docker installation guide <https://docs.docker.com/engine/install/>`_.
    - Install an appropriate NVIDIA driver for your system and the
    `NVIDIA Container Toolkit <https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html>`_.
    - Be sure to register the container runtime with Docker and restart,
    as described in the Docker configuration section of the NVIDIA
    docker run --rm --runtime=nvidia --gpus all \
    ./scripts/run_docker.sh uv run demo
    1. **Check the FAQ**
    2. **Still stuck?**
  - [M] docs/source/randomization.rst
    Excerpt:
    .. _domain_randomization:
    Domain Randomization
    ====================
    Domain randomization varies physical parameters during training so that policies
    are robust to modeling errors and real-world variation. This guide shows
    how to attach randomization terms to an environment using ``EventTermCfg`` and
    the ``dr`` module.
    Quick Start
    from mjlab.managers.scene_entity_config import SceneEntityCfg
    "asset_cfg": SceneEntityCfg("robot", geom_names=[".*_foot.*"]),
    "ranges": (0.3, 1.2),
    automatically tracks the fields that need to be expanded for per-world
    model). For example, ``dr.geom_friction`` writes to ``sim.model.geom_friction``,
    :header-rows: 1
    :widths: 28 18 34 20
    - MuJoCo field
    - Description
    - Notes
    - ``geom_friction``
    - Sliding, torsional, and rolling friction coefficients
    - Default axis: 0 (tangential only)
    - ``geom_pos``
    - Position of the geom in the parent body frame
    - ``geom_quat``
    - Orientation of the geom frame
    - Accepts roll/pitch/yaw ranges (radians); composes with default
    - ``geom_rgba``
    - Color and transparency (RGBA)
    - ``geom_size``
    - Geom-specific size parameters (radius, half-lengths, etc.)
    - Automatically recomputes ``geom_rbound`` and ``geom_aabb``
    - ``geom_matid``
    - Which baked material the geom renders with
    - Samples uniformly from ``asset_cfg.material_names``
    :header-rows: 1
    :widths: 28 18 34 20
    - MuJoCo field
    - Description
    - Notes
    - ``body_mass``
    - Mass of the body
    - ``body_ipos``
    - Center of mass position relative to the body frame
    - ``body_pos``
    - Position of the body frame in the parent frame
    - ``body_quat``
    - Orientation of the body frame
    - Accepts roll/pitch/yaw ranges (radians); composes with default
    :header-rows: 1
    :widths: 28 18 34 20
    - MuJoCo field
    - Description
    - Notes
    - ``dof_damping``
    - Velocity-proportional damping force (passive)
    - ``do...
  - [M] docs/source/research.rst
    Excerpt:
    .. _research:
    Research
    ========
    Citing mjlab
    ------------
    If you use mjlab in your research, please cite:
    .. code-block:: bibtex
    @article{Zakka_mjlab_A_Lightweight_2026,
    title = {{mjlab: A Lightweight Framework for GPU-Accelerated Robot Learning}},
    url = {https://arxiv.org/abs/2601.22074},
    year = {2026}
    - `HumiMimic: Mimetic Embodiment Transfer of Human-Humanoid Interaction from
    <https://arxiv.org/abs/2610.36615>`_
    - `Delay Randomization Widens the Delay Margin of Learned Humanoid Motion Trackers
    <https://arxiv.org/abs/2610.32277>`_
    - `SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World
    <https://arxiv.org/abs/2610.28480>`_
    (`code <https://github.com/HybridRobotics/supermimic>`_)
    - `Modeling and Understanding Neural Weights of Humanoid Policies with Diffusion
    <https://arxiv.org/abs/2610.20606>`_
    - `Contact-UAN: Unsupervised Actuator Networks as a Residual World Model for Humanoid
    <https://arxiv.org/abs/2610.18991>`_
    - `MimicX: Policy-in-the-Loop Supervision Refinement for Video-Driven Humanoid Motion
    <https://arxiv.org/abs/2610.09055>`_
    - `CoDance: Learning Reactive and Compliant Human-Humanoid Interaction from Video
    <https://arxiv.org/abs/2610.05324>`_
    - `Filter-Aware Fine-Tuning for Safe Humanoid Whole-Body Tracking
    <https://arxiv.org/abs/2610.02341>`_
    - `NEXUS: Perceptive Whole-Body Control for Terrain-Adaptive Teleoperation
    <https://arxiv.org/abs/2609.39000>`_
    - `ForgetMimic: Motion Unlearning for Reinforcement Learning Humanoid Control
    <https://arxiv.org/abs/2609.28378>`_
    (`code <https://github.com/Zili1000/ForgetMimic>`_)
    - `ViBe: Visual Behavior Adaptation for Perceptive Humanoid Whole-Body Control
    <https://arxiv.org/abs/2609.09918>`_
    - `Teleopit: A Full-Embodiment Humanoid Teleoperation System
    <https://arxiv.org/abs/2608.01834>`_
    (`co...
  - [M] docs/source/rewards.rst
    Excerpt:
    .. _rewards:
    Rewards
    =======
    Rewards are the training signal that shapes policy behavior. Each reward
    term is a function that returns a per-environment scalar every step. The
    reward manager computes a weighted sum of all terms and returns it to
    the training framework.
    Each term is registered by name with a ``RewardTermCfg`` that carries
    from mjlab.managers.scene_entity_config import SceneEntityCfg
    "alive": RewardTermCfg(func=rewards.is_alive, weight=1.0),
    func=rewards.joint_torques_l2,
    weight=-1e-4,
    params={"asset_cfg": SceneEntityCfg("robot")},
    :header-rows: 1
    :widths: 28 72
    - Description
    - Returns ``1.0`` for environments that have not terminated this
    - Returns ``1.0`` for environments that terminated due to a
    * - ``joint_torques_l2``
    - Sum of squared actuator forces. Penalizes energy-intensive
    * - ``joint_vel_l2``
    - Sum of squared joint velocities.
    * - ``joint_acc_l2``
    - Sum of squared joint accelerations.
    * - ``action_rate_l2``
    - Sum of squared differences between the current and previous
    * - ``action_acc_l2``
    - Sum of squared second-order action differences. Penalizes
    - Penalty for joint positions exceeding the soft limits. Zero
    - Exponential kernel measuring deviation from the default joint
    positions: ``exp(-mean(error^2 / std^2))``.
    - Sum of positive mechanical power consumed by actuators.
    * - ``flat_orientation_l2``
    - Sum of squares of the x and y components of the projected
    When enabled, the reward manager multiplies each term by the environment
    invariant to simulation frequency: a task running at 50 Hz produces the
    same expected episode return as the same task at 200 Hz, because each
    a class. See :ref:`env-config-term-pattern` for the general pattern.

## v1.6.1
- README / repo positioning excerpt:
![Project banner](https://raw.githubusercontent.com/mujocolab/mjlab/main/docs/source/_static/mjlab-banner.jpg)
# mjlab
[![GitHub Actions](https://img.shields.io/github/actions/workflow/status/mujocolab/mjlab/ci.yml?branch=main)](https://github.com/mujocolab/mjlab/actions/workflows/ci.yml?query=branch%3Amain)
[![Documentation](https://github.com/mujocolab/mjlab/actions/workflows/docs.yml/badge.svg)](https://mujocolab.github.io/mjlab/)
[![License](https://img.shields.io/github/license/mujocolab/mjlab)](https://github.com/mujocolab/mjlab/blob/main/LICENSE)
[![MuJoCo Warp](https://img.shields.io/badge/MuJoCo_Warp-3.11.0-blue)](https://github.com/google-deepmind/mujoco_warp/releases/tag/v3.11.0)
[![Nightly Benchmarks](https://img.shields.io/badge/Nightly-Benchmarks-blue)](https://mujocolab.github.io/mjlab/nightly/)
[![PyPI](https://img.shields.io/pypi/v/mjlab)](https://pypi.org/project/mjlab/)
## Getting Started
mjlab requires an NVIDIA GPU for training. macOS is supported for evaluation only.
For alternative installation methods (PyPI, Docker), see the [Installation Guide](https://mujocolab.github.io/mjlab/main/source/installation.html).
## Training Examples
### 1. Velocity Tracking
Train a Unitree G1 humanoid to follow velocity commands on flat terrain:
uv run train Mjlab-Velocity-Flat-Unitree-G1 --env.scene.num-envs 4096
**Multi-GPU Training:** Scale to multiple GPUs using `--gpu-ids`:
uv run train Mjlab-Velocity-Flat-Unitree-G1 \
--gpu-ids "[0, 1]" \
--env.scene.num-envs 4096
uv run play Mjlab-Velocity-Flat-Unitree-G1 --wandb-run-path your-org/mjlab/run-id
### 2. Motion Imitation
uv run train Mjlab-Tracking-Flat-Unitree-G1 --registry-name your-org/motions/motion-name --env.scene.num-envs 4096
uv run play Mjlab-Tracking-Flat-Unitree-G1 --wandb-run-path your-org/mjlab/r...
- High-signal repository paths at this tag:
  - README.md
  - docs/conf.py
  - docs/index.rst
  - scripts/cloud/README.md
  - scripts/benchmarks/README.md
  - docs/source/faq.rst
  - docs/source/scene.rst
  - docs/source/events.rst
  - docs/source/actions.rst
  - docs/source/metrics.rst
  - docs/source/rewards.rst
  - docs/source/terrain.rst

## v1.6.0
- README / repo positioning excerpt:
![Project banner](https://raw.githubusercontent.com/mujocolab/mjlab/main/docs/source/_static/mjlab-banner.jpg)
# mjlab
[![GitHub Actions](https://img.shields.io/github/actions/workflow/status/mujocolab/mjlab/ci.yml?branch=main)](https://github.com/mujocolab/mjlab/actions/workflows/ci.yml?query=branch%3Amain)
[![Documentation](https://github.com/mujocolab/mjlab/actions/workflows/docs.yml/badge.svg)](https://mujocolab.github.io/mjlab/)
[![License](https://img.shields.io/github/license/mujocolab/mjlab)](https://github.com/mujocolab/mjlab/blob/main/LICENSE)
[![MuJoCo Warp](https://img.shields.io/badge/MuJoCo_Warp-3.11.0-blue)](https://github.com/google-deepmind/mujoco_warp/releases/tag/v3.11.0)
[![Nightly Benchmarks](https://img.shields.io/badge/Nightly-Benchmarks-blue)](https://mujocolab.github.io/mjlab/nightly/)
[![PyPI](https://img.shields.io/pypi/v/mjlab)](https://pypi.org/project/mjlab/)
## Getting Started
mjlab requires an NVIDIA GPU for training. macOS is supported for evaluation only.
For alternative installation methods (PyPI, Docker), see the [Installation Guide](https://mujocolab.github.io/mjlab/main/source/installation.html).
## Training Examples
### 1. Velocity Tracking
Train a Unitree G1 humanoid to follow velocity commands on flat terrain:
uv run train Mjlab-Velocity-Flat-Unitree-G1 --env.scene.num-envs 4096
**Multi-GPU Training:** Scale to multiple GPUs using `--gpu-ids`:
uv run train Mjlab-Velocity-Flat-Unitree-G1 \
--gpu-ids "[0, 1]" \
--env.scene.num-envs 4096
uv run play Mjlab-Velocity-Flat-Unitree-G1 --wandb-run-path your-org/mjlab/run-id
### 2. Motion Imitation
uv run train Mjlab-Tracking-Flat-Unitree-G1 --registry-name your-org/motions/motion-name --env.scene.num-envs 4096
uv run play Mjlab-Tracking-Flat-Unitree-G1 --wandb-run-path your-org/mjlab/r...
- High-signal repository paths at this tag:
  - README.md
  - docs/conf.py
  - docs/index.rst
  - scripts/cloud/README.md
  - scripts/benchmarks/README.md
  - docs/source/faq.rst
  - docs/source/scene.rst
  - docs/source/events.rst
  - docs/source/actions.rst
  - docs/source/metrics.rst
  - docs/source/rewards.rst
  - docs/source/terrain.rst
- Changed high-signal files against previous included release:
  - [M] README.md
    Excerpt:
    ![Project banner](https://raw.githubusercontent.com/mujocolab/mjlab/main/docs/source/_static/mjlab-banner.jpg)
    # mjlab
    [![GitHub Actions](https://img.shields.io/github/actions/workflow/status/mujocolab/mjlab/ci.yml?branch=main)](https://github.com/mujocolab/mjlab/actions/workflows/ci.yml?query=branch%3Amain)
    [![Documentation](https://github.com/mujocolab/mjlab/actions/workflows/docs.yml/badge.svg)](https://mujocolab.github.io/mjlab/)
    [![License](https://img.shields.io/github/license/mujocolab/mjlab)](https://github.com/mujocolab/mjlab/blob/main/LICENSE)
    [![MuJoCo Warp](https://img.shields.io/badge/MuJoCo_Warp-3.11.0-blue)](https://github.com/google-deepmind/mujoco_warp/releases/tag/v3.11.0)
    [![Nightly Benchmarks](https://img.shields.io/badge/Nightly-Benchmarks-blue)](https://mujocolab.github.io/mjlab/nightly/)
    [![PyPI](https://img.shields.io/pypi/v/mjlab)](https://pypi.org/project/mjlab/)
    ## Getting Started
    mjlab requires an NVIDIA GPU for training. macOS is supported for evaluation only.
    For alternative installation methods (PyPI, Docker), see the [Installation Guide](https://mujocolab.github.io/mjlab/main/source/installation.html).
    ## Training Examples
    ### 1. Velocity Tracking
    Train a Unitree G1 humanoid to follow velocity commands on flat terrain:
    uv run train Mjlab-Velocity-Flat-Unitree-G1 --env.scene.num-envs 4096
    **Multi-GPU Training:** Scale to multiple GPUs using `--gpu-ids`:
    uv run train Mjlab-Velocity-Flat-Unitree-G1 \
    --gpu-ids "[0, 1]" \
    --env.scene.num-envs 4096
    uv run play Mjlab-Velocity-Flat-Unitree-G1 --wandb-run-path your-org/mjlab/run-id
    ### 2. Motion Imitation
    uv run train Mjlab-Tracking-Flat-Unitree-G1 --registry-name your-org/motions/motion-name --env.scene.num-envs 4096
    uv run play Mjlab-Tracking-Flat-Unitree-G1 --wandb-run-path your-org/mjlab/r...
  - [M] docs/source/architecture_overview.rst
    Excerpt:
    .. _architecture_overview:
    Architecture Overview
    =====================
    mjlab is organized into two layers: a **simulation layer** that models
    the robot and world, and a **manager layer** that defines the
    reinforcement learning problem on top of it. Understanding this separation
    is the fastest way to build a mental map of the system.
    .. figure:: _static/architecture_diagram.png
    :width: 60%
    `MjSpec <https://mujoco.readthedocs.io/en/stable/programming/modeledit.html>`_.
    `MJCF <https://mujoco.readthedocs.io/en/latest/modeling.html>`_ file
    start from existing MuJoCo models and layer on task-specific configuration
    `MuJoCo Warp <https://mujoco.readthedocs.io/en/stable/mjwarp/index.html>`_,
    MuJoCo's ``MjModel``/``MjData`` paradigm but adds a leading *world*
    be stepped simultaneously. Model parameters are shared across all worlds
    by default, and individual fields can be expanded to vary per-world when
    - :ref:`entity`: a robot, a manipulated object, or a static object such
    optional Python configuration for actuators, collision rules, and
    - :ref:`actuators`: how entities are controlled. Users can wrap actuators
    already defined in MJCF or create new ones from Python configuration.
    - :ref:`sensors`: how the world is observed. Includes MuJoCo-native
    - :ref:`scene`: scene composition and environment placement.
    Environments are configured through ``ManagerBasedRlEnvCfg``, a plain
    dataclass that holds term configuration dictionaries for each manager.
    decimation=4,           # 4 physics steps per policy step
    episode_length_s=20.0,
    - **ObservationManager**: assembles observation groups with configurable
    processing (clipping, noise, delay, history). Supports asymmetric
    - **ActionManager**: routes the policy's output tensor to entity actuators,
    - **RewardManager**: computes a weighted su...
  - [M] docs/source/changelog.rst
    Excerpt:
    =========
    Changelog
    =========
    Upcoming version (not yet released)
    -----------------------------------
    Version 1.6.0 (August 8, 2026)
    ------------------------------
    .. admonition:: Breaking API changes
    - ``CollisionCfg`` now requires ``contype``, ``conaffinity``, ``condim``,
    - ``CommandTerm._update_command`` now takes an ``env_ids`` argument:
    - ``ViewerConfig`` is now keyword-only; positional construction no
    - Upgraded to MuJoCo and MuJoCo Warp 3.11.
    - Upgraded ``rsl-rl-lib`` to 5.4.2.
    - Added ``GeomCfg``, exposed as the ``geoms`` field on ``EntityCfg``, a spec
    editor that matches geoms by name and patches their attributes. Supports
    - Added ``diffuse``, ``specular``, ``ambient``, ``active``, and
    ``attenuation`` fields to ``LightCfg`` for configuring light color and
    - Added ``random``, ``file``, ``cubefiles``, ``gridsize``, ``gridlayout``,
    - Added light domain randomization functions: ``dr.light_diffuse``,
    - Added ``reduce="sum"`` to ``MetricsTermCfg`` for reporting the accumulated
    - Added ``ViewerConfig.geom_group`` and ``ViewerConfig.site_group`` to
    draws. Defaults match MuJoCo's (groups 0 through 2), so rendering is
    unchanged unless configured. Contribution by @bd-mlutter.
    - Added ``dr.mat_texid`` to randomize which texture fills a given
    :width: 30%
    - Bumped ``mujoco`` and ``mujoco-warp`` from 3.10 to 3.11, and regenerated the
    - Bumped ``rsl-rl-lib`` from 5.4.0 to 5.4.2.
    - ``CollisionCfg`` and ``GeomCfg`` now share one write path, and mjlab warns
    - Changed the default MuJoCo Warp render background to solid black
    (``0, 0, 0, 1``), matching MuJoCo's native renderer. Contribution by
    - The offscreen renderer now works on a copy of the ``MjModel``, so its
    - ``ViewerConfig`` is now keyword-only, with fields grouped and documented.
    - ``ViewerConfig.fovy`` now also applies...
  - [M] docs/source/commands.rst
    Excerpt:
    .. _commands:
    Commands
    ========
    Commands specify what the policy should achieve at each moment: a target
    velocity, a reference trajectory, a goal position. The command manager
    generates these signals, resamples them at configurable intervals, and
    passes them to the policy through the observation system.
    Registration
    entity_name="robot",
    resampling_time_range=(3.0, 8.0),
    lin_vel_x=(-1.0, 1.0),
    lin_vel_y=(-1.0, 1.0),
    ang_vel_z=(-0.5, 0.5),
    :header-rows: 1
    :widths: 28 72
    - Description
    - Generates planar velocity commands ``[v_x, v_y, omega_z]``
    sampled uniformly from configurable ranges. Supports a standing
    - Generates a 3D target position for a manipulated object.
    Supports fixed and dynamic difficulty modes. Tracks metrics
    - Streams reference joint positions, velocities, and body poses
    from a pre-recorded ``.npz`` motion clip. Supports three
    start-frame sampling modes: ``"start"`` (always frame 0),
    difficult regions). At reset the robot is initialized from the
    when ``debug_vis=True`` is set in the configuration. The image below
    translucent copy of the robot at the reference pose alongside the
    actual robot.
    :width: 100%
    Viser visualization of the commanded reference motion for the G1 tracking task.
    with a configuration dataclass inheriting from ``CommandTermCfg``. The
    The configuration must implement a ``build(env)`` method that
  - [M] docs/source/faq.rst
    Excerpt:
    .. _faq:
    FAQ & Troubleshooting
    =====================
    This page collects common questions about **platform support**, **performance**,
    **training stability**, and **visualization**, along with practical debugging
    tips and links to further resources.
    Platform Support
    ----------------
    - **Training is not recommended on macOS**, as it lacks GPU acceleration.
    - **Evaluation works**, but is significantly slower than on Linux with CUDA.
    - Windows support may **lag behind** Linux.
    - Windows will be **tested less frequently**, since Linux is the primary
    - Community contributions that improve Windows support are very welcome.
    Not all CUDA versions are supported by MuJoCo Warp.
    - See `mujoco_warp#101 <https://github.com/google-deepmind/mujoco_warp/issues/101>`_
    - **Recommended**: CUDA **12.4+** (for conditional execution support in CUDA
    on the GPU. See `issue #949
    <https://github.com/mujocolab/mjlab/issues/949>`_ for background.
    - **RTX 40-series GPUs** (or newer)
    - **L40s, H100**
    Does mjlab support multi-GPU training?
    Yes, mjlab supports **multi-GPU distributed training** using
    - Use ``--gpu-ids "[0, 1]"`` (or ``--gpu-ids all``) when running the ``train``
    - See the :doc:`training/distributed_training` for configuration details and examples.
    RuntimeError: normal expects all elements of std >= 0.0
    1. **For training stability** - NaN termination
    # In your ManagerBasedRlEnvCfg subclass:
    # Your other terminations...
    (for example, NaNs occur exactly when the agent tries to grasp an object),
    2. **For debugging** - NaN guard
    - Inspect the simulation state at the moment NaNs appear.
    - Build a minimal reproducible example (MRE).
    - Report potential framework bugs to the
    uv run export-scene g1 --output-dir /tmp/g1
    inspection or diffing. This is useful for verifying that task configuration...
  - [M] docs/source/metrics.rst
    Excerpt:
    .. _metrics:
    Metrics
    =======
    The metrics manager logs per-step scalar values as episode averages. Unlike
    rewards, metrics carry no weight and are not scaled by the step duration.
    They exist purely for diagnostics: tracking quantities such as tracking
    error, contact forces, or energy consumption alongside reward curves
    without influencing the optimization.
    ``ManagerBasedRlEnvCfg``. The configuration is minimal: a callable and an
    params={"asset_cfg": SceneEntityCfg("robot")},
    1. The step counter increments for all environments.
    2. Each term function is called with the current environment state.
    3. The returned per-environment values are added to the running sums.
    - ``"mean"`` (default): divides the accumulated sum by the step count for
    - ``"last"``: reports the value from the final step of the episode. This is
    useful for binary success metrics (such as whether the robot is standing)
    - ``"max"``: reports the highest value seen during the episode, useful for
    - ``"sum"``: reports the accumulated total over the episode without dividing
    which writes them to the configured logger. In a typical training run they
    from mjlab.managers.scene_entity_config import SceneEntityCfg
    asset_cfg: SceneEntityCfg = SceneEntityCfg("robot"),
    robot = env.scene[asset_cfg.name]
    return robot.data.root_link_pos_w[:, 2]
  - [M] docs/source/randomization.rst
    Excerpt:
    .. _domain_randomization:
    Domain Randomization
    ====================
    Domain randomization varies physical parameters during training so that policies
    are robust to modeling errors and real-world variation. This guide shows
    how to attach randomization terms to an environment using ``EventTermCfg`` and
    the ``dr`` module.
    Quick Start
    from mjlab.managers.scene_entity_config import SceneEntityCfg
    "asset_cfg": SceneEntityCfg("robot", geom_names=[".*_foot.*"]),
    "ranges": (0.3, 1.2),
    automatically tracks the fields that need to be expanded for per-world
    model). For example, ``dr.geom_friction`` writes to ``sim.model.geom_friction``,
    :header-rows: 1
    :widths: 28 18 34 20
    - MuJoCo field
    - Description
    - Notes
    - ``geom_friction``
    - Sliding, torsional, and rolling friction coefficients
    - Default axis: 0 (tangential only)
    - ``geom_pos``
    - Position of the geom in the parent body frame
    - ``geom_quat``
    - Orientation of the geom frame
    - Accepts roll/pitch/yaw ranges (radians); composes with default
    - ``geom_rgba``
    - Color and transparency (RGBA)
    - ``geom_size``
    - Geom-specific size parameters (radius, half-lengths, etc.)
    - Automatically recomputes ``geom_rbound`` and ``geom_aabb``
    - ``geom_matid``
    - Which baked material the geom renders with
    - Samples uniformly from ``asset_cfg.material_names``
    :header-rows: 1
    :widths: 28 18 34 20
    - MuJoCo field
    - Description
    - Notes
    - ``body_mass``
    - Mass of the body
    - Triggers ``set_const`` recomputation
    - ``body_ipos``
    - Center of mass position relative to the body frame
    - Triggers ``set_const``
    - ``body_pos``
    - Position of the body frame in the parent frame
    - Triggers ``set_const_0``
    - ``body_quat``
    - Orientation of the body frame
    - Accepts roll/pitch/yaw ranges (radians); composes with default;
    triggers ``set_const_0``
    :header-rows: 1
    :widths: 28 1...
  - [M] docs/source/research.rst
    Excerpt:
    .. _research:
    Research
    ========
    Citing mjlab
    ------------
    If you use mjlab in your research, please cite:
    .. code-block:: bibtex
    @article{Zakka_mjlab_A_Lightweight_2026,
    title = {{mjlab: A Lightweight Framework for GPU-Accelerated Robot Learning}},
    url = {https://arxiv.org/abs/2601.22074},
    year = {2026}
    :header-rows: 1
    :widths: 60 30 10
    - Authors
    - Year
    <https://arxiv.org/abs/2602.03205>`_
    - Han, Wang, Zhang, Liu, Luo, Bai, Li
    - 2026
    Trajectory Optimization <https://arxiv.org/abs/2602.06827>`_
    - Dhedin, Taouil, Omar, Yu, Tao, Dai, Khadiv
    - 2026
    Teleoperation <https://arxiv.org/abs/2602.15060>`_
    - Zhu, Cai, Yang, Ren, Xie, Wang, Wu, et al.
    - 2026
    Dodgeball <https://arxiv.org/abs/2607.28623>`_
    (`code <https://github.com/lzyang2000/perceptive_cbf_rl>`_)
    - Yang, Li, Ames
    - 2026
    :header-rows: 1
    :widths: 35 65
    - Description
    - Locomotion fork for the Asimov bipedal robot.
    - H1 locomotion across multiple tasks with robustness to upper body disturbances.
    - Musculoskeletal simulation integration with MyoSuite.
    - Velocity control for the Upkie wheeled biped.
    * - `unitreerobotics/unitree_rl_mjlab <https://github.com/unitreerobotics/unitree_rl_mjlab>`_
    - Official Unitree RL environments for Go2, G1, and H1\_2.
    * - `pal-robotics/pal_mjlab <https://github.com/pal-robotics/pal_mjlab>`_
    - PAL Robotics robots and tasks.
    - Sim to real RL for in hand cube rotation with the LEAP Hand.
    - mjlab ver...

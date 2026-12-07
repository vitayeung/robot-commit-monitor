# google-deepmind/mujoco Release Roadmap Reference

- 仓库: `google-deepmind/mujoco`
- 对应主报告: `google-deepmind_mujoco_release_roadmap.md`
- 统计窗口: 最近一年
- 生成策略: GitHub release body + 外链文档摘录 + 相邻 release tag 的 GitHub compare 摘要
- 版本总数: 17
- 正式版数量: 17
- 预发布版数量: 0
- 外链文档覆盖版本数: 16
- compare 摘要覆盖版本数: 16
- 最新版本: 4.1.0 (2026-12-02 00:22:28 CST)
- 最早纳入统计版本: 3.5.0 (2026-02-13 09:20:28 CST)

## 分析策略决策
- 请求模式: `auto`
- 最终策略: `L1: Release-first`
- 证据充分性评分: 1/6
- 触发规则: migration_risk_high
- 决策说明:
  - MuJoCo 当前优先问题是窗口过滤与反推测质量控制，不默认用源码增强解决。
  - 证据充分性评分 1/6，触发规则: migration_risk_high。
  - 因此主脚本保持 L1，避免在主流程里默认引入额外源码分析成本。

## Release 时间线
- 2026-12-02 00:22:28 CST | 4.1.0 | 正式版
- 2026-11-11 23:47:30 CST | 4.0.1 | 正式版
- 2026-11-06 23:39:53 CST | 4.0.0 | 正式版
- 2026-10-23 05:45:20 CST | 3.17.0 | 正式版
- 2026-10-14 17:29:02 CST | 3.16.0 | 正式版
- 2026-10-05 22:58:18 CST | 3.15.0 | 正式版
- 2026-09-23 00:52:58 CST | 3.14.0 | 正式版
- 2026-09-09 23:03:05 CST | 3.13.0 | 正式版
- 2026-08-20 19:11:59 CST | 3.12.0 | 正式版
- 2026-07-28 09:17:52 CST | 3.11.0 | 正式版
- 2026-06-23 01:04:32 CST | 3.10.0 | 正式版
- 2026-05-27 22:46:14 CST | 3.9.0 | 正式版
- 2026-05-11 21:59:30 CST | 3.8.1 | 正式版
- 2026-04-25 07:03:38 CST | 3.8.0 | 正式版
- 2026-04-14 21:03:47 CST | 3.7.0 | 正式版
- 2026-03-11 09:53:34 CST | 3.6.0 | 正式版
- 2026-02-13 09:20:28 CST | 3.5.0 | 正式版

## 证据附录

### 4.1.0
- 标题: 4.1.0
- 类型: 正式版
- 发布时间: 2026-12-02 00:22:28 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/4.1.0
- GitHub release body:
# Version 4.1.0 (December 1, 2026)

## Significant new features

1. Substantially improved CPU stepping performance in both double and single precision, averaging ~1.4x faster on x86-64
   and ARM64 across our benchmark suite, including ~1.3x (~1.6x ARM64) on Unitree G1 with hands, ~2.1x on ALOHA, and
   ~2.2x (~2.5x ARM64) on Shadow Hand. Continuous CPU performance across commits can be tracked at
   [mjbench](https://mjbench.pages.dev/) (maintained by [@kevinzakka](https://github.com/kevinzakka)):

   - **Portable SIMD infrastructure and vectorized kernels:** Added a 4-wide SIMD layer (`mjtNum4` in
     `engine_simd.h`; [`6a6595c`](https://github.com/google-deepmind/mujoco/commit/6a6595c), [`d4c37d5`](https://github.com/google-deepmind/mujoco/commit/d4c37d5)) supporting AVX/FMA, ARM NEON, WebAssembly SIMD128, and a
     scalar fallback across both double and single precision (`mjUSESINGLE`, [`298d367`](https://github.com/google-deepmind/mujoco/commit/298d367)), replacing the legacy
     double-precision AVX-only BLAS header ([`e603d5f`](https://github.com/google-deepmind/mujoco/commit/e603d5f)). Vectorized hot kernels across dense and sparse linear
     algebra ([`c4b0610`](https://github.com/google-deepmind/mujoco/commit/c4b0610), [`17cb305`](https://github.com/google-deepmind/mujoco/commit/17cb305), [`6f5bbec`](https://github.com/google-deepmind/mujoco/commit/6f5bbec), [`596c94b`](https://github.com/google-deepmind/mujoco/commit/596c94b), [`90c2ad5`](https://github.com/google-deepmind/mujoco/commit/90c2ad5)), the primal
     solver and constraint regularization ([`6c9e627`](https://github.com/google-deepmind/mujoco/commit/6c9e627), [`9995525`](https://github.com/google-deepmind/mujoco/commit/9995525), [`ec0384c`](https://github.com/google-deepmind/mujoco/commit/e...
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/stable/XMLreference.html#tendon-spatial
    XML Reference - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    This chapter is the reference manual for the MJCF modeling language used in MuJoCo.
    The dropdown below summarizes the XML elements and their attributes in MJCF. All information in MJCF is entered through
    An array of N integers. If N is omitted it equals 1.
    An array of N real-valued numbers. If N is omitted it equals 1.
    In addition to having a data type, attributes can be required or optional. Optional attributes can have internal
    This state is different from any valid setting that can be entered in the XML. This mechanism enables the compiler to
    appropriate action. Some attributes have internal defaults (usually 0) which are not actually allowed by the
    compiler. When such attributes become relevant in a given context, they must be set to allowed values.
    MuJoCo does not fix a system of units, seeUnits are unspecified. The table below gives the physical dimension of every
    ball joints are read in the unit set bycompiler/angle. Other angles are radians,
    for slide joints and spatial tendons. The coordinate of afixed tendoniscoeftimes the coordinates of its joints.
    The generalized force conjugate to\(Q\), of dimension\(M\,L^2\,T^{-2}\,Q^{-1}\): a torque when\(Q\)is an angle, a force when it is a length.
    element, for example the outputs selected by a sensor’sdata;othermarks quantities not expressible in these
    \(1,\ 1,\ L,\ 1,\ 1\)
    \(1,\ 1,\ L,\ L,\ L\)
    \(1,\ 1,\ 1,\ A\)
    \(1,\ 1,\ Q,\ 1,\ 1\)
    \(L\,T^{-1},\ L\,T^{-1},\ L\,T^{-1},\ A\,T^{-1},\ A\,T^{-1},\ A\,T^{-1}\)
    \(L,\ L,\ L,\ 1,\ 1,\ 1,\ 1\)
    \(F\,Q^{-1},\ F\,T\,Q^{-1},\ F,\ F,\ Q\,T^{-1}\)
    The schema is also emitted as anXML Schema(XSD) document, generated from the
    same source of truth and checked in assrc/xml/generated/mjcf.xsd.
    To enable this in VS Code, install the Red HatXML extension(or the same extension fromOpen VSXin forks such as Cursor and VSCodium) and reference
    <mujocoxmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/google-deepmind/mujoco/refs/heads/main/src/xml/generated/mjcf.xsd">
    that the compiler rejects. Constraints that XSD 1.0 cannot express – child cardinality and presence constraints
    In the remainder of this chapter we describe all valid MJCF elements and their attributes. Some elements can be used in
    prefix in the documentation below.
    These elements are not strictly part of the low-level MJCF format definition, but rather instruct the compiler to
    saving the XML; the exception isframe, which is preserved. There are currently five meta-elements in
    schema, but serve to procedurally generate other MJCF elements.
    (underworldbody). At compile time the transformation is accumulated into the frame’s direct children;
    offsets, adding namespace suffixes to avoid name collisions. Appended suffix strings are integers in the
    replicating 200 times, suffixes will be
    follow the layout of the compiled model. If the enclosed tree containsattachelements, the
    keyframes of the attached model are added once, namespaced by theattachelement only, and set the state of the
    The namespace separator. This optional string is prepended to the namespace suffix string. Note that for nested
    replicate elements, the innermost namespace suffixes are appended first.
    <mujoco><worldbody><replicatecount="2"offset="0 1 0"euler="90 0 0"><replicatecount="2"sep="-"offset="1 0 0"euler="0 90 0"><geomname="Alice"size=".1"/></replicate></replicate></worldbody><sensor><accelerometername="Bob"site="Alice"/></sensor></mujoco>
  - https://mujoco.readthedocs.io/en/stable/XMLreference.html#spatial-geom
    XML Reference - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    This chapter is the reference manual for the MJCF modeling language used in MuJoCo.
    The dropdown below summarizes the XML elements and their attributes in MJCF. All information in MJCF is entered through
    An array of N integers. If N is omitted it equals 1.
    An array of N real-valued numbers. If N is omitted it equals 1.
    In addition to having a data type, attributes can be required or optional. Optional attributes can have internal
    This state is different from any valid setting that can be entered in the XML. This mechanism enables the compiler to
    appropriate action. Some attributes have internal defaults (usually 0) which are not actually allowed by the
    compiler. When such attributes become relevant in a given context, they must be set to allowed values.
    MuJoCo does not fix a system of units, seeUnits are unspecified. The table below gives the physical dimension of every
    ball joints are read in the unit set bycompiler/angle. Other angles are radians,
    for slide joints and spatial tendons. The coordinate of afixed tendoniscoeftimes the coordinates of its joints.
    The generalized force conjugate to\(Q\), of dimension\(M\,L^2\,T^{-2}\,Q^{-1}\): a torque when\(Q\)is an angle, a force when it is a length.
    element, for example the outputs selected by a sensor’sdata;othermarks quantities not expressible in these
    \(1,\ 1,\ L,\ 1,\ 1\)
    \(1,\ 1,\ L,\ L,\ L\)
    \(1,\ 1,\ 1,\ A\)
    \(1,\ 1,\ Q,\ 1,\ 1\)
    \(L\,T^{-1},\ L\,T^{-1},\ L\,T^{-1},\ A\,T^{-1},\ A\,T^{-1},\ A\,T^{-1}\)
    \(L,\ L,\ L,\ 1,\ 1,\ 1,\ 1\)
    \(F\,Q^{-1},\ F\,T\,Q^{-1},\ F,\ F,\ Q\,T^{-1}\)
    The schema is also emitted as anXML Schema(XSD) document, generated from the
    same source of truth and checked in assrc/xml/generated/mjcf.xsd.
    To enable this in VS Code, install the Red HatXML extension(or the same extension fromOpen VSXin forks such as Cursor and VSCodium) and reference
    <mujocoxmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/google-deepmind/mujoco/refs/heads/main/src/xml/generated/mjcf.xsd">
    that the compiler rejects. Constraints that XSD 1.0 cannot express – child cardinality and presence constraints
    In the remainder of this chapter we describe all valid MJCF elements and their attributes. Some elements can be used in
    prefix in the documentation below.
    These elements are not strictly part of the low-level MJCF format definition, but rather instruct the compiler to
    saving the XML; the exception isframe, which is preserved. There are currently five meta-elements in
    schema, but serve to procedurally generate other MJCF elements.
    (underworldbody). At compile time the transformation is accumulated into the frame’s direct children;
    offsets, adding namespace suffixes to avoid name collisions. Appended suffix strings are integers in the
    replicating 200 times, suffixes will be
    follow the layout of the compiled model. If the enclosed tree containsattachelements, the
    keyframes of the attached model are added once, namespaced by theattachelement only, and set the state of the
    The namespace separator. This optional string is prepended to the namespace suffix string. Note that for nested
    replicate elements, the innermost namespace suffixes are appended first.
    <mujoco><worldbody><replicatecount="2"offset="0 1 0"euler="90 0 0"><replicatecount="2"sep="-"offset="1 0 0"euler="0 90 0"><geomname="Alice"size=".1"/></replicate></replicate></worldbody><sensor><accelerometername="Bob"site="Alice"/></sensor></mujoco>
- Compare 摘要: 4.0.1 -> 4.1.0
  - commits: 301
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 13363
  - deletions: 3413
  - top directories: .github, BUILD.bazel, CMakeLists.txt, MODULE.bazel, README.md, cmake
  - representative files:
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_flex.py (modified, +1283/-1135)
    - doc/skills/deformables/scripts/benchmark_flex.py (added, +1956/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/constraint.py (modified, +1062/-682)
    - mjx/mujoco/mjx/_src/smooth_test.py (modified, +902/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_primitive_core.py (modified, +438/-435)
    - doc/skills/deformables/scripts/skill_claims_test.py (added, +601/-0)
    - doc/skills/deformables/references/benchmarks.md (added, +542/-0)
    - doc/skills/deformables/SKILL.md (added, +517/-0)

### 4.0.1
- 标题: 4.0.1
- 类型: 正式版
- 发布时间: 2026-11-11 23:47:30 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/4.0.1
- GitHub release body:
# Version 4.0.1 (November 11, 2026)

## Compiler

1. [`21a076966`](https://github.com/google-deepmind/mujoco/commit/21a076966) Added [`mjs_getInStringVec`](https://mujoco.readthedocs.io/en/stable/APIreference/functions.html#mjs_getInStringVec) to read entries from an [mjStringVec](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html#mjStringVec) by index.

## Python bindings

2. [`a937a4f91`](https://github.com/google-deepmind/mujoco/commit/a937a4f91) Enabled the MuJoCo Studio Web Viewer (`mujoco-studio --gfx=web` and
   `mujoco.studio.launch_web`) on Windows by shipping the precompiled browser client in a platform-independent
   `mujoco-studio-wasm` wheel installed automatically by `mujoco-studio`.

## Bug fixes

3. [`9ae9bad01`](https://github.com/google-deepmind/mujoco/commit/9ae9bad01) Fixed a bug in the sparse Cholesky factorization introduced in 4.0.0, which merged rows with
   different descendants into one supernode and gave the Newton solver a wrong Hessian factor when the constraint
   Jacobian is sparse, causing slow convergence, wrong accelerations and divergence ([#3767](https://github.com/google-deepmind/mujoco/issues/3767)).

4. [`144ede984`](https://github.com/google-deepmind/mujoco/commit/144ede984) [`mj_loadAllPluginLibraries`](https://mujoco.readthedocs.io/en/stable/APIreference/functions.html#mj_loadAllPluginLibraries) now skips a dynamic library that fails to load with a warning
   instead of calling [`mju_error`](https://mujoco.readthedocs.io/en/stable/APIreference/functions_override.html#mju_error), so one unloadable library in the plugin directory no longer aborts
   [simulate](https://mujoco.readthedocs.io/en/stable/programming/samples.html#saSimulate) at startup. In the 4.0.0 macOS and Linux archives this happened with the USD...
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html#mjStringVec
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    Enums used by theclassic renderer.
    Enums used by thefilament renderer.
    Enums used byengine plugins.
    Note that the API does not use these enum types directly. Instead it uses ints, and the documentation/comments state
    that certain ints correspond to certain enum types. This is because we want the API to be compiler-independent, and
    the C standard does not dictate how many bytes must be used to represent an enum type. Nevertheless, for improved
    readability, we recommend using these types when calling API functions which take them as arguments.
    Structs used by theclassic renderer.
    Structs used by thefilament renderer.
    Structs used byengine plugins.
    will not change how the library was compiled, and instead will
    result in numerous link errors. In general, the header files distributed with precompiled MuJoCo should never be
    changed by the user.
    // floating point data type and minval#ifndef mjUSESINGLEtypedefdoublemjtNum;#define mjMINVAL    1E-15// minimum value in any denominator#elsetypedeffloatmjtNum;#define mjMINVAL    1E-15f#endif
    Constants which are powers of 2. They are used as bitmasks for the field
    typedefenummjtDisableBit{// disable default feature bitflagsmjDSBL_CONSTRAINT=1<<0,// entire constraint solvermjDSBL_EQUALITY=1<<1,// equality constraintsmjDSBL_FRICTIONLOSS=1<<2,// joint and tendon frictionloss constraintsmjDSBL_LIMIT=1<<3,// joint and tendon limit constraintsmjDSBL_CONTACT=1<<4,// contact constraintsmjDSBL_SPRING=1<<5,// passive spring forcesmjDSBL_DAMPER=1<<6,// passive damping forcesmjDSBL_GRAVITY=1<<7,// gravitational forcesmjDSBL_CLAMPCTRL=1<<8,// clamp control to specified rangemjDSBL_WARMSTART=1<<9,// warmstart constraint solvermjDSBL_FILTERPARENT=1<<10,// remove collisions with parent bodymjDSBL_ACTUATION=1<<11,// apply actuation forcesmjDSBL_REFSAFE=1<<12,// integrator safety: make ref[0]>=2*timestepmjDSBL_SENSOR=1<<13,// sensorsmjDSBL_MIDPHASE=1<<14,// mid-phase collision filteringmjDSBL_EULERDAMP=1<<15,// implicit integration of joint damping in Euler integratormjDSBL_AUTORESET=1<<16,// automatic reset when numerical issues are detectedmjDSBL_NATIVECCD=1<<17,// native convex collision detectionmjDSBL_ISLAND=1<<18,// constraint island discoverymjDSBL_MULTICCD=1<<19,// multiple CCD contact pointsmjNDISABLE=20// number of disable flags}mjtDisableBit;
    typedefenummjtEnableBit{// enable optional feature bitflagsmjENBL_OVERRIDE=1<<0,// override contact parametersmjENBL_ENERGY=1<<1,// energy computationmjENBL_FWDINV=1<<2,// record solver statisticsmjENBL_INVDISCRETE=1<<3,// discrete-time inverse dynamicsmjENBL_SLEEP=1<<4,// sleepingmjENBL_DIAGEXACT=1<<5,// exact diagonal of constraint inertiamjENBL_IPC=1<<6,// IPC flex contact mode of the discrete integratormjENBL_SPECULATIVE=1<<7,// speculative contactsmjNENABLE=8// number of enable flags}mjtEnableBit;
    represented as unit quaternions - which have 4 positional coordinates but 3 degrees of freedom each.
    typedefenummjtJoint{// type of degree of freedommjJNT_FREE=0,// global position and orientation (quat)       (7)mjJNT_BALL,// orientation (quat) relative to parent        (4)mjJNT_SLIDE,// sliding distance along body-fixed axis       (1)mjJNT_HINGE// rotation angle (rad) around body-fixed axis  (1)}mjtJoint;
    Geometric types supported by MuJoCo. The first group are “official” geom types that can be used in the model. The
    second group are geom types that cannot be used in the model but are used by the visualizer to add decorative
    typedefenummjtGeom{// type of geometric shape// regular geom typesmjGEOM_PLANE=0,// planemjGEOM_HFIELD,// height fieldmjGEOM_SPHERE,// spheremjGEOM_CAPSULE,// capsulemjGEOM_ELLIPSOID,// ellipsoidmjGEOM_CYLINDER,// cylindermjGEOM_BOX,// boxmjGEOM_MESH,// meshmjGEOM_SDF,// signed distance fieldmjNGEOMTYPES,// number of regular geom types// rendering-only geom types: not used in mjModel, not counted in mjNGEOMTYPESmjGEOM_ARROW=100,// arrowmjGEOM_ARROW1,// arrow without wedgesmjGEOM_ARROW2,// arrow in both directionsmjGEOM_LINE,// linemjGEOM_LINEBOX,// box with line edgesmjGEOM_FLEX,// flexmjGEOM_SKIN,// skinmjGEOM_LABEL,// text labelmjGEOM_TRIANGLE,// trianglemjGEOM_DISC,// disc or annulus (outer, inner radius)mjGEOM_NONE=1001// missing geom type}mjtGeom;
    typedefenummjtProjection{// type of camera projectionmjPROJ_PERSPECTIVE=0,// perspectivemjPROJ_ORTHOGRAPHIC,// orthographicmjPROJ_FISHEYE// fisheye (Kannala-Brandt)}mjtProjection;
    typedefenummjtCamLight{// tracking mode for camera and lightmjCAMLIGHT_FIXED=0,// pos and rot fixed in bodymjCAMLIGHT_TRACK,// pos tracks body, rot fixed in globalmjCAMLIGHT_TRACKCOM,// pos tracks subtree com, rot fixed in bodymjCAMLIGHT_TARGETBODY,// pos fixed in body, rot tracks target bodymjCAMLIGHT_TARGETBODYCOM// pos fixed in body, rot tracks target subtree com}mjtCamLight;
    typedefenummjtLightType{// type of lightmjLIGHT_SPOT=0,// spotmjLIGHT_DIRECTIONAL,// directionalmjLIGHT...
- Compare 摘要: 4.0.0 -> 4.0.1
  - commits: 47
  - files changed: 193
  - additions: 4864
  - deletions: 17201
  - top directories: .github, .readthedocs.yml, CMakeLists.txt, MODULE.bazel, README.md, cmake
  - representative files:
    - python/mujoco/studio/netimgui/Code/ServerApp/Source/Fonts/Roboto_Medium.cpp (removed, +0/-4828)
    - python/mujoco/studio/netimgui/Code/ServerApp/Source/NetImguiServer_UI.cpp (removed, +0/-1178)
    - python/mujoco/studio/netimgui/Code/Client/Private/NetImgui_Client.cpp (removed, +0/-1081)
    - python/mujoco/studio/netimgui/Code/Client/Private/NetImgui_Api.cpp (removed, +0/-952)
    - model/flex/bag_hoop.xml (added, +922/-0)
    - python/mujoco/studio/web/ui_codec.cc (added, +846/-0)
    - python/mujoco/studio/web/headless_ui_session_test.cc (added, +699/-0)
    - python/mujoco/studio/netimgui/Code/ServerApp/Source/NetImguiServer_RemoteClient.cpp (removed, +0/-670)

### 4.0.0
- 标题: 4.0.0
- 类型: 正式版
- 发布时间: 2026-11-06 23:39:53 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/4.0.0
- GitHub release body:
# Version 4.0.0 (November 6, 2026)

> [!IMPORTANT]
> **Read the [MuJoCo 4.0 announcement](https://github.com/google-deepmind/mujoco/discussions/3773)** for an overview of everything new since 3.0, the interactive showcase at [mujoco.org](https://mujoco.org), [MuJoCo Live](https://live.mujoco.org) browser demos, visual showcases, and maintainer Q&A.

<a href="https://mujoco.readthedocs.io/en/stable/computation/speculative.html#spadvancement"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/google-deepmind/mujoco/main/doc/images/changelog/speculative_advancement_dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/google-deepmind/mujoco/main/doc/images/changelog/speculative_advancement_light.svg"><img src="https://raw.githubusercontent.com/google-deepmind/mujoco/main/doc/images/changelog/speculative_advancement_light.svg" width="50%" align="right"></picture></a>

## Significant new features

1. [`89daf8d19`](https://github.com/google-deepmind/mujoco/commit/89daf8d19) Added the [speculative](https://mujoco.readthedocs.io/en/stable/XMLreference.html#option-flag-speculative) enable flag for [speculative contacts](https://mujoco.readthedocs.io/en/stable/computation/speculative.html) to prevent fast-moving convex geoms from tunneling through thin obstacles within a single
   timestep. On the right, one step of conservative advancement between two rotating boxes. See
   [model/speculative/](https://github.com/google-deepmind/mujoco/tree/main/model/speculative/) for examples.

<br clear="both">

2. Added elasto-plasticity, with stateful plastic deformation stored in `mjData.plastic` (`mjSTATE_PLASTIC`):

   - [`e140c026f`](https://github.com/google-deepmind/mujoco/commit/e140c026f) Ide...
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/stable/XMLreference.html#option-flag-speculative
    XML Reference - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    This chapter is the reference manual for the MJCF modeling language used in MuJoCo.
    The dropdown below summarizes the XML elements and their attributes in MJCF. All information in MJCF is entered through
    An array of N integers. If N is omitted it equals 1.
    An array of N real-valued numbers. If N is omitted it equals 1.
    In addition to having a data type, attributes can be required or optional. Optional attributes can have internal
    This state is different from any valid setting that can be entered in the XML. This mechanism enables the compiler to
    appropriate action. Some attributes have internal defaults (usually 0) which are not actually allowed by the
    compiler. When such attributes become relevant in a given context, they must be set to allowed values.
    MuJoCo does not fix a system of units, seeUnits are unspecified. The table below gives the physical dimension of every
    ball joints are read in the unit set bycompiler/angle. Other angles are radians,
    for slide joints and spatial tendons. The coordinate of afixed tendoniscoeftimes the coordinates of its joints.
    The generalized force conjugate to\(Q\), of dimension\(M\,L^2\,T^{-2}\,Q^{-1}\): a torque when\(Q\)is an angle, a force when it is a length.
    element, for example the outputs selected by a sensor’sdata;othermarks quantities not expressible in these
    \(1,\ 1,\ L,\ 1,\ 1\)
    \(1,\ 1,\ L,\ L,\ L\)
    \(1,\ 1,\ 1,\ A\)
    \(1,\ 1,\ Q,\ 1,\ 1\)
    \(L\,T^{-1},\ L\,T^{-1},\ L\,T^{-1},\ A\,T^{-1},\ A\,T^{-1},\ A\,T^{-1}\)
    \(L,\ L,\ L,\ 1,\ 1,\ 1,\ 1\)
    \(F\,Q^{-1},\ F\,T\,Q^{-1},\ F,\ F,\ Q\,T^{-1}\)
    The schema is also emitted as anXML Schema(XSD) document, generated from the
    same source of truth and checked in assrc/xml/generated/mjcf.xsd.
    To enable this in VS Code, install the Red HatXML extension(or the same extension fromOpen VSXin forks such as Cursor and VSCodium) and reference
    <mujocoxmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/google-deepmind/mujoco/refs/heads/main/src/xml/generated/mjcf.xsd">
    that the compiler rejects. Constraints that XSD 1.0 cannot express – child cardinality and presence constraints
    In the remainder of this chapter we describe all valid MJCF elements and their attributes. Some elements can be used in
    prefix in the documentation below.
    These elements are not strictly part of the low-level MJCF format definition, but rather instruct the compiler to
    saving the XML; the exception isframe, which is preserved. There are currently five meta-elements in
    schema, but serve to procedurally generate other MJCF elements.
    (underworldbody). At compile time the transformation is accumulated into the frame’s direct children;
    offsets, adding namespace suffixes to avoid name collisions. Appended suffix strings are integers in the
    replicating 200 times, suffixes will be
    follow the layout of the compiled model. If the enclosed tree containsattachelements, the
    keyframes of the attached model are added once, namespaced by theattachelement only, and set the state of the
    The namespace separator. This optional string is prepended to the namespace suffix string. Note that for nested
    replicate elements, the innermost namespace suffixes are appended first.
    <mujoco><worldbody><replicatecount="2"offset="0 1 0"euler="90 0 0"><replicatecount="2"sep="-"offset="1 0 0"euler="0 90 0"><geomname="Alice"size=".1"/></replicate></replicate></worldbody><sensor><accelerometername="Bob"site="Alice"/></sensor></mujoco>
  - https://mujoco.readthedocs.io/en/stable/computation/speculative.html
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    normal contacts and are treated the same by the solver. They are produced by the following pipeline:
    Conservative advancementsweeps candidate geom pairs to determine the time of impact (TOI)\(0 < t < 1\)as a fraction of the timestep.
    Effective contact distanceinverts the solver’s reference acceleration equation
    solver arrests\((1 - t)\)of the relative normal velocity over the step and lands the geom on the contact
    surface at\(t = 1\).
    Enabling speculative contacts adds scene-dependent collision overhead per step, scaling with the number of geoms whose
    evaluated, and because acceleration contributes an\(O(\Delta t^2)\)displacement over a single step compared to
    fraction\(t \in [0, 1]\)of the timestep. Writing\(p = x_2 - x_1\)for the initial center separation and\(v = \Delta x_2 - \Delta x_1\)for the relative linear displacement over the step, the relative center trajectory
    is\(r(t) = p + t v\). We find the global minimizer\(\tau\)of\(\|r(t)\|^2\)on\([0, 1]\)by finding
    the root\(t^*\)of the derivative\(\frac{d}{dt}\|r(t)\|^2 = 2(p + t v) \cdot v = 0\):
    0,   & \phantom{0 \lt {}} t^* \le 0 \\
    t^*, & 0 \lt t^* \lt 1 \\
    1,   & 1 \le t^*
    \qquad \text{where } t^* = -\frac{p \cdot v}{\|v\|^2}
    The pair is pruned if\(\|r(\tau)\| > r_{\text{bound},1} + r_{\text{bound},2} + \text{margin} + \text{gap}\). When
    endpoints\(t \in \{0, 1\}\), pruning the pair if\(\min(d_0,\, d_0 + n \cdot \Delta x) > r_{\text{bound}} + \text{margin} + \text{gap}\).
    \[\big[\text{lo}_j + \min(0, \Delta x \cdot \hat{u}_j) - \text{margin},\;
    \text{hi}_j + \max(0, \Delta x \cdot \hat{u}_j) + \text{margin}\big]
    compile time, mid-phase BVH tree traversal is bypassed for body pairs containing a fast-moving geom so that swept geom
    There are many approaches to computing the time of impact (see Erin Catto’sGDC 2013 presentationfor an overview). In
    one geom in the pair exceeds the fast-sweep threshold, we use a unilateral,directed conservative advancementalgorithm to find the time of impact\(t \in (0, 1)\).
    Basic: Sphere & Box (Δω = 0)Complex: Two Rotating Boxes (Δω ≠ 0)
    closest witness points\((x_1(t), x_2(t))\), and separating unit normal\(n = (x_2(t) - x_1(t)) / \text{dist}(t)\)(pointing from geom 1 to geom 2) at the current advanced poses. By the
    Separating Axis Theorem (SAT), the supporting planes perpendicular to\(n\)at\(x_1(t)\)and\(x_2(t)\)bound every pair of points\(p_1(t) \in \text{geom } 1\)and\(p_2(t) \in \text{geom } 2\)along\(n\):
    \[(p_2(t) - p_1(t)) \cdot n \;\ge\; (x_2(t) - x_1(t)) \cdot n \;=\; \text{dist}(t)
    geom\(i\)lies within its bounding sphere of radius\(r_{\text{bound},i}\)centered at\(c_i\)(\(\|p_i - c_i\| \le r_{\text{bound},i}\)) and\(\|n\| = 1\), each rotational term satisfies\(\big|n \cdot (\Delta \omega_i \times (p_i - c_i))\big| \le \|\Delta \omega_i\| \, r_{\text{bound},i}\).
    Projecting the relative closing velocity\(\dot{p}_1 - \dot{p}_2\)onto the fixed axis\(n\)therefore gives an
    n \cdot (\dot{p}_1 - \dot{p}_2)
    &= n \cdot (\Delta x_1 - \Delta x_2)
    + n \cdot \big(\Delta \omega_1 \times (p_1 - c_1)\big)
    - n \cdot \big(\Delta \omega_2 \times (p_2 - c_2)\big) \\
    &\le n \cdot (\Delta x_1 - \Delta x_2)
    + \|\Delta \omega_1\| \, r_{\text{bound},1}
    + \|\Delta \omega_2\| \, r_{\text{bound},2}
    Unlike the worst-case isotropic sweep\(s_1 + s_2\)—which bounds linear motion in all directions and stalls when a
    geom moves rapidly tangentially while grazing a surface—projecting\(\Delta x_1 - \Delta x_2\)onto\(n\)discards tangential linear motion parallel to the separating plane.
    contact. Otherwise, advancing by\(\Delta t \ge 0\)can reduce the projection along\(n\)by at most\(\Delta t \, v_{\text{bound}}\), so the true separation at\(t + \Delta t\)is bounded below by
    \[\text{dist}(t + \Delta t) \;\ge\; \min_{p_1, p_2}\,(p_2(t + \Delta t) - p_1(t + \Delta t)) \cdot n
    Setting this lower bound equal to a target clearance\(\text{dist}_{\text{target}} = \text{margin} + 0.02\,(\text{dist}(0) - \text{margin})\)just above
- Compare 摘要: 3.17.0 -> 4.0.0
  - commits: 333
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 10009
  - deletions: 2782
  - top directories: .bazelrc, .github, .gitignore, BUILD.bazel, CMakeLists.txt, MODULE.bazel
  - representative files:
    - doc/skills/studio/SKILL.md (modified, +384/-788)
    - doc/XMLreference.rst (modified, +323/-424)
    - doc/skills/parity/SKILL.md (added, +694/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_flex.py (modified, +629/-43)
    - doc/modeling.rst (modified, +394/-166)
    - doc/studio/python_plugins.rst (added, +559/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_primitive_core.py (modified, +442/-91)
    - doc/changelog.rst (modified, +470/-14)

### 3.17.0
- 标题: 3.17.0
- 类型: 正式版
- 发布时间: 2026-10-23 05:45:20 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.17.0
- GitHub release body:
# Version 3.17.0 (October 22, 2026)

## Significant new features

1. [`c00ed8153`](https://github.com/google-deepmind/mujoco/commit/c00ed8153) Added a [batch API](https://mujoco.readthedocs.io/en/stable/programming/simulation.html#siBatch) in `mujoco/mjbatch.h` (in Python as
   [mujoco.batch](https://mujoco.readthedocs.io/en/stable/python.html#PyBatch)): many simulations of one model stepped on a thread pool of its own, each held as its
   integration state and loaded into an `mjData` for each call, so memory scales with threads and results are
   bit-identical to a plain loop at any thread count. It supports per-simulation model and option fields or models of
   the caller's, observations of the state after a step, recorded trajectories, persistent simulations (required for
   sleep), and arbitrary per-simulation functions. Follows the design of
   [mjbatch](https://github.com/kevinzakka/mjbatch) by [@kevinzakka](https://github.com/kevinzakka).

## Engine

2. Flex improvements:

   - [`94483e166`](https://github.com/google-deepmind/mujoco/commit/94483e166) Added bending [elasticity](https://mujoco.readthedocs.io/en/stable/XMLreference.html#flex-elasticity) for 1D flexes, using a twist-free isotropic
     discrete elastic rod model. The cross-section is selected with the new [section](https://mujoco.readthedocs.io/en/stable/XMLreference.html#flex-elasticity-section)
     attribute: a circle of the flex radius, or a box with half-sizes [sectionsize](https://mujoco.readthedocs.io/en/stable/XMLreference.html#flex-elasticity-sectionsize)
     that uses the stiffness of its weak axis. It is enabled by a positive [young](https://mujoco.readthedocs.io/en/stable/XMLreference.html#flex-elasticity-young) modulus,
     requires a straight reference configuration (curved initial...
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/stable/programming/simulation.html#siBatch
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    initialized by the corresponding API functions. These are very elaborate data structures, containing (arrays of) other
    done for speed, avoidance of memory fragmentation, GPU portability, and ease of managing the state of the entire
    // option 1: parse and compile XML from filemjModel*m=mj_loadXML("mymodel.xml",NULL,errstr,errstr_sz);// option 2: parse and compile XML from virtual file systemmjModel*m=mj_loadXML("mymodel.xml",vfs,errstr,errstr_sz);// option 3: load precompiled model from MJB filemjModel*m=mj_loadModel("mymodel.mjb",NULL);// option 4: load precompiled model from virtual file systemmjModel*m=mj_loadModel("mymodel.mjb",vfs);// option 5: deep copy from existing mjModelmjModel*m=mj_copyModel(NULL,mexisting);// option 6: compile model from mjSpecmjModel*m=mj_compile(spec,vfs);
    All these functions return a NULL pointer if there is an error or warning. In the case of XML parsing and model
    argument to all API functions that need model access. Note that most functions treat this pointer as
    In addition to mjModel which holds the model description, we also need mjData which is the workspace where all
    computations are performed. Note that mjData is specific to a given mjModel. The API functions generally assume that
    users know what they are doing, and perform minimal argument checking. If the mjModel and mjData passed to any API
    // option 1: create mjData corresponding to given mjModelmjData*d=mj_makeData(m);// option 2: deep copy from existing mjDatamjData*d=mj_copyData(NULL,m,dexisting);
    // simulate until t = 10 secondswhile(d->time<10)mj_step(m,d);
    // simple controller applying damping to each DOFvoidmycontroller(constmjModel*m,mjData*d){if(m->nu==m->nv)mju_scl(d->ctrl,d->qvel,-0.1,m->nv);}
    while(d->time<10){// set d->ctrl or d->qfrc_applied or d->xfrc_appliedmj_step(m,d);}
    The same effect can be achieved without using a control callback. This is done by breaking
    while(d->time<10){mj_step1(m,d);// set d->ctrl or d->qfrc_applied or d->xfrc_appliedmj_step2(m,d);}
    intomj_step1andmj_step2is sufficient to provide the control law with
    To make the above discussion clearer, we provide the internal implementation ofmj_step,mj_step1andmj_step2, omitting some code that computes timing diagnostics. The main simulation function is
    voidmj_step(constmjModel*m,mjData*d){// common to all integratorsmj_checkPos(m,d);mj_checkVel(m,d);mj_forward(m,d);mj_checkAcc(m,d);// use selected integratorswitch((mjtIntegrator)m->opt.integrator){casemjINT_EULER:mj_Euler(m,d);break;casemjINT_RK4:mj_RungeKutta(m,d,4);break;casemjINT_IMPLICIT:casemjINT_IMPLICITFAST:mj_implicit(m,d);break;default:mjERROR("invalid integrator");}}
    we have essentially unpacked the forward dynamics function. Note also that we always call a single-step integrator inmj_step2; if RK4 is selected, the integrator will default to Euler.
    voidmj_step1(constmjModel*m,mjData*d){mj_checkPos(m,d);mj_checkVel(m,d);mj_fwdPosition(m,d);mj_sensorPos(m,d);mj_energyPos(m,d);mj_fwdVelocity(m,d);mj_sensorVel(m,d);mj_energyVel(m,d);// if we had a callback we would be using mj_step, but call it anywayif(mjcb_control)mjcb_control(m,d);}voidmj_step2(constmjModel*m,mjData*d){mj_fwdActuation(m,d);mj_fwdAcceleration(m,d);mj_fwdConstraint(m,d);mj_sensorAcc(m,d);mj_checkAcc(m,d);// integrate with Euler or implicit; RK4 defaults to Eulerif(m->opt.integrator==mjINT_IMPLICIT||m->opt.integrator==mjINT_IMPLICITFAST)mj_implicit(m,d);elsemj_Euler(m,d);}
    control or sensor values. SeeDelaysfor details.
    resting lengths, and element plastic strains, updated via return mapping at each step. For 1D elastic rods with
    in time. It is thePhysics stateand two additional components:
    are states declared byengine plugins. Please see thePlugin statesection for more details.
    untouched by the simulator. All input fields except for MoCap poses default to 0. A general property of allUser
    is a fixed-size memory block (allocated by settingnuserdata) meant to serve the user for any purpose, and can be used to store various state-like
    Controls are defined by theactuatorsection of the XML.
    6D poses from a motion-capture device. The default values set bymj_resetDataare the poses of the bodies at
    which can be set in XML using theactiveattribute ofequality constraints.
    solverlike PGS, these can speed up simulation by reducing the number of iterations required for convergence.
    Note however that the default Newton solver converges so quickly (usually 2-3 iterations), that warmstarts often have
    a negligible effect on speed and can bedisabled.
    Because our optimization problem isstrictly convexwith a single global minimum, different solver
    significant if numerical convergence is not achieved, either due to slow convergence or ifiterationsortoleranceare capped, as is sometimes done inMJX.
    equal to the corresponding fixed body
    poses from mjModel; and all other state and control variables to 0. When some trees arei...
  - https://mujoco.readthedocs.io/en/stable/python.html#PyBatch
    Python - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    MuJoCo comes with native Python bindings that are developed in C++ usingpybind11. The Python API is consistent with the underlying C API. This leads to
    some non-Pythonic code structure (e.g. order of function arguments), but it has the benefit that theAPI documentationis applicable to both languages.
    The Python bindings are distributed as the
    low-level bindings that are meant to give as close to a direct access to the MuJoCo library as possible. However, in
    order to provide an API and semantics that developers would expect in a typical Python library, the bindings
    deliberately diverge from the raw MuJoCo API in a number of places, which are documented throughout this page.
    package and continues to be supported by Google DeepMind. For code that depends on dm_control versions
    prior to 1.0.0, consult themigration guide.
    For mujoco-py users, we includemigration notesbelow.
    A MuJoCo tutorial using the Python bindings is available here:
    Starting in MuJoCo 4.0.0, the top-level
    distribution is a metapackage that installs the core bindings
    : Minimal core simulation bindings depending only on
    Filament renderer bindings (automatically installs
    : OpenUSD importer, exporter, and physics schemas; seeUSD exporterandOpenUSD.
    An interactive GUI viewer is provided as part of the Python package in the
    use cases are supported:managed viewer,standalone app, andpassive
    function launches the interactive viewer andblocks user codewhich is useful to support precise
    pluginsorphysics callbacks, and is called by MuJoCo duringmj_step.
    Python package uses the
    needed to circumvent a platform limitation which requires the main thread to be one that does the rendering. The
    command and supports an identical set of command line flags and arguments. For example, a script can
    , and an IPython shell can be launched via
    faster, but would not pick up arbitrary changes as in the default case. Changes made via the GUI are picked up in
    in order for the viewer to reflect physics state changes. The
    : anmjvSceneobject that allows users to add change rendering flags and add custom
    render the final scene, and is entirely under the user’s control. User scripts can call e.g.mjv_initGeomormjv_connectorto add visualization geoms to
    will incorporate these geoms to future rendered images. Similarly, user scripts can make changes to
    call also copies changes to rendering flags
    withmujoco.viewer.launch_passive(m,d,key_callback=key_callback)asviewer:# Enable wireframe rendering of the entire scene.viewer.user_scn.flags[mujoco.mjtRndFlag.mjRND_WIREFRAME]=1viewer.sync()whileviewer.is_running():...# Step the physics.mujoco.mj_step(m,d)# Add a 3x3x3 grid of variously colored spheres to the middle of the scene.viewer.user_scn.ngeom=0i=0forx,y,zinitertools.product(*((range(-1,2),)*3)):mujoco.mjv_initGeom(viewer.user_scn.geoms[i],type=mujoco.mjtGeom.mjGEOM_SPHERE,size=[0.02,0,0],pos=0.1*np.array([x,y,z]),mat=np.eye(3).flatten(),rgba=0.5*np.array([x+1,y+1,z+1,2]))i+=1viewer.user_scn.ngeom=iviewer.sync()...
    The bindings include Python classes that expose MuJoCo data structures. For maximum performance, these classes provide
    access to the raw memory used by MuJoCo without copying or buffering. This means that some MuJoCo functions (e.g.,mj_step) change the content of fieldsin place. The user is therefore advised to create copies where required.
    will have been changed.
    In order to conform toPEP 8naming guidelines, struct names begin with a capital letter, for example
    have constructors in Python. For structs that have an
    initialization function, the Python constructor calls the default initializer automatically, so for example
    Otherwise, the Python constructor zero-initializes the underlying C struct.
    -style initialization function have corresponding constructor overloads in Python,
- Compare 摘要: 3.16.0 -> 3.17.0
  - commits: 172
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 51597
  - deletions: 2641
  - top directories: .bazelversion, .github, BUILD.bazel, CMakeLists.txt, MODULE.bazel, STYLEGUIDE.md
  - representative files:
    - doc/images/XMLreference/tactile_laplacian_dark.svg (added, +20348/-0)
    - doc/images/XMLreference/tactile_laplacian_light.svg (added, +20345/-0)
    - python/mujoco/batch_test.py (added, +1146/-0)
    - python/mujoco/batch.py (added, +930/-0)
    - python/mujoco/BUILD.bazel (added, +652/-0)
    - python/mujoco/batch.cc (added, +613/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/passive.py (modified, +496/-83)
    - python/mujoco/experimental/studio/hot_reload.py (added, +548/-0)

### 3.16.0
- 标题: 3.16.0
- 类型: 正式版
- 发布时间: 2026-10-14 17:29:02 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.16.0
- GitHub release body:
# Version 3.16.0 (October 14, 2026)

## Significant new features

1. [`cf89a6375`](https://github.com/google-deepmind/mujoco/commit/cf89a6375), [`4316935b3`](https://github.com/google-deepmind/mujoco/commit/4316935b3), [`6d98d9fab`](https://github.com/google-deepmind/mujoco/commit/6d98d9fab), [`5f17e92eb`](https://github.com/google-deepmind/mujoco/commit/5f17e92eb), [`89d59b11f`](https://github.com/google-deepmind/mujoco/commit/89d59b11f),
   [`147dc67d0`](https://github.com/google-deepmind/mujoco/commit/147dc67d0) [Frames](https://mujoco.readthedocs.io/en/stable/XMLreference.html#frame) can now scale their contents at compile time—without modifying the
   [`mjSpec`](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html#mjSpec)—via the new [scale](https://mujoco.readthedocs.io/en/stable/XMLreference.html#frame-scale), [scaling](https://mujoco.readthedocs.io/en/stable/XMLreference.html#frame-scaling), and
   [massscale](https://mujoco.readthedocs.io/en/stable/XMLreference.html#frame-massscale) attributes. The default `similar` policy scales all physical quantities so that
   dynamics are preserved under proportionally scaled gravity, whereas `geometry` scales only spatial dimensions and
   inertias (and supports anisotropic scaling). Masses scale with volume unless overridden by `massscale`. External
   references to scaled elements—including actuators, tendons, constraints, sensors, keyframes, and deformable/mesh
   assets—are scaled consistently, and [`mj_copyBack`](https://mujoco.readthedocs.io/en/stable/APIreference/functions_override.html#mj_copyBack) maps values back into unscaled spec coordinates. See
   [frame/scale](https://mujoco.readthedocs.io/en/stable/XMLreference.html#frame-scale) for details.

2. [`592c54ad3`](https://github.com/google-deep...
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/stable/XMLreference.html#frame
    XML Reference - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    This chapter is the reference manual for the MJCF modeling language used in MuJoCo.
    The dropdown below summarizes the XML elements and their attributes in MJCF. All information in MJCF is entered through
    An array of N integers. If N is omitted it equals 1.
    An array of N real-valued numbers. If N is omitted it equals 1.
    In addition to having a data type, attributes can be required or optional. Optional attributes can have internal
    This state is different from any valid setting that can be entered in the XML. This mechanism enables the compiler to
    appropriate action. Some attributes have internal defaults (usually 0) which are not actually allowed by the
    compiler. When such attributes become relevant in a given context, they must be set to allowed values.
    MuJoCo does not fix a system of units, seeUnits are unspecified. The table below gives the physical dimension of every
    ball joints are read in the unit set bycompiler/angle. Other angles are radians,
    for slide joints and spatial tendons. The coordinate of afixed tendoniscoeftimes the coordinates of its joints.
    The generalized force conjugate to\(Q\), of dimension\(M\,L^2\,T^{-2}\,Q^{-1}\): a torque when\(Q\)is an angle, a force when it is a length.
    element, for example the outputs selected by a sensor’sdata;othermarks quantities not expressible in these
    \(1,\ 1,\ L,\ 1,\ 1\)
    \(1,\ 1,\ L,\ L,\ L\)
    \(1,\ 1,\ 1,\ A\)
    \(1,\ 1,\ Q,\ 1,\ 1\)
    \(L\,T^{-1},\ L\,T^{-1},\ L\,T^{-1},\ A\,T^{-1},\ A\,T^{-1},\ A\,T^{-1}\)
    \(L,\ L,\ L,\ 1,\ 1,\ 1,\ 1\)
    \(F\,Q^{-1},\ F\,T\,Q^{-1},\ F,\ F,\ Q\,T^{-1}\)
    The schema is also emitted as anXML Schema(XSD) document, generated from the
    same source of truth and checked in assrc/xml/generated/mjcf.xsd.
    To enable this in VS Code, install the Red HatXML extension(or the same extension fromOpen VSXin forks such as Cursor and VSCodium) and reference
    <mujocoxmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/google-deepmind/mujoco/refs/heads/main/src/xml/generated/mjcf.xsd">
    that the compiler rejects. Constraints that XSD 1.0 cannot express – child cardinality and presence constraints
    In the remainder of this chapter we describe all valid MJCF elements and their attributes. Some elements can be used in
    prefix in the documentation below.
    These elements are not strictly part of the low-level MJCF format definition, but rather instruct the compiler to
    saving the XML; the exception isframe, which is preserved. There are currently five meta-elements in
    schema, but serve to procedurally generate other MJCF elements.
    (underworldbody). At compile time the transformation is accumulated into the frame’s direct children;
    offsets, adding namespace suffixes to avoid name collisions. Appended suffix strings are integers in the
    replicating 200 times, suffixes will be
    follow the layout of the compiled model. If the enclosed tree containsattachelements, the
    keyframes of the attached model are added once, namespaced by theattachelement only, and set the state of the
    The namespace separator. This optional string is prepended to the namespace suffix string. Note that for nested
    replicate elements, the innermost namespace suffixes are appended first.
    <mujoco><worldbody><replicatecount="2"offset="0 1 0"euler="90 0 0"><replicatecount="2"sep="-"offset="1 0 0"euler="0 90 0"><geomname="Alice"size=".1"/></replicate></replicate></worldbody><sensor><accelerometername="Bob"site="Alice"/></sensor></mujoco>
  - https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html#mjSpec
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    Enums used by theclassic renderer.
    Enums used by thefilament renderer.
    Enums used byengine plugins.
    Note that the API does not use these enum types directly. Instead it uses ints, and the documentation/comments state
    that certain ints correspond to certain enum types. This is because we want the API to be compiler-independent, and
    the C standard does not dictate how many bytes must be used to represent an enum type. Nevertheless, for improved
    readability, we recommend using these types when calling API functions which take them as arguments.
    Structs used by theclassic renderer.
    Structs used by thefilament renderer.
    Structs used byengine plugins.
    will not change how the library was compiled, and instead will
    result in numerous link errors. In general, the header files distributed with precompiled MuJoCo should never be
    changed by the user.
    // floating point data type and minval#ifndef mjUSESINGLEtypedefdoublemjtNum;#define mjMINVAL    1E-15// minimum value in any denominator#elsetypedeffloatmjtNum;#define mjMINVAL    1E-15f#endif
    Constants which are powers of 2. They are used as bitmasks for the field
    typedefenummjtDisableBit{// disable default feature bitflagsmjDSBL_CONSTRAINT=1<<0,// entire constraint solvermjDSBL_EQUALITY=1<<1,// equality constraintsmjDSBL_FRICTIONLOSS=1<<2,// joint and tendon frictionloss constraintsmjDSBL_LIMIT=1<<3,// joint and tendon limit constraintsmjDSBL_CONTACT=1<<4,// contact constraintsmjDSBL_SPRING=1<<5,// passive spring forcesmjDSBL_DAMPER=1<<6,// passive damping forcesmjDSBL_GRAVITY=1<<7,// gravitational forcesmjDSBL_CLAMPCTRL=1<<8,// clamp control to specified rangemjDSBL_WARMSTART=1<<9,// warmstart constraint solvermjDSBL_FILTERPARENT=1<<10,// remove collisions with parent bodymjDSBL_ACTUATION=1<<11,// apply actuation forcesmjDSBL_REFSAFE=1<<12,// integrator safety: make ref[0]>=2*timestepmjDSBL_SENSOR=1<<13,// sensorsmjDSBL_MIDPHASE=1<<14,// mid-phase collision filteringmjDSBL_EULERDAMP=1<<15,// implicit integration of joint damping in Euler integratormjDSBL_AUTORESET=1<<16,// automatic reset when numerical issues are detectedmjDSBL_NATIVECCD=1<<17,// native convex collision detectionmjDSBL_ISLAND=1<<18,// constraint island discoverymjDSBL_MULTICCD=1<<19,// multiple CCD contact pointsmjNDISABLE=20// number of disable flags}mjtDisableBit;
    typedefenummjtEnableBit{// enable optional feature bitflagsmjENBL_OVERRIDE=1<<0,// override contact parametersmjENBL_ENERGY=1<<1,// energy computationmjENBL_FWDINV=1<<2,// record solver statisticsmjENBL_INVDISCRETE=1<<3,// discrete-time inverse dynamicsmjENBL_SLEEP=1<<4,// sleepingmjENBL_DIAGEXACT=1<<5,// exact diagonal of constraint inertiamjENBL_IPC=1<<6,// IPC flex contact mode of the discrete integratormjENBL_SPECULATIVE=1<<7,// speculative contactsmjNENABLE=8// number of enable flags}mjtEnableBit;
    represented as unit quaternions - which have 4 positional coordinates but 3 degrees of freedom each.
    typedefenummjtJoint{// type of degree of freedommjJNT_FREE=0,// global position and orientation (quat)       (7)mjJNT_BALL,// orientation (quat) relative to parent        (4)mjJNT_SLIDE,// sliding distance along body-fixed axis       (1)mjJNT_HINGE// rotation angle (rad) around body-fixed axis  (1)}mjtJoint;
    Geometric types supported by MuJoCo. The first group are “official” geom types that can be used in the model. The
    second group are geom types that cannot be used in the model but are used by the visualizer to add decorative
    typedefenummjtGeom{// type of geometric shape// regular geom typesmjGEOM_PLANE=0,// planemjGEOM_HFIELD,// height fieldmjGEOM_SPHERE,// spheremjGEOM_CAPSULE,// capsulemjGEOM_ELLIPSOID,// ellipsoidmjGEOM_CYLINDER,// cylindermjGEOM_BOX,// boxmjGEOM_MESH,// meshmjGEOM_SDF,// signed distance fieldmjNGEOMTYPES,// number of regular geom types// rendering-only geom types: not used in mjModel, not counted in mjNGEOMTYPESmjGEOM_ARROW=100,// arrowmjGEOM_ARROW1,// arrow without wedgesmjGEOM_ARROW2,// arrow in both directionsmjGEOM_LINE,// linemjGEOM_LINEBOX,// box with line edgesmjGEOM_FLEX,// flexmjGEOM_SKIN,// skinmjGEOM_LABEL,// text labelmjGEOM_TRIANGLE,// trianglemjGEOM_DISC,// disc or annulus (outer, inner radius)mjGEOM_NONE=1001// missing geom type}mjtGeom;
    typedefenummjtProjection{// type of camera projectionmjPROJ_PERSPECTIVE=0,// perspectivemjPROJ_ORTHOGRAPHIC,// orthographicmjPROJ_FISHEYE// fisheye (Kannala-Brandt)}mjtProjection;
    typedefenummjtCamLight{// tracking mode for camera and lightmjCAMLIGHT_FIXED=0,// pos and rot fixed in bodymjCAMLIGHT_TRACK,// pos tracks body, rot fixed in globalmjCAMLIGHT_TRACKCOM,// pos tracks subtree com, rot fixed in bodymjCAMLIGHT_TARGETBODY,// pos fixed in body, rot tracks target bodymjCAMLIGHT_TARGETBODYCOM// pos fixed in body, rot tracks target subtree com}mjtCamLight;
    typedefenummjtLightType{// type of lightmjLIGHT_SPOT=0,// spotmjLIGHT_DIRECTIONAL,// directionalmjLIGHT...
- Compare 摘要: 3.15.0 -> 3.16.0
  - commits: 244
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 13876
  - deletions: 3673
  - top directories: .bazelrc, .github, .readthedocs.yml, BUILD.bazel, CMakeLists.txt, MODULE.bazel
  - representative files:
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/derivative.py (modified, +2919/-141)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/passive.py (modified, +2274/-242)
    - doc/XMLunits.rst (added, +1550/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_primitive_core.py (modified, +485/-558)
    - doc/programming/rendering.rst (added, +912/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_flex.py (modified, +311/-524)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/sensor.py (modified, +407/-366)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/constraint.py (modified, +241/-323)

### 3.15.0
- 标题: 3.15.0
- 类型: 正式版
- 发布时间: 2026-10-05 22:58:18 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.15.0
- GitHub release body:
# Version 3.15.0 (October 5, 2026)

## General

1. [`1aa68e1ca`](https://github.com/google-deepmind/mujoco/commit/1aa68e1ca) [.mjz](https://mujoco.readthedocs.io/en/stable/programming/modeledit.html#MJZArchives) archives written on Windows now always use `/` separators.

2. [`1aa68e1ca`](https://github.com/google-deepmind/mujoco/commit/1aa68e1ca) Assets in a [meshdir](https://mujoco.readthedocs.io/en/stable/XMLreference.html#compiler-meshdir) or [texturedir](https://mujoco.readthedocs.io/en/stable/XMLreference.html#compiler-texturedir) now
   resolve correctly in [.mjz](https://mujoco.readthedocs.io/en/stable/programming/modeledit.html#MJZArchives) archives when rewritten or when the directory path is absolute, uses
   `..`, or uses a URI scheme.

## Engine

> [!WARNING]
> **Breaking API changes**
>
> 3. [`b3dd9e617`](https://github.com/google-deepmind/mujoco/commit/b3dd9e617) Actuator [dampratio](https://mujoco.readthedocs.io/en/stable/XMLreference.html#actuator-position-dampratio) now computes the reflected inertia
>    $m$ at `mjModel.qpos0` as the operational-space inertia $(J M^{-1} J^T)^{-1}$ (averaged across force
>    outputs for multi-output actuators such as [orientation](https://mujoco.readthedocs.io/en/stable/XMLreference.html#actuator-orientation)), rather than summing
>    $\text{dof\\_M0}_j / J_j^2$ across degrees of freedom. This accounts for tendon and actuator armature as well
>    as off-diagonal inertial coupling, and avoids extreme damping values when a multi-DOF transmission has small
>    Jacobian entries. In practice, actuators using `dampratio` on multi-link kinematic chains may exhibit lower
>    damping than before, while actuators driving tendons or sites that span multiple joints will be damped much more
>    accurately instead of being o...
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/stable/programming/modeledit.html#MJZArchives
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    It is possible to create and modify models using themjSpecstruct and related API.
    This data structure is in one-to-one correspondence with MJCF and indeed, MuJoCo’s own XML parsers (both MJCF and URDF)
    use this API when loading a model.
    The API augments the traditional workflow of creating and editing models using XML files, breaking up theparseandcompilesteps. As summarized in theOverview chapter, the traditional workflow is:
    Create an XML model description file (MJCF or URDF) and associated assets.
    Create an emptymjSpecusingmj_makeSpecor parse an existing XML file usingmj_parseXML.
    Programmatically edit themjSpecdata structure by adding, modifying, and removing elements.
    Compile themjSpecto anmjModelinstance usingmj_compile.
    After compilation, themjSpecremains editable, so steps 2 and 3 are interchangeable.
    As summarized inModel instances, model description files (MJCF, MJZ, URDF, USD) are parsed into anmjSpecusingmj_parse(or
    in Python). The model format is
    inferred from the content type or file extension, and parsing into anmjSpecis delegated to the appropriatedecoderplugin.
    charerror[1000]="";mjSpec*spec=mj_parse(vfs,"robot.xml",NULL,NULL,error,sizeof(error));
    single step, returning a compiledmjModeldirectly from an XML file or
    Alternatively, a pre-compiledmjModelcan be loaded directly from a binary MJB file usingmj_loadModel(or Python
    programmatically—it is compiled into anmjModelusingmj_compile.
    Both the parser and the compiler perform extensive error checking and abort when the first error is encountered. The
    parser uses a custom schema to validate file structure, elements, and attributes, while the compiler applies semantic
    and rapid reloading seamless.
    Model specs and compiled models can be serialized to files usingmj_encode, or directly saved to XML strings
    ): Flattens the spec into a single MJCF XML file usingmj_saveXML. If an explicitmjModelargument is passed,mj_encodewill copy modified values back from
    prior to saving. In the Computation chapter we show anexampleMJCF file and the
    included XMLs) into a self-contained Zip archive via the built-in
    ): Serializes the compiledmjModelin MuJoCo binary format viamj_saveModel.
    MJB files are standalone, do not refer to external files, and load faster than XML, but are version-specific and
    cannot be decompiled back to XML. Requires a compiled
    A spec is saved as MJCF in one of two ways, selected by its compiler attributesavecompiled:
    a geom which was fitted to a mesh with the size of the fit. The spec must have been compiled.
    are saved in the notation in which they were written, unlesssavecanonicalis “true”. The spec need not have been compiled.
    In both cases the saved file compiles to the same model, except where MJCF cannot say what the spec holds. For example,
    the elements of an attached model are compiled with its own compiler settings, while the saved file has onecompilerelement. Saved as written, the angle unit and the Euler sequence of an attached model are
    converted, and a difference in a setting which changes what compilation infers, such asinertiafromgeom, is an error which says so; saved as compiled values, such a model may
    compile differently. What the parser does not keep in a spec is not saved: comments other than the one at the top of
    structural edit (elements added, deleted or attached), as for compiled values. Andkeyframeswhich
    await compilation, as they do oncemjs_attachormjs_deletechanged the kinematic tree of a spec which
    Importantly, saved XML will take into account any defined defaults. This is useful when a model has many repeated
    values, for example if loaded from URDF, which does not support defaults. In such a case one can add default classes,
    set the class of the relevant elements, and save; the resulting XML will use the defaults and be more human-readable.
    Complex MuJoCo models often consist of multiple files: a main MJCF XML file, included XML sub-trees, and external asset
  - https://mujoco.readthedocs.io/en/stable/XMLreference.html#compiler-meshdir
    XML Reference - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    This chapter is the reference manual for the MJCF modeling language used in MuJoCo.
    The dropdown below summarizes the XML elements and their attributes in MJCF. All information in MJCF is entered through
    An array of N integers. If N is omitted it equals 1.
    An array of N real-valued numbers. If N is omitted it equals 1.
    In addition to having a data type, attributes can be required or optional. Optional attributes can have internal
    This state is different from any valid setting that can be entered in the XML. This mechanism enables the compiler to
    appropriate action. Some attributes have internal defaults (usually 0) which are not actually allowed by the
    compiler. When such attributes become relevant in a given context, they must be set to allowed values.
    MuJoCo does not fix a system of units, seeUnits are unspecified. The table below gives the physical dimension of every
    ball joints are read in the unit set bycompiler/angle. Other angles are radians,
    for slide joints and spatial tendons. The coordinate of afixed tendoniscoeftimes the coordinates of its joints.
    The generalized force conjugate to\(Q\), of dimension\(M\,L^2\,T^{-2}\,Q^{-1}\): a torque when\(Q\)is an angle, a force when it is a length.
    element, for example the outputs selected by a sensor’sdata;othermarks quantities not expressible in these
    \(1,\ 1,\ L,\ 1,\ 1\)
    \(1,\ 1,\ L,\ L,\ L\)
    \(1,\ 1,\ 1,\ A\)
    \(1,\ 1,\ Q,\ 1,\ 1\)
    \(L\,T^{-1},\ L\,T^{-1},\ L\,T^{-1},\ A\,T^{-1},\ A\,T^{-1},\ A\,T^{-1}\)
    \(L,\ L,\ L,\ 1,\ 1,\ 1,\ 1\)
    \(F\,Q^{-1},\ F\,T\,Q^{-1},\ F,\ F,\ Q\,T^{-1}\)
    The schema is also emitted as anXML Schema(XSD) document, generated from the
    same source of truth and checked in assrc/xml/generated/mjcf.xsd.
    To enable this in VS Code, install the Red HatXML extension(or the same extension fromOpen VSXin forks such as Cursor and VSCodium) and reference
    <mujocoxmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/google-deepmind/mujoco/refs/heads/main/src/xml/generated/mjcf.xsd">
    that the compiler rejects. Constraints that XSD 1.0 cannot express – child cardinality and presence constraints
    In the remainder of this chapter we describe all valid MJCF elements and their attributes. Some elements can be used in
    prefix in the documentation below.
    These elements are not strictly part of the low-level MJCF format definition, but rather instruct the compiler to
    saving the XML; the exception isframe, which is preserved. There are currently five meta-elements in
    schema, but serve to procedurally generate other MJCF elements.
    (underworldbody). At compile time the transformation is accumulated into the frame’s direct children;
    offsets, adding namespace suffixes to avoid name collisions. Appended suffix strings are integers in the
    replicating 200 times, suffixes will be
    follow the layout of the compiled model. If the enclosed tree containsattachelements, the
    keyframes of the attached model are added once, namespaced by theattachelement only, and set the state of the
    The namespace separator. This optional string is prepended to the namespace suffix string. Note that for nested
    replicate elements, the innermost namespace suffixes are appended first.
    <mujoco><worldbody><replicatecount="2"offset="0 1 0"euler="90 0 0"><replicatecount="2"sep="-"offset="1 0 0"euler="0 90 0"><geomname="Alice"size=".1"/></replicate></replicate></worldbody><sensor><accelerometername="Bob"site="Alice"/></sensor></mujoco>
- Compare 摘要: 3.14.0 -> 3.15.0
  - commits: 125
  - files changed: 265
  - additions: 9817
  - deletions: 4695
  - top directories: .github, CMakeLists.txt, cmake, dist, doc/APIreference, doc/XMLreference.rst
  - representative files:
    - model/flex/bag.xml (modified, +793/-1012)
    - test/engine/engine_derivative_test.cc (modified, +1049/-168)
    - src/engine/engine_collision_driver.c (modified, +267/-508)
    - src/engine/engine_core_util.c (modified, +668/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/render.py (modified, +365/-90)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/smooth.py (modified, +372/-67)
    - mjx/mujoco/mjx/third_party/warp/_src/jax/custom_call.py (removed, +0/-404)
    - src/engine/engine_derivative.c (modified, +131/-242)

### 3.14.0
- 标题: 3.14.0
- 类型: 正式版
- 发布时间: 2026-09-23 00:52:58 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.14.0
- GitHub release body:
# Version 3.14.0 (September 22, 2026)

## General

1. [`458189298`](https://github.com/google-deepmind/mujoco/commit/458189298) Added the `ipc` [flag](https://mujoco.readthedocs.io/en/stable/XMLreference.html#option-flag-ipc), an experimental contact mode of the `discrete`
   integrator for penetration-free flex contact. Each step minimizes an incremental potential subject to linearized
   contact constraints, using a barrier-free augmented Lagrangian whose subproblems are the discrete solve. Every
   committed position update is verified intersection-free by continuous collision detection, so flex contact cannot
   tunnel. Supported for dim-2 flexes: a flex with edge equality constraints keeps its elasticity in the constraint
   solver, while `elastic2d` elasticity is integrated implicitly through the effective metric. The contacts the mode
   resolves are frictionless. The mode keeps contact multipliers across steps that no state specification covers, so
   `mj_getState`/`mj_setState` do not capture its full state and exact replay is not supported.

2. [`2fec92237`](https://github.com/google-deepmind/mujoco/commit/2fec92237) Introduced [archive resource providers](https://mujoco.readthedocs.io/en/stable/APIreference/functions.html#mjp_registerArchiveResourceProvider)
   (`mjp_registerArchiveResourceProvider`). Archive providers use the
   [`mjpResourceProvider`](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html#mjpResourceProvider) interface to mount and read archive containers (such as
   `.mjz`/`.zip`), decoupling container handling from format decoders and enabling
   on-demand asset extraction without requiring a pre-allocated [VFS](https://mujoco.readthedocs.io/en/stable/APIreference/functions_override.html#Virtualfilesystem).

3. [`e312ce82d`...
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/stable/XMLreference.html#option-flag-ipc
    XML Reference - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    This chapter is the reference manual for the MJCF modeling language used in MuJoCo.
    The dropdown below summarizes the XML elements and their attributes in MJCF. All information in MJCF is entered through
    An array of N integers. If N is omitted it equals 1.
    An array of N real-valued numbers. If N is omitted it equals 1.
    In addition to having a data type, attributes can be required or optional. Optional attributes can have internal
    This state is different from any valid setting that can be entered in the XML. This mechanism enables the compiler to
    appropriate action. Some attributes have internal defaults (usually 0) which are not actually allowed by the
    compiler. When such attributes become relevant in a given context, they must be set to allowed values.
    MuJoCo does not fix a system of units, seeUnits are unspecified. The table below gives the physical dimension of every
    ball joints are read in the unit set bycompiler/angle. Other angles are radians,
    for slide joints and spatial tendons. The coordinate of afixed tendoniscoeftimes the coordinates of its joints.
    The generalized force conjugate to\(Q\), of dimension\(M\,L^2\,T^{-2}\,Q^{-1}\): a torque when\(Q\)is an angle, a force when it is a length.
    element, for example the outputs selected by a sensor’sdata;othermarks quantities not expressible in these
    \(1,\ 1,\ L,\ 1,\ 1\)
    \(1,\ 1,\ L,\ L,\ L\)
    \(1,\ 1,\ 1,\ A\)
    \(1,\ 1,\ Q,\ 1,\ 1\)
    \(L\,T^{-1},\ L\,T^{-1},\ L\,T^{-1},\ A\,T^{-1},\ A\,T^{-1},\ A\,T^{-1}\)
    \(L,\ L,\ L,\ 1,\ 1,\ 1,\ 1\)
    \(F\,Q^{-1},\ F\,T\,Q^{-1},\ F,\ F,\ Q\,T^{-1}\)
    The schema is also emitted as anXML Schema(XSD) document, generated from the
    same source of truth and checked in assrc/xml/generated/mjcf.xsd.
    To enable this in VS Code, install the Red HatXML extension(or the same extension fromOpen VSXin forks such as Cursor and VSCodium) and reference
    <mujocoxmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/google-deepmind/mujoco/refs/heads/main/src/xml/generated/mjcf.xsd">
    that the compiler rejects. Constraints that XSD 1.0 cannot express – child cardinality and presence constraints
    In the remainder of this chapter we describe all valid MJCF elements and their attributes. Some elements can be used in
    prefix in the documentation below.
    These elements are not strictly part of the low-level MJCF format definition, but rather instruct the compiler to
    saving the XML; the exception isframe, which is preserved. There are currently five meta-elements in
    schema, but serve to procedurally generate other MJCF elements.
    (underworldbody). At compile time the transformation is accumulated into the frame’s direct children;
    offsets, adding namespace suffixes to avoid name collisions. Appended suffix strings are integers in the
    replicating 200 times, suffixes will be
    follow the layout of the compiled model. If the enclosed tree containsattachelements, the
    keyframes of the attached model are added once, namespaced by theattachelement only, and set the state of the
    The namespace separator. This optional string is prepended to the namespace suffix string. Note that for nested
    replicate elements, the innermost namespace suffixes are appended first.
    <mujoco><worldbody><replicatecount="2"offset="0 1 0"euler="90 0 0"><replicatecount="2"sep="-"offset="1 0 0"euler="0 90 0"><geomname="Alice"size=".1"/></replicate></replicate></worldbody><sensor><accelerometername="Bob"site="Alice"/></sensor></mujoco>
- Compare 摘要: 3.13.0 -> 3.14.0
  - commits: 195
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 13027
  - deletions: 5640
  - top directories: .github, .gitignore, CMakeLists.txt, CONTRIBUTING.md, cmake, dist
  - representative files:
    - model/flex/bag.xml (modified, +944/-3156)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_flex.py (modified, +691/-253)
    - src/engine/engine_collision_driver.c (modified, +392/-520)
    - python/mujoco/render_filament_generated.cc.inc (added, +873/-0)
    - doc/skills/studio/SKILL.md (added, +606/-0)
    - python/mujoco/render_filament.cc (added, +544/-0)
    - .github/workflows/build_steps.sh (modified, +426/-21)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/forward.py (modified, +422/-9)

### 3.13.0
- 标题: 3.13.0
- 类型: 正式版
- 发布时间: 2026-09-09 23:03:05 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.13.0
- GitHub release body:
# Version 3.13.0 (September 8, 2026)

## General

1. [`eb18d77ca`](https://github.com/google-deepmind/mujoco/commit/eb18d77ca) The [.mjz](https://mujoco.readthedocs.io/en/stable/programming/modeledit.html#MJZArchives) encoder now writes the root file as `model.xml` in the archive as
   this is less susceptible to breakage due to file renaming.

2. [`4affbb64a`](https://github.com/google-deepmind/mujoco/commit/4affbb64a) Site geometries can now also be associated with meshes ([type="mesh"](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-site-type) with
   [mesh="name"](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-site-mesh)), supporting visualization, the [insidesite](https://mujoco.readthedocs.io/en/stable/XMLreference.html#sensor-insidesite)
   sensor, and the new [`mj_insideSite`](https://mujoco.readthedocs.io/en/stable/APIreference/functions.html#mj_insideSite) function.

3. [`b59b07fae`](https://github.com/google-deepmind/mujoco/commit/b59b07fae) Added support for Python 3.15 (GIL and Free-Threading).

## Engine

4. [`5660353ec`](https://github.com/google-deepmind/mujoco/commit/5660353ec) Added a new integrator `discrete`: the constraint solve and the implicit velocity update merge
   into one operation, performed in the effective metric $\widehat{M} = M + hD + h^2K$, which incorporates both
   implicit damping $hD$ and implicit position stiffness $h^2 K$. Under this integrator `mjData.qacc` is
   the discrete step map $(v^+ - v)/h$, and joint, tendon and actuator stiffness and damping join the solver's
   metric, making passive springs and actuator position gains stable at timesteps far beyond the explicit stability
   limit. Constraint rows are treated implicitly as well: `solref` spring--dampers are evaluated at the end of the...
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/stable/programming/modeledit.html#MJZArchives
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    It is possible to create and modify models using themjSpecstruct and related API.
    This data structure is in one-to-one correspondence with MJCF and indeed, MuJoCo’s own XML parsers (both MJCF and URDF)
    use this API when loading a model.
    The API augments the traditional workflow of creating and editing models using XML files, breaking up theparseandcompilesteps. As summarized in theOverview chapter, the traditional workflow is:
    Create an XML model description file (MJCF or URDF) and associated assets.
    Create an emptymjSpecusingmj_makeSpecor parse an existing XML file usingmj_parseXML.
    Programmatically edit themjSpecdata structure by adding, modifying, and removing elements.
    Compile themjSpecto anmjModelinstance usingmj_compile.
    After compilation, themjSpecremains editable, so steps 2 and 3 are interchangeable.
    As summarized inModel instances, model description files (MJCF, MJZ, URDF, USD) are parsed into anmjSpecusingmj_parse(or
    in Python). The model format is
    inferred from the content type or file extension, and parsing into anmjSpecis delegated to the appropriatedecoderplugin.
    charerror[1000]="";mjSpec*spec=mj_parse(vfs,"robot.xml",NULL,NULL,error,sizeof(error));
    single step, returning a compiledmjModeldirectly from an XML file or
    Alternatively, a pre-compiledmjModelcan be loaded directly from a binary MJB file usingmj_loadModel(or Python
    programmatically—it is compiled into anmjModelusingmj_compile.
    Both the parser and the compiler perform extensive error checking and abort when the first error is encountered. The
    parser uses a custom schema to validate file structure, elements, and attributes, while the compiler applies semantic
    and rapid reloading seamless.
    Model specs and compiled models can be serialized to files usingmj_encode, or directly saved to XML strings
    ): Flattens the spec into a single MJCF XML file usingmj_saveXML. If an explicitmjModelargument is passed,mj_encodewill copy modified values back from
    prior to saving. In the Computation chapter we show anexampleMJCF file and the
    included XMLs) into a self-contained Zip archive via the built-in
    ): Serializes the compiledmjModelin MuJoCo binary format viamj_saveModel.
    MJB files are standalone, do not refer to external files, and load faster than XML, but are version-specific and
    cannot be decompiled back to XML. Requires a compiled
    A spec is saved as MJCF in one of two ways, selected by its compiler attributesavecompiled:
    a geom which was fitted to a mesh with the size of the fit. The spec must have been compiled.
    are saved in the notation in which they were written, unlesssavecanonicalis “true”. The spec need not have been compiled.
    In both cases the saved file compiles to the same model, except where MJCF cannot say what the spec holds. For example,
    the elements of an attached model are compiled with its own compiler settings, while the saved file has onecompilerelement. Saved as written, the angle unit and the Euler sequence of an attached model are
    converted, and a difference in a setting which changes what compilation infers, such asinertiafromgeom, is an error which says so; saved as compiled values, such a model may
    compile differently. What the parser does not keep in a spec is not saved: comments other than the one at the top of
    structural edit (elements added, deleted or attached), as for compiled values. Andkeyframeswhich
    await compilation, as they do oncemjs_attachormjs_deletechanged the kinematic tree of a spec which
    Importantly, saved XML will take into account any defined defaults. This is useful when a model has many repeated
    values, for example if loaded from URDF, which does not support defaults. In such a case one can add default classes,
    set the class of the relevant elements, and save; the resulting XML will use the defaults and be more human-readable.
    Complex MuJoCo models often consist of multiple files: a main MJCF XML file, included XML sub-trees, and external asset
  - https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-site-type
    XML Reference - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    This chapter is the reference manual for the MJCF modeling language used in MuJoCo.
    The dropdown below summarizes the XML elements and their attributes in MJCF. All information in MJCF is entered through
    An array of N integers. If N is omitted it equals 1.
    An array of N real-valued numbers. If N is omitted it equals 1.
    In addition to having a data type, attributes can be required or optional. Optional attributes can have internal
    This state is different from any valid setting that can be entered in the XML. This mechanism enables the compiler to
    appropriate action. Some attributes have internal defaults (usually 0) which are not actually allowed by the
    compiler. When such attributes become relevant in a given context, they must be set to allowed values.
    MuJoCo does not fix a system of units, seeUnits are unspecified. The table below gives the physical dimension of every
    ball joints are read in the unit set bycompiler/angle. Other angles are radians,
    for slide joints and spatial tendons. The coordinate of afixed tendoniscoeftimes the coordinates of its joints.
    The generalized force conjugate to\(Q\), of dimension\(M\,L^2\,T^{-2}\,Q^{-1}\): a torque when\(Q\)is an angle, a force when it is a length.
    element, for example the outputs selected by a sensor’sdata;othermarks quantities not expressible in these
    \(1,\ 1,\ L,\ 1,\ 1\)
    \(1,\ 1,\ L,\ L,\ L\)
    \(1,\ 1,\ 1,\ A\)
    \(1,\ 1,\ Q,\ 1,\ 1\)
    \(L\,T^{-1},\ L\,T^{-1},\ L\,T^{-1},\ A\,T^{-1},\ A\,T^{-1},\ A\,T^{-1}\)
    \(L,\ L,\ L,\ 1,\ 1,\ 1,\ 1\)
    \(F\,Q^{-1},\ F\,T\,Q^{-1},\ F,\ F,\ Q\,T^{-1}\)
    The schema is also emitted as anXML Schema(XSD) document, generated from the
    same source of truth and checked in assrc/xml/generated/mjcf.xsd.
    To enable this in VS Code, install the Red HatXML extension(or the same extension fromOpen VSXin forks such as Cursor and VSCodium) and reference
    <mujocoxmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/google-deepmind/mujoco/refs/heads/main/src/xml/generated/mjcf.xsd">
    that the compiler rejects. Constraints that XSD 1.0 cannot express – child cardinality and presence constraints
    In the remainder of this chapter we describe all valid MJCF elements and their attributes. Some elements can be used in
    prefix in the documentation below.
    These elements are not strictly part of the low-level MJCF format definition, but rather instruct the compiler to
    saving the XML; the exception isframe, which is preserved. There are currently five meta-elements in
    schema, but serve to procedurally generate other MJCF elements.
    (underworldbody). At compile time the transformation is accumulated into the frame’s direct children;
    offsets, adding namespace suffixes to avoid name collisions. Appended suffix strings are integers in the
    replicating 200 times, suffixes will be
    follow the layout of the compiled model. If the enclosed tree containsattachelements, the
    keyframes of the attached model are added once, namespaced by theattachelement only, and set the state of the
    The namespace separator. This optional string is prepended to the namespace suffix string. Note that for nested
    replicate elements, the innermost namespace suffixes are appended first.
    <mujoco><worldbody><replicatecount="2"offset="0 1 0"euler="90 0 0"><replicatecount="2"sep="-"offset="1 0 0"euler="0 90 0"><geomname="Alice"size=".1"/></replicate></replicate></worldbody><sensor><accelerometername="Bob"site="Alice"/></sensor></mujoco>
- Compare 摘要: 3.12.0 -> 3.13.0
  - commits: 171
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 10054
  - deletions: 7223
  - top directories: .clang-format, .github, .pre-commit-config.yaml, CMakeLists.txt, STYLEGUIDE.md, cmake
  - representative files:
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_flex.py (modified, +2306/-2871)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/io.py (modified, +398/-1603)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/set_const.py (added, +982/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/island.py (modified, +414/-495)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/render_util.py (modified, +582/-43)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/render.py (modified, +395/-117)
    - mjx/mujoco/mjx/warp/forward.py (modified, +249/-206)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/sensor.py (modified, +206/-188)

### 3.12.0
- 标题: 3.12.0
- 类型: 正式版
- 发布时间: 2026-08-20 19:11:59 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.12.0
- GitHub release body:
# Version 3.12.0 (August 20, 2026)

## General

1. [3f8db4c1](https://github.com/google-deepmind/mujoco/commit/3f8db4c1) The MJCF grammar is now defined in a single source of truth schema file, [`src/xml/mjcf.schema`](https://github.com/google-deepmind/mujoco/tree/main/src/xml/mjcf.schema). The parser's grammar table, presence constraints, keyword maps, typed attribute bindings and save policies are generated from it and gated by tests, as are the schema's enum keywords and declared defaults against the C headers and default-constructors.

> [!WARNING]
> **Breaking API changes**
> 2. [6fe04aa8](https://github.com/google-deepmind/mujoco/commit/6fe04aa8) Removed the custom binary texture format (`image/vnd.mujoco.texture`) and the automatic fallback to custom textures when loading files with unrecognized extensions. Textures can now only be loaded from PNG (`image/png`) and KTX (`image/ktx`) files.

## Actuation

3. [279df98c](https://github.com/google-deepmind/mujoco/commit/279df98c) Added the [`pid`](https://mujoco.readthedocs.io/en/stable/XMLreference.html#actuator-pid) actuator: a PID controller with real position and velocity setpoint inputs, optional integral action ([`ki`](https://mujoco.readthedocs.io/en/stable/XMLreference.html#actuator-pid-ki), integrating the position error with [`imax`](https://mujoco.readthedocs.io/en/stable/XMLreference.html#actuator-pid-imax) anti-windup), setpoint rate limiting ([`slewmax`](https://mujoco.readthedocs.io/en/stable/XMLreference.html#actuator-pid-slewmax)), and an optional feedforward input. This subsumes the functionality of the `mujoco.pid` plugin with proper activation state: correct under all integrators and visible to keyframes and sensors. With a zero velocity setpoint it is identical to [`position`](https://mujoco.r...
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/stable/XMLreference.html#actuator-pid
    XML Reference - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    This chapter is the reference manual for the MJCF modeling language used in MuJoCo.
    The dropdown below summarizes the XML elements and their attributes in MJCF. All information in MJCF is entered through
    An array of N integers. If N is omitted it equals 1.
    An array of N real-valued numbers. If N is omitted it equals 1.
    In addition to having a data type, attributes can be required or optional. Optional attributes can have internal
    This state is different from any valid setting that can be entered in the XML. This mechanism enables the compiler to
    appropriate action. Some attributes have internal defaults (usually 0) which are not actually allowed by the
    compiler. When such attributes become relevant in a given context, they must be set to allowed values.
    MuJoCo does not fix a system of units, seeUnits are unspecified. The table below gives the physical dimension of every
    ball joints are read in the unit set bycompiler/angle. Other angles are radians,
    for slide joints and spatial tendons. The coordinate of afixed tendoniscoeftimes the coordinates of its joints.
    The generalized force conjugate to\(Q\), of dimension\(M\,L^2\,T^{-2}\,Q^{-1}\): a torque when\(Q\)is an angle, a force when it is a length.
    element, for example the outputs selected by a sensor’sdata;othermarks quantities not expressible in these
    \(1,\ 1,\ L,\ 1,\ 1\)
    \(1,\ 1,\ L,\ L,\ L\)
    \(1,\ 1,\ 1,\ A\)
    \(1,\ 1,\ Q,\ 1,\ 1\)
    \(L\,T^{-1},\ L\,T^{-1},\ L\,T^{-1},\ A\,T^{-1},\ A\,T^{-1},\ A\,T^{-1}\)
    \(L,\ L,\ L,\ 1,\ 1,\ 1,\ 1\)
    \(F\,Q^{-1},\ F\,T\,Q^{-1},\ F,\ F,\ Q\,T^{-1}\)
    The schema is also emitted as anXML Schema(XSD) document, generated from the
    same source of truth and checked in assrc/xml/generated/mjcf.xsd.
    To enable this in VS Code, install the Red HatXML extension(or the same extension fromOpen VSXin forks such as Cursor and VSCodium) and reference
    <mujocoxmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/google-deepmind/mujoco/refs/heads/main/src/xml/generated/mjcf.xsd">
    that the compiler rejects. Constraints that XSD 1.0 cannot express – child cardinality and presence constraints
    In the remainder of this chapter we describe all valid MJCF elements and their attributes. Some elements can be used in
    prefix in the documentation below.
    These elements are not strictly part of the low-level MJCF format definition, but rather instruct the compiler to
    saving the XML; the exception isframe, which is preserved. There are currently five meta-elements in
    schema, but serve to procedurally generate other MJCF elements.
    (underworldbody). At compile time the transformation is accumulated into the frame’s direct children;
    offsets, adding namespace suffixes to avoid name collisions. Appended suffix strings are integers in the
    replicating 200 times, suffixes will be
    follow the layout of the compiled model. If the enclosed tree containsattachelements, the
    keyframes of the attached model are added once, namespaced by theattachelement only, and set the state of the
    The namespace separator. This optional string is prepended to the namespace suffix string. Note that for nested
    replicate elements, the innermost namespace suffixes are appended first.
    <mujoco><worldbody><replicatecount="2"offset="0 1 0"euler="90 0 0"><replicatecount="2"sep="-"offset="1 0 0"euler="0 90 0"><geomname="Alice"size=".1"/></replicate></replicate></worldbody><sensor><accelerometername="Bob"site="Alice"/></sensor></mujoco>
  - https://mujoco.readthedocs.io/en/stable/XMLreference.html#actuator-pid-ki
    XML Reference - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    This chapter is the reference manual for the MJCF modeling language used in MuJoCo.
    The dropdown below summarizes the XML elements and their attributes in MJCF. All information in MJCF is entered through
    An array of N integers. If N is omitted it equals 1.
    An array of N real-valued numbers. If N is omitted it equals 1.
    In addition to having a data type, attributes can be required or optional. Optional attributes can have internal
    This state is different from any valid setting that can be entered in the XML. This mechanism enables the compiler to
    appropriate action. Some attributes have internal defaults (usually 0) which are not actually allowed by the
    compiler. When such attributes become relevant in a given context, they must be set to allowed values.
    MuJoCo does not fix a system of units, seeUnits are unspecified. The table below gives the physical dimension of every
    ball joints are read in the unit set bycompiler/angle. Other angles are radians,
    for slide joints and spatial tendons. The coordinate of afixed tendoniscoeftimes the coordinates of its joints.
    The generalized force conjugate to\(Q\), of dimension\(M\,L^2\,T^{-2}\,Q^{-1}\): a torque when\(Q\)is an angle, a force when it is a length.
    element, for example the outputs selected by a sensor’sdata;othermarks quantities not expressible in these
    \(1,\ 1,\ L,\ 1,\ 1\)
    \(1,\ 1,\ L,\ L,\ L\)
    \(1,\ 1,\ 1,\ A\)
    \(1,\ 1,\ Q,\ 1,\ 1\)
    \(L\,T^{-1},\ L\,T^{-1},\ L\,T^{-1},\ A\,T^{-1},\ A\,T^{-1},\ A\,T^{-1}\)
    \(L,\ L,\ L,\ 1,\ 1,\ 1,\ 1\)
    \(F\,Q^{-1},\ F\,T\,Q^{-1},\ F,\ F,\ Q\,T^{-1}\)
    The schema is also emitted as anXML Schema(XSD) document, generated from the
    same source of truth and checked in assrc/xml/generated/mjcf.xsd.
    To enable this in VS Code, install the Red HatXML extension(or the same extension fromOpen VSXin forks such as Cursor and VSCodium) and reference
    <mujocoxmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/google-deepmind/mujoco/refs/heads/main/src/xml/generated/mjcf.xsd">
    that the compiler rejects. Constraints that XSD 1.0 cannot express – child cardinality and presence constraints
    In the remainder of this chapter we describe all valid MJCF elements and their attributes. Some elements can be used in
    prefix in the documentation below.
    These elements are not strictly part of the low-level MJCF format definition, but rather instruct the compiler to
    saving the XML; the exception isframe, which is preserved. There are currently five meta-elements in
    schema, but serve to procedurally generate other MJCF elements.
    (underworldbody). At compile time the transformation is accumulated into the frame’s direct children;
    offsets, adding namespace suffixes to avoid name collisions. Appended suffix strings are integers in the
    replicating 200 times, suffixes will be
    follow the layout of the compiled model. If the enclosed tree containsattachelements, the
    keyframes of the attached model are added once, namespaced by theattachelement only, and set the state of the
    The namespace separator. This optional string is prepended to the namespace suffix string. Note that for nested
    replicate elements, the innermost namespace suffixes are appended first.
    <mujoco><worldbody><replicatecount="2"offset="0 1 0"euler="90 0 0"><replicatecount="2"sep="-"offset="1 0 0"euler="0 90 0"><geomname="Alice"size=".1"/></replicate></replicate></worldbody><sensor><accelerometername="Bob"site="Alice"/></sensor></mujoco>
- Compare 摘要: 3.11.0 -> 3.12.0
  - commits: 133
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 15720
  - deletions: 4618
  - top directories: .github, CMakeLists.txt, cmake, dist, doc/APIreference, doc/XMLreference.rst
  - representative files:
    - model/flex/bag.xml (added, +3305/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/solver.py (modified, +1212/-1027)
    - doc/XMLschema.rst (modified, +818/-571)
    - mjx/mujoco/mjx/warp/forward.py (modified, +823/-309)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/constraint.py (modified, +451/-456)
    - python/mujoco/experimental/studio/web/web_client.cc (added, +828/-0)
    - doc/generate/mjcf_schema.py (added, +765/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/io.py (modified, +380/-160)

### 3.11.0
- 标题: 3.11.0
- 类型: 正式版
- 发布时间: 2026-07-28 09:17:52 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.11.0
- GitHub release body:
# Version 3.11.0 (July 27, 2026)

## Engine

1. [4787c809](https://github.com/google-deepmind/mujoco/commit/4787c809) Added [geom/surfacevel](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom-surfacevel): the velocity of a geom's surface as seen by contacts, given as a velocity field with a constant component and a rotational component about the geom frame origin. This allows conveyor belts, treadmills and turntables to be modeled with static geoms and no degrees of freedom: friction drives touching bodies along the motion of the surface, with the field projected onto each contact's tangent plane. Surface velocities compose correctly with each other and with body motion. Note that the contact rows of `mjData.efc_vel`, and the constraint-state sensors that read them, report the velocity relative to the moving surface rather than to the geom, since that is the quantity the constraint acts on; for geoms without `surfacevel` the two are identical. Contact-point visualization draws an arrow along the surface velocity at contacts with moving surfaces.

   [![Watch video](https://img.youtube.com/vi/PdSdrqhSiZA/mqdefault.jpg)](https://youtu.be/PdSdrqhSiZA)

2. [a264d0bc](https://github.com/google-deepmind/mujoco/commit/a264d0bc) Added [geom/adhesion](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom-adhesion) and [pair/adhesion](https://mujoco.readthedocs.io/en/stable/XMLreference.html#contact-pair-adhesion): an adhesive force associated with a contact, useful for modeling sticky materials. Contacts can pull with up to the given force before breaking, and the friction budget becomes $\mu(f_N + \text{adhesion})$. Combined with [gap](https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom-gap), adhesive contacts apply "adhesion a...
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom-surfacevel
    XML Reference - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    This chapter is the reference manual for the MJCF modeling language used in MuJoCo.
    The dropdown below summarizes the XML elements and their attributes in MJCF. All information in MJCF is entered through
    An array of N integers. If N is omitted it equals 1.
    An array of N real-valued numbers. If N is omitted it equals 1.
    In addition to having a data type, attributes can be required or optional. Optional attributes can have internal
    This state is different from any valid setting that can be entered in the XML. This mechanism enables the compiler to
    appropriate action. Some attributes have internal defaults (usually 0) which are not actually allowed by the
    compiler. When such attributes become relevant in a given context, they must be set to allowed values.
    MuJoCo does not fix a system of units, seeUnits are unspecified. The table below gives the physical dimension of every
    ball joints are read in the unit set bycompiler/angle. Other angles are radians,
    for slide joints and spatial tendons. The coordinate of afixed tendoniscoeftimes the coordinates of its joints.
    The generalized force conjugate to\(Q\), of dimension\(M\,L^2\,T^{-2}\,Q^{-1}\): a torque when\(Q\)is an angle, a force when it is a length.
    element, for example the outputs selected by a sensor’sdata;othermarks quantities not expressible in these
    \(1,\ 1,\ L,\ 1,\ 1\)
    \(1,\ 1,\ L,\ L,\ L\)
    \(1,\ 1,\ 1,\ A\)
    \(1,\ 1,\ Q,\ 1,\ 1\)
    \(L\,T^{-1},\ L\,T^{-1},\ L\,T^{-1},\ A\,T^{-1},\ A\,T^{-1},\ A\,T^{-1}\)
    \(L,\ L,\ L,\ 1,\ 1,\ 1,\ 1\)
    \(F\,Q^{-1},\ F\,T\,Q^{-1},\ F,\ F,\ Q\,T^{-1}\)
    The schema is also emitted as anXML Schema(XSD) document, generated from the
    same source of truth and checked in assrc/xml/generated/mjcf.xsd.
    To enable this in VS Code, install the Red HatXML extension(or the same extension fromOpen VSXin forks such as Cursor and VSCodium) and reference
    <mujocoxmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/google-deepmind/mujoco/refs/heads/main/src/xml/generated/mjcf.xsd">
    that the compiler rejects. Constraints that XSD 1.0 cannot express – child cardinality and presence constraints
    In the remainder of this chapter we describe all valid MJCF elements and their attributes. Some elements can be used in
    prefix in the documentation below.
    These elements are not strictly part of the low-level MJCF format definition, but rather instruct the compiler to
    saving the XML; the exception isframe, which is preserved. There are currently five meta-elements in
    schema, but serve to procedurally generate other MJCF elements.
    (underworldbody). At compile time the transformation is accumulated into the frame’s direct children;
    offsets, adding namespace suffixes to avoid name collisions. Appended suffix strings are integers in the
    replicating 200 times, suffixes will be
    follow the layout of the compiled model. If the enclosed tree containsattachelements, the
    keyframes of the attached model are added once, namespaced by theattachelement only, and set the state of the
    The namespace separator. This optional string is prepended to the namespace suffix string. Note that for nested
    replicate elements, the innermost namespace suffixes are appended first.
    <mujoco><worldbody><replicatecount="2"offset="0 1 0"euler="90 0 0"><replicatecount="2"sep="-"offset="1 0 0"euler="0 90 0"><geomname="Alice"size=".1"/></replicate></replicate></worldbody><sensor><accelerometername="Bob"site="Alice"/></sensor></mujoco>
  - https://mujoco.readthedocs.io/en/stable/XMLreference.html#body-geom-adhesion
    XML Reference - MuJoCo DocumentationSkip to content
    - XML Reference
    - API Reference
    - Python Plugins
    - C++
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    This chapter is the reference manual for the MJCF modeling language used in MuJoCo.
    The dropdown below summarizes the XML elements and their attributes in MJCF. All information in MJCF is entered through
    An array of N integers. If N is omitted it equals 1.
    An array of N real-valued numbers. If N is omitted it equals 1.
    In addition to having a data type, attributes can be required or optional. Optional attributes can have internal
    This state is different from any valid setting that can be entered in the XML. This mechanism enables the compiler to
    appropriate action. Some attributes have internal defaults (usually 0) which are not actually allowed by the
    compiler. When such attributes become relevant in a given context, they must be set to allowed values.
    MuJoCo does not fix a system of units, seeUnits are unspecified. The table below gives the physical dimension of every
    ball joints are read in the unit set bycompiler/angle. Other angles are radians,
    for slide joints and spatial tendons. The coordinate of afixed tendoniscoeftimes the coordinates of its joints.
    The generalized force conjugate to\(Q\), of dimension\(M\,L^2\,T^{-2}\,Q^{-1}\): a torque when\(Q\)is an angle, a force when it is a length.
    element, for example the outputs selected by a sensor’sdata;othermarks quantities not expressible in these
    \(1,\ 1,\ L,\ 1,\ 1\)
    \(1,\ 1,\ L,\ L,\ L\)
    \(1,\ 1,\ 1,\ A\)
    \(1,\ 1,\ Q,\ 1,\ 1\)
    \(L\,T^{-1},\ L\,T^{-1},\ L\,T^{-1},\ A\,T^{-1},\ A\,T^{-1},\ A\,T^{-1}\)
    \(L,\ L,\ L,\ 1,\ 1,\ 1,\ 1\)
    \(F\,Q^{-1},\ F\,T\,Q^{-1},\ F,\ F,\ Q\,T^{-1}\)
    The schema is also emitted as anXML Schema(XSD) document, generated from the
    same source of truth and checked in assrc/xml/generated/mjcf.xsd.
    To enable this in VS Code, install the Red HatXML extension(or the same extension fromOpen VSXin forks such as Cursor and VSCodium) and reference
    <mujocoxmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/google-deepmind/mujoco/refs/heads/main/src/xml/generated/mjcf.xsd">
    that the compiler rejects. Constraints that XSD 1.0 cannot express – child cardinality and presence constraints
    In the remainder of this chapter we describe all valid MJCF elements and their attributes. Some elements can be used in
    prefix in the documentation below.
    These elements are not strictly part of the low-level MJCF format definition, but rather instruct the compiler to
    saving the XML; the exception isframe, which is preserved. There are currently five meta-elements in
    schema, but serve to procedurally generate other MJCF elements.
    (underworldbody). At compile time the transformation is accumulated into the frame’s direct children;
    offsets, adding namespace suffixes to avoid name collisions. Appended suffix strings are integers in the
    replicating 200 times, suffixes will be
    follow the layout of the compiled model. If the enclosed tree containsattachelements, the
    keyframes of the attached model are added once, namespaced by theattachelement only, and set the state of the
    The namespace separator. This optional string is prepended to the namespace suffix string. Note that for nested
    replicate elements, the innermost namespace suffixes are appended first.
    <mujoco><worldbody><replicatecount="2"offset="0 1 0"euler="90 0 0"><replicatecount="2"sep="-"offset="1 0 0"euler="0 90 0"><geomname="Alice"size=".1"/></replicate></replicate></worldbody><sensor><accelerometername="Bob"site="Alice"/></sensor></mujoco>
- Compare 摘要: 3.10.0 -> 3.11.0
  - commits: 226
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 19635
  - deletions: 9806
  - top directories: .github, .pre-commit-config.yaml, CMakeLists.txt, CONTRIBUTING.md, cmake, dist
  - representative files:
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/constraint.py (modified, +4442/-1911)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_flex.py (modified, +3429/-560)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/solver.py (modified, +1041/-2403)
    - doc/changelog.rst (modified, +1461/-1151)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/io.py (modified, +906/-261)
    - doc/includes/references.h (modified, +526/-303)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/derivative.py (modified, +629/-112)
    - doc/APIreference/functions.rst (modified, +581/-4)

### 3.10.0
- 标题: 3.10.0
- 类型: 正式版
- 发布时间: 2026-06-23 01:04:32 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.10.0
- GitHub release body:
See the [changelog](https://mujoco.readthedocs.io/en/3.10.0/changelog.html)
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/3.10.0/changelog.html
    Changelog - MuJoCo Documentation
    - XML Reference
    - API Reference
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    Version 3.10.0 (June 22, 2026)#
    Addedmju_threadpool, a new function for creating a thread pool on an
    Added a unifiedlogging API:
    The legacy callbacksmju_user_errorandmju_user_warningare deprecated but remain functional.
    Addedmjs_numWarningsandmjs_getWarningfor retrieving all warnings accumulated during model
    compilation and attachment. Deprecatedmjs_isWarningin favor of
    Added thecompiler/conflictattribute for controlling how conflicting global attributes
    Future breaking API changes
    However, the default policy will change to “merge” in a future release.
    Improved primal solver convergence under float32. Improvements initially proposed by@n3binissue #2313and@adenzler-nvidiainMJWarppull request1374.
    TheCG solvernow uses the Hager-Zhang conjugate direction update instead of the
    Polak-Ribiere-Plus formula. This improves convergence and leads to a significant speedup under float32.
    Addedmjs_makeFlex, a new C API function equivalent to theflexcompelement for
    Added support for loading 1D flex components from OBJ line segments
    Significantly improved the quality of coarse convex hulls produced by themaxhullvertattribute by invoking Qhull’sQ9option.
    was removed along with the old engine threading API.
    Migration:Usemju_threadpoolto set number of worker threads for the engine.
    were removed from the arena and are now
    Changed the signature ofmj_fullMfrom
    Migration:For inertia matrix conversion, replace
    Fixed a vulnerability in the System Identification toolbox where loading a trajectory or time series called
    Fixed a bug in the
    Fixed a bug where the mesh compiler would produce non-unit convex hull polygon normals.
    Version 3.9.0 (May 27, 2026)#
    , the whitened constraint Jacobian\(Y = J M^{-1/2}\), allocated in the arena when
    dual solvers (PGS or NoSlip) are used or whendiagexactis enabled.
    Added thediagexactenable flag, which computes the exact diagonal of the
    constraint-space inertia matrix at the current configuration, replacing the default compile-time approximation.
    This improves solver quality for models with anisotropic inertias or complex kinematic coupling. SeeExact diagonalfor details.
    Added compiler timing diagnostics via the newmjtCTimerenum and themjs_getTimerC API. Aftermj_compile, per-category timings (total, assets, mesh loading, convex hull, normals, inertia, BVH, octree,
    . Thecompilesample prints a detailed timing
    AddedmjtBoolto represent boolean variables, replacingmjtByteacross all boolean fields inmjModel,mjData, and public C API function signatures.
    efc_address=-1
    , the behavior is unchanged.
    Migration:Models that use the default
    (the vast majority) require no changes. For models with
    should be changed to
    Thetactilesensor now reports raw depth instead of an estimated pressure.
    MJX: Removed the deprecated
    Maybe-breaking: Addedmjassert.h, a new header containing
- Compare 摘要: 3.9.0 -> 3.10.0
  - commits: 217
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 14006
  - deletions: 3253
  - top directories: .github, CMakeLists.txt, cmake, dist, doc/APIreference, doc/XMLreference.rst
  - representative files:
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/solver.py (modified, +2983/-1028)
    - mjx/mujoco/mjx/warp/forward.py (modified, +868/-289)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/sleep.py (added, +1032/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/render.py (modified, +523/-448)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/history.py (added, +925/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/island.py (modified, +825/-19)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/io.py (modified, +494/-112)
    - include/mujoco/mjspecmacro.h (added, +604/-0)

### 3.9.0
- 标题: 3.9.0
- 类型: 正式版
- 发布时间: 2026-05-27 22:46:14 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.9.0
- GitHub release body:
See the [changelog](https://mujoco.readthedocs.io/en/3.9.0/changelog.html)
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/3.9.0/changelog.html
    Changelog - MuJoCo Documentation
    - XML Reference
    - API Reference
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    Version 3.9.0 (May 27, 2026)#
    , the whitened constraint Jacobian\(Y = J M^{-1/2}\), allocated in the arena when
    dual solvers (PGS or NoSlip) are used or whendiagexactis enabled.
    Added thediagexactenable flag, which computes the exact diagonal of the
    constraint-space inertia matrix at the current configuration, replacing the default compile-time approximation.
    This improves solver quality for models with anisotropic inertias or complex kinematic coupling. SeeExact diagonalfor details.
    Added compiler timing diagnostics via the newmjtCTimerenum and themjs_getTimerC API. Aftermj_compile, per-category timings (total, assets, mesh loading, convex hull, normals, inertia, BVH, octree,
    . Thecompilesample prints a detailed timing
    AddedmjtBoolto represent boolean variables, replacingmjtByteacross all boolean fields inmjModel,mjData, and public C API function signatures.
    efc_address=-1
    , the behavior is unchanged.
    Migration:Models that use the default
    (the vast majority) require no changes. For models with
    should be changed to
    Thetactilesensor now reports raw depth instead of an estimated pressure.
    MJX: Removed the deprecated
    Maybe-breaking: Addedmjassert.h, a new header containing
    compile-time assertions that verify the sizes of MuJoCo’s public types for ABI stability. This is a first step
    with strongly-typed enums in the public API. If these assertions fail on your compiler or
    platform, please report the issue on GitHub.
    Version 3.8.1 (May 11, 2026)#
    Added island support for thePGS solver.
    ThePGS solvernow iterates over constraints in pseudo-random order, improving performance by
    Added support forelastic2dfor trilinear and quadratic flexdofs.
    Addedmjs_getOriginSpec, returning the spec that originally defined an element, prior to attachment. This is
    Addedmju_sym2dense, converting a lower-triangular, implicitly symmetric CSR matrix to a dense symmetric
    Future breaking API changes
    The introduction ofmju_sym2denseis a step towards the removal of the legacy-format
    . This removal will involve a future breaking change tomj_fullM(which
    Fixed default for multiccd inmjcPhysics.
    Python binding to interact with the Virtual File System directly from Python.
    removed in an upcoming release. You cannot specify both the
    Version 3.8.0 (April 24, 2026)#
    Added support for Python 3.14.
    Addedmulti-cell supportfor trilinear and quadratic flexes. Note that the implicit
    integrator uses a dense solver for the flex degrees of freedom, which can be slow for multi-cell flexes.
    Added newmj_maxContactfunction to get the maximum number of possible contacts returned by
    is now enabled by default. The new implementation (as opposed to the legacy pipeline) has little performance
    overhead and improves stability.
    Version 3.7.0 (April 14, 2026)#
- Compare 摘要: 3.8.1 -> 3.9.0
  - commits: 85
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 9546
  - deletions: 5087
  - top directories: .github, .readthedocs.yml, CMakeLists.txt, cmake, dist, doc/APIreference
  - representative files:
    - doc/includes/references.h (modified, +848/-820)
    - doc/images/modeling/margin_gap_dark.svg (added, +782/-0)
    - doc/images/modeling/margin_gap_light.svg (added, +781/-0)
    - src/engine/engine_collision_driver.c (modified, +396/-212)
    - include/mujoco/mjtype.h (added, +579/-0)
    - include/mujoco/mjmodel.h (modified, +25/-455)
    - src/engine/engine_core_constraint.c (modified, +274/-187)
    - src/xml/mjz/mjz_encoder.cc (added, +421/-0)

### 3.8.1
- 标题: 3.8.1
- 类型: 正式版
- 发布时间: 2026-05-11 21:59:30 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.8.1
- GitHub release body:
See the [changelog](https://mujoco.readthedocs.io/en/3.8.1/changelog.html)
- Compare 摘要: 3.8.0 -> 3.8.1
  - commits: 108
  - files changed: 218
  - additions: 8838
  - deletions: 4193
  - top directories: CMakeLists.txt, cmake, dist, doc/APIreference, doc/XMLreference.rst, doc/_static
  - representative files:
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/constraint.py (modified, +580/-465)
    - src/engine/engine_passive.c (modified, +554/-298)
    - mjx/mujoco/mjx/codegen/generate_warp_types.py (added, +570/-0)
    - mjx/mujoco/mjx/codegen/generate_warp_shim.py (added, +546/-0)
    - src/experimental/filament/compat/scene_geom_util.cc (modified, +146/-310)
    - src/engine/engine_core_constraint.c (modified, +284/-167)
    - src/engine/engine_solver.c (modified, +245/-135)
    - src/experimental/filament/filament/renderable.cc (modified, +276/-91)

### 3.8.0
- 标题: 3.8.0
- 类型: 正式版
- 发布时间: 2026-04-25 07:03:38 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.8.0
- GitHub release body:
See the [changelog](https://mujoco.readthedocs.io/en/3.8.0/changelog.html)
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/3.8.0/changelog.html
    Changelog - MuJoCo Documentation
    - XML Reference
    - API Reference
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    Version 3.8.0 (April 24, 2026)#
    Added support for Python 3.14.
    Addedmulti-cell supportfor trilinear and quadratic flexes. Note that the implicit
    integrator uses a dense solver for the flex degrees of freedom, which can be slow for multi-cell flexes.
    Added newmj_maxContactfunction to get the maximum number of possible contacts returned by
    is now enabled by default. The new implementation (as opposed to the legacy pipeline) has little performance
    overhead and improves stability.
    Version 3.7.0 (April 14, 2026)#
    Added thedcmotoractuator for modeling DC motors. Supports optional
    These are applied during the passive force and inertia computations, respectively, and are scaled by gear2(“reflected” damping/inertia).
    Stiffness injointsandtendonsand damping injointsandtendonsnow support nonlinear polynomialforce profiles. New
    , etc.) continue to hold the linear coefficient and are unchanged.
    The polynomial order is defined by the new constantmjNPOLY. A future breaking C-API change
    Addedmidpoint integrationfor standalone free bodies in
    Added the centripetal/Coriolis acceleration term\(\dot{J}v\)to the constraint solver bias forconnectandweldequality constaints. This significantly improves the
    decoders are now included as source when building MuJoCo with CMake. This fixes the
    field inmjsFlexhas been removed. It is no longer required sinceMuJoCo Warpsupports native flex collisions.
    mjPLUGIN_LIB_INITmacro now requires a name argument to avoid initialization function name collisions.
    When building with MSVC, we now use the C runtime initialization section to initialize plugins instead of
    . Seeplugin registrationfor more details.
    is removed. Exhaustion of visual geoms is now handled
    URDF parsing no longer hardcodesstrippathto “true”. The setting is now respected and
    Migration:Setstrippathto “true” in MJCF or programmatically using
    The compiler now correctly accounts for negative scaling when loading user specified mesh data.
    Version 3.6.0 (March 10, 2026)#
    but at compile time.
    Addedmjs_getCompilerC API function and a
    read-only property to all Python spec element types.
    This allows querying the compiler settings (e.g.,
    compiler preserved after attachment.
    Flexes now support collisions with SDF geoms.
    Improved memory requirements for
    Add batch rendering support for MJX-Warp. See theMJX-Warp batch renderingsection for
    Fixed a bug wheremjs_attachsilently dropped spatial tendons with wrapping geometries that had no
    attribute (issue #3119, reported by@tomstewart89).
    Version 3.5.0 (February 12, 2026)#
    Added a newSystem Identificationtoolbox (Python), seeREADMEfor details.
    Actuators and sensors now support arbitrary delays via history buffers, and sensor values can be computed at
    Added newflexvertequality constraints that enable cloth simulations with coarser meshes.
    This adds a new attribute value
- Compare 摘要: 3.7.0 -> 3.8.0
  - commits: 76
  - files changed: 219
  - additions: 8081
  - deletions: 5973
  - top directories: .github, CMakeLists.txt, cmake, dist, doc/APIreference, doc/XMLreference.rst
  - representative files:
    - mjx/mujoco/mjx/warp/forward.py (modified, +809/-808)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/smooth.py (modified, +471/-471)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/sensor.py (modified, +442/-442)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/constraint.py (modified, +400/-400)
    - src/engine/engine_core_constraint.c (modified, +250/-441)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/solver.py (modified, +324/-324)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_primitive.py (modified, +248/-248)
    - model/flex/gripper_2d.xml (added, +429/-0)

### 3.7.0
- 标题: 3.7.0
- 类型: 正式版
- 发布时间: 2026-04-14 21:03:47 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.7.0
- GitHub release body:
See the [changelog](https://mujoco.readthedocs.io/en/3.7.0/changelog.html)
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/3.7.0/changelog.html
    Changelog - MuJoCo Documentation
    - XML Reference
    - API Reference
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    Version 3.7.0 (April 14, 2026)#
    Added thedcmotoractuator for modeling DC motors. Supports optional
    These are applied during the passive force and inertia computations, respectively, and are scaled by gear2(“reflected” damping/inertia).
    Stiffness injointsandtendonsand damping injointsandtendonsnow support nonlinear polynomialforce profiles. New
    , etc.) continue to hold the linear coefficient and are unchanged.
    The polynomial order is defined by the new constantmjNPOLY. A future breaking C-API change
    Addedmidpoint integrationfor standalone free bodies in
    Added the centripetal/Coriolis acceleration term\(\dot{J}v\)to the constraint solver bias forconnectandweldequality constaints. This significantly improves the
    decoders are now included as source when building MuJoCo with CMake. This fixes the
    field inmjsFlexhas been removed. It is no longer required sinceMuJoCo Warpsupports native flex collisions.
    mjPLUGIN_LIB_INITmacro now requires a name argument to avoid initialization function name collisions.
    When building with MSVC, we now use the C runtime initialization section to initialize plugins instead of
    . Seeplugin registrationfor more details.
    is removed. Exhaustion of visual geoms is now handled
    URDF parsing no longer hardcodesstrippathto “true”. The setting is now respected and
    Migration:Setstrippathto “true” in MJCF or programmatically using
    The compiler now correctly accounts for negative scaling when loading user specified mesh data.
    Version 3.6.0 (March 10, 2026)#
    but at compile time.
    Addedmjs_getCompilerC API function and a
    read-only property to all Python spec element types.
    This allows querying the compiler settings (e.g.,
    compiler preserved after attachment.
    Flexes now support collisions with SDF geoms.
    Improved memory requirements for
    Add batch rendering support for MJX-Warp. See theMJX-Warp batch renderingsection for
    Fixed a bug wheremjs_attachsilently dropped spatial tendons with wrapping geometries that had no
    attribute (issue #3119, reported by@tomstewart89).
    Version 3.5.0 (February 12, 2026)#
    Added a newSystem Identificationtoolbox (Python), seeREADMEfor details.
    Actuators and sensors now support arbitrary delays via history buffers, and sensor values can be computed at
    Added newflexvertequality constraints that enable cloth simulations with coarser meshes.
    This adds a new attribute value
    equality typeflexvert. Uses the method described inChen, Kry and Vouga, 2019.
    Added implicit integration support for deformable objects (flex) in
    Rangefinder sensors can now be attached to a camera using therangefinder/cameraattribute. In this case, the sensor respects thecamera/resolutionattribute and casts
    Ray-cast functions now optionally compute the surface normal at the ray intersection. This is a breaking change
    due to the addition of the
    argument. In Python, in all functions exceptmj_multiRay, it defaults to
    MJCF attribute for cameras has been renamed tocamera/projectionand now accepts the values
- Compare 摘要: 3.6.0 -> 3.7.0
  - commits: 183
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 9655
  - deletions: 3186
  - top directories: .github, CMakeLists.txt, README.md, cmake, dist, doc/APIreference
  - representative files:
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/constraint.py (modified, +1166/-470)
    - doc/dcmotor/dcmotor.tex (added, +1412/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/smooth.py (modified, +877/-383)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/io.py (modified, +689/-245)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_flex.py (added, +834/-0)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/bvh.py (modified, +365/-234)
    - doc/XMLreference.rst (modified, +459/-115)
    - mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_primitive_core.py (modified, +504/-0)

### 3.6.0
- 标题: 3.6.0
- 类型: 正式版
- 发布时间: 2026-03-11 09:53:34 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.6.0
- GitHub release body:
See the [changelog](https://mujoco.readthedocs.io/en/3.6.0/changelog.html)
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/3.6.0/changelog.html
    Changelog - MuJoCo Documentation
    - XML Reference
    - API Reference
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    Version 3.6.0 (March 10, 2026)#
    but at compile time.
    Addedmjs_getCompilerC API function and a
    read-only property to all Python spec element types.
    This allows querying the compiler settings (e.g.,
    compiler preserved after attachment.
    Flexes now support collisions with SDF geoms.
    Improved memory requirements for
    Add batch rendering support for MJX-Warp. See theMJX-Warp batch renderingsection for
    Fixed a bug wheremjs_attachsilently dropped spatial tendons with wrapping geometries that had no
    attribute (issue #3119, reported by@tomstewart89).
    Version 3.5.0 (February 12, 2026)#
    Added a newSystem Identificationtoolbox (Python), seeREADMEfor details.
    Actuators and sensors now support arbitrary delays via history buffers, and sensor values can be computed at
    Added newflexvertequality constraints that enable cloth simulations with coarser meshes.
    This adds a new attribute value
    equality typeflexvert. Uses the method described inChen, Kry and Vouga, 2019.
    Added implicit integration support for deformable objects (flex) in
    Rangefinder sensors can now be attached to a camera using therangefinder/cameraattribute. In this case, the sensor respects thecamera/resolutionattribute and casts
    Ray-cast functions now optionally compute the surface normal at the ray intersection. This is a breaking change
    due to the addition of the
    argument. In Python, in all functions exceptmj_multiRay, it defaults to
    MJCF attribute for cameras has been renamed tocamera/projectionand now accepts the values
    than 1. Relatedly, frustum visualization also works fororthographiccameras.
    Unused by the renderer, it serves as a convenient location to store a camera’s supported output types.
    Addedmj_mountVFSandmj_unmountVFSfunctions for mounting a custom VFS provider. Mounting allows
    The optimization whereby sequentialcollision sensorswith identical attributes shared
    computation has been removed. This results in a (likely minor) performance regression for models which exploited
    this optimization. To recover the performance, use thefromtoand compute the other values
    Parsing has been moved out of experimental into a mjpDecoder plugin. (documentation pending)
    if you have a pre-built USD
    environment variable, MuJoCo should load USD plugins
    (signature) argument ofmj_stateSizeand related functions has been changed from
    . Before this change, invalid negative arguments passed to this function would result
    Allocation sizes inmjModelnow use 64-bit rather than 32-bit integers to accommodate larger scenes.
    to support multiple Warp graph capture modes.
    General improvements to theProgramming/Simulationchapter. Notably, the main discussion ofstatehas been moved there, and the section onmjModel changeshas been
    The usability of theMJCF schemais improved with a collapsible dropdown menu with links to elements
    Fixed a bug inimplicit integratorderivatives where actuator velocity derivatives were
    Fixed a bug inimplicit integratorderivatives where actuator velocity derivatives did not
- Compare 摘要: 3.5.0 -> 3.6.0
  - commits: 192
  - files changed: 278
  - additions: 10326
  - deletions: 3030
  - top directories: .github, .pre-commit-config.yaml, CMakeLists.txt, README.md, cmake, dist
  - representative files:
    - src/experimental/platform/gui_spec.cc (added, +886/-0)
    - src/engine/engine_collision_sdf.c (modified, +628/-30)
    - doc/mjx.rst (modified, +443/-197)
    - src/engine/engine_core_constraint.c (modified, +432/-60)
    - src/experimental/platform/spec_editor.cc (added, +377/-0)
    - src/engine/engine_forward.c (modified, +211/-139)
    - python/mujoco/rendering/classic/renderer.py (added, +339/-0)
    - python/mujoco/renderer.py (modified, +5/-324)

### 3.5.0
- 标题: 3.5.0
- 类型: 正式版
- 发布时间: 2026-02-13 09:20:28 CST
- 链接: https://github.com/google-deepmind/mujoco/releases/tag/3.5.0
- GitHub release body:
See the [changelog](https://mujoco.readthedocs.io/en/3.5.0/changelog.html).
- 外链文档摘录:
  - https://mujoco.readthedocs.io/en/3.5.0/changelog.html
    Changelog - MuJoCo Documentation
    - XML Reference
    - API Reference
    - Python
    - API
    - OpenUSD
    - File Format Plugin
    - Changelog
    Version 3.5.0 (February 12, 2026)#
    Added a newSystem Identificationtoolbox (Python), seeREADMEfor details.
    Actuators and sensors now support arbitrary delays via history buffers, and sensor values can be computed at
    Added newflexvertequality constraints that enable cloth simulations with coarser meshes.
    This adds a new attribute value
    equality typeflexvert. Uses the method described inChen, Kry and Vouga, 2019.
    Added implicit integration support for deformable objects (flex) in
    Rangefinder sensors can now be attached to a camera using therangefinder/cameraattribute. In this case, the sensor respects thecamera/resolutionattribute and casts
    Ray-cast functions now optionally compute the surface normal at the ray intersection. This is a breaking change
    due to the addition of the
    argument. In Python, in all functions exceptmj_multiRay, it defaults to
    MJCF attribute for cameras has been renamed tocamera/projectionand now accepts the values
    than 1. Relatedly, frustum visualization also works fororthographiccameras.
    Unused by the renderer, it serves as a convenient location to store a camera’s supported output types.
    Addedmj_mountVFSandmj_unmountVFSfunctions for mounting a custom VFS provider. Mounting allows
    The optimization whereby sequentialcollision sensorswith identical attributes shared
    computation has been removed. This results in a (likely minor) performance regression for models which exploited
    this optimization. To recover the performance, use thefromtoand compute the other values
    Parsing has been moved out of experimental into a mjpDecoder plugin. (documentation pending)
    if you have a pre-built USD
    environment variable, MuJoCo should load USD plugins
    (signature) argument ofmj_stateSizeand related functions has been changed from
    . Before this change, invalid negative arguments passed to this function would result
    Allocation sizes inmjModelnow use 64-bit rather than 32-bit integers to accommodate larger scenes.
    to support multiple Warp graph capture modes.
    General improvements to theProgramming/Simulationchapter. Notably, the main discussion ofstatehas been moved there, and the section onmjModel changeshas been
    The usability of theMJCF schemais improved with a collapsible dropdown menu with links to elements
    Fixed a bug inimplicit integratorderivatives where actuator velocity derivatives were
    Fixed a bug inimplicit integratorderivatives where actuator velocity derivatives did not
    Multi-threaded mesh processing, enabled by theusethreadcompiler flag (on by default),
    was in fact disabled by the flag. Fixing this bug speeds up compilation of mesh-heavy models by (up to) the number
    Fixedgravcompbeing ignored for bodies with no joints nested inside jointed parent bodies
    (issue #3066, reported by@Alex108306).
    Version 3.4.0 (December 5, 2025)#
    Added “quadratic” option toflexcomp/dof. This type of fastdeformableflex object is similar to the “trilinear” option, but it includes curved deformations.
    Increase Windows stack size to 16MB to enable models with deep nested body hierarchies.
    Added a new pipeline component functionmj_fwdKinematicsthat combines all kinematics-like sub-components.
    Relatedly, added a clarifying table at the top of theSimulation Pipelinechapter.
    Added a newmj_copyStatefunction that copies state components from one
    Tendon paths can now be queried from Python via

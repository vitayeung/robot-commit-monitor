# NVIDIA/warp Release Roadmap Reference

- 仓库: `NVIDIA/warp`
- 对应主报告: `NVIDIA_warp_release_roadmap.md`
- 统计窗口: 最近一年
- 生成策略: GitHub release body + 外链文档摘录 + 相邻 release tag 的 GitHub compare 摘要
- 版本总数: 13
- 正式版数量: 13
- 预发布版数量: 0
- 外链文档覆盖版本数: 12
- compare 摘要覆盖版本数: 12
- 最新版本: v1.20.0 (2026-12-01 07:46:03 CST)
- 最早纳入统计版本: v1.11.0 (2026-01-02 21:26:06 CST)

## 分析策略决策
- 请求模式: `auto`
- 最终策略: `L1: Release-first`
- 证据充分性评分: 1/6
- 触发规则: migration_risk_high
- 决策说明:
  - 默认使用 L1，只有文档抓取明显偏弱或迁移/性能边界风险很高时才自动升级到 L2。
  - 证据充分性评分 1/6，触发规则: migration_risk_high。
  - 因此主脚本保持 L1，避免在主流程里默认引入额外源码分析成本。

## Release 时间线
- 2026-12-01 07:46:03 CST | v1.20.0 | 正式版
- 2026-11-02 13:20:44 CST | v1.19.0 | 正式版
- 2026-10-05 08:24:57 CST | v1.18.0 | 正式版
- 2026-08-31 15:13:49 CST | v1.17.0 | 正式版
- 2026-08-07 09:54:26 CST | llvm-sdk-22.1.8-warp.1 | 正式版
- 2026-08-03 10:32:53 CST | v1.16.0 | 正式版
- 2026-07-08 06:40:23 CST | v1.15.0 | 正式版
- 2026-06-01 23:29:00 CST | v1.14.0 | 正式版
- 2026-05-04 12:52:26 CST | v1.13.0 | 正式版
- 2026-04-06 14:17:55 CST | v1.12.1 | 正式版
- 2026-03-07 04:21:37 CST | v1.12.0 | 正式版
- 2026-02-04 05:20:35 CST | v1.11.1 | 正式版
- 2026-01-02 21:26:06 CST | v1.11.0 | 正式版

## 证据附录

### v1.20.0
- 标题: v1.20.0
- 类型: 正式版
- 发布时间: 2026-12-01 07:46:03 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.20.0
- GitHub release body:
# Warp v1.20.0

## New features

### Forward-mode derivatives with jets

> [!IMPORTANT]
> This is an experimental feature. The API may change without a formal deprecation cycle.

Warp 1.20 adds experimental forward-mode jets. A jet carries derivatives along with its value, so one forward pass through an ordinary `@wp.func` with `Any`-typed parameters returns the value, gradient, and dense Hessian without hand-written derivatives. Seed the inputs with `wp.JetSpace()` for first derivatives or with `wp.JetSpace2()` to add second derivatives (#1813).

Jets help when every thread needs derivatives of a small function with a few inputs, as in a per-thread Newton solve. Reverse mode on its own gives only first derivatives, one output per backward sweep. Jets also work with `wp.Tape`, so reverse mode over first-order jets gives Hessian-vector products.

```python
from typing import Any

import warp as wp

# New in 1.20: a second-order jet space over two scalar inputs (width 2).
J2 = wp.JetSpace2((wp.float32, wp.float32))

@wp.func
def rosenbrock(x: Any, y: Any):
    return (1.0 - x) ** 2.0 + 100.0 * (y - x * x) ** 2.0

@wp.kernel(enable_backward=False)
def evaluate(points: wp.array[wp.vec2], grad: wp.array[J2.grad_type_scalar], hess: wp.array[J2.hess_type_scalar]):
    i = wp.tid()
    x, y = J2.seed(points[i][0], points[i][1])  # each input gets its own derivative direction
    f = rosenbrock(x, y)  # value, gradient, and Hessian in one forward pass
    grad[i] = f.grad  # the jet's derivatives (df/dx, df/dy), not a reverse-mode wp.array.grad
    hess[i] = f.hess  # the jet's dense Hessian, a 2x2 matrix of second derivatives

points = wp.array([(0.5, 0.5), (1.0, 1.0)], dtype=wp.vec2)  # the second point is the minimum
grad = wp.zeros(len(points), dtype=J2.grad_type_scalar)...
- 外链文档摘录:
  - https://nvidia.github.io/warp/v1.20/user_guide/forward_mode_jets.html
    Forward-mode jets — Warp 1.20.0
    Forward-mode jets are experimental and subject to change without a formal deprecation cycle.
    A forward-modejetcarries a value and its derivatives along a fixed number of directions. The number of directions
    Jets fit local derivatives with a small, fixed number of directions. First-order jets give Jacobians or directional
    Jets are a good fit when many outputs share work. For a function with three inputs and 32 outputs, a width-3 jet carries
    the three directions through one forward pass. A row-by-row reverse-mode Jacobian takes 32 backward sweeps. Jets can
    Consider\(u = a + b\)and\(v = a - b\)at\(a = 2, b = 3\). A width-2
    importwarpaswpsum_difference_space=wp.JetSpace((wp.float32,wp.float32))# One direction per input.@wp.kernel(enable_backward=False)defsum_difference(jacobian:wp.array[sum_difference_space.grad_type_scalar]):# Coordinate directions: a.grad = (1, 0), b.grad = (0, 1).a,b=sum_difference_space.seed(2.0,3.0)u=a+bv=a-bjacobian[0]=u.gradjacobian[1]=v.gradjacobian=wp.zeros(2,dtype=sum_difference_space.grad_type_scalar)wp.launch(sum_difference,dim=1,outputs=[jacobian])print(f"jacobian =\n{jacobian.numpy()}")
    \[x = \text{value} + \sum_{q=1}^{w} \text{grad}_q \, \varepsilon_q\]
    Their products vanish, so\(\varepsilon_q \varepsilon_r = 0\)for all\(q, r\). When two jets multiply, their
    for a 2x2 matrix. Inputs and intermediates of the same kind use the same type within a space.
    , a plain Warp\(2 \times w\)matrix with one row per component.
    Consider a two-link arm in 2D. Its four degrees of freedom are the two components of
    can seed the inputs in a width-4 jet space, one direction per scalar component. The gradient
    fromtypingimportAnyimportnumpyasnpimportwarpaswpJ=wp.JetSpace((wp.vec2,wp.float32,wp.float32))# width 4@wp.funcdefresidual(base_pos:Any,shoulder_angle:Any,elbow_angle:Any,target_pos:wp.vec2):# Both links have unit length.elbow_pos=base_pos+wp.cos(shoulder_angle)*wp.vec2(1.0,0.0)+wp.sin(shoulder_angle)*wp.vec2(0.0,1.0)forearm_angle=shoulder_angle+elbow_angleend_pos=elbow_pos+wp.cos(forearm_angle)*wp.vec2(1.0,0.0)+wp.sin(forearm_angle)*wp.vec2(0.0,1.0)returnend_pos-target_pos@wp.kernel(enable_backward=False)defresidual_jacobian(base_pos:wp.array[wp.vec2],shoulder_angle:wp.array[float],elbow_angle:wp.array[float],target_pos:wp.array[wp.vec2],jacobian:wp.array[J.grad_type_vec2],# a vec2 jet's gradients: 2x4 here):tid=wp.tid()jet_base_pos,jet_shoulder_angle,jet_elbow_angle=J.seed(base_pos[tid],shoulder_angle[tid],elbow_angle[tid])jet_residual=residual(jet_base_pos,jet_shoulder_angle,jet_elbow_angle,target_pos[tid])jacobian[tid]=jet_residual.gradbase_pos=wp.array([[0.0,0.0]],dtype=wp.vec2)shoulder_angle=wp.array([np.radians(45.0)],dtype=float)elbow_angle=wp.array([np.radians(-45.0)],dtype=float)target_pos=wp.array([[-0.5,0.5]],dtype=wp.vec2)jacobian=wp.zeros(1,dtype=J.grad_type_vec2)wp.launch(residual_jacobian,dim=1,inputs=[base_pos,shoulder_angle,elbow_angle,target_pos],outputs=[jacobian])print(f"jacobian =\n{np.round(jacobian.numpy()[0],4)}")
    [[ 1.      0.     -0.7071  0.    ]
    [ 0.      1.      1.7071  1.    ]]
    . Supported types include scalars,
    gives width 4. Two
    endpoints of a spring give width 6.
    field is a\(2 \times w\)matrix for a space of width\(w\).
    Jd=wp.JetSpace((wp.float32,wp.float32),width=1)@wp.kernel(enable_backward=False)defresidual_directional_derivative(base_pos:wp.array[wp.vec2],shoulder_angle:wp.array[float],elbow_angle:wp.array[float],target_pos:wp.array[wp.vec2],residual_jvp:wp.array[Jd.grad_type_vec2],):tid=wp.tid()# Increase the shoulder angle and decrease the elbow angle at the same rate.jet_shoulder_angle,jet_elbow_angle=Jd.directional(shoulder_angle[tid],elbow_angle[tid],1.0,-1.0)jet_residual=residual(base_pos[tid],jet_shoulder_angle,jet_elbow_angle,target_pos[tid])residual_jvp[tid]=jet_residual.gradresidual_jvp=wp.zeros(1,dtype=Jd.grad_type_vec2)wp.launch(residual_directional_derivative,dim=1,inputs=[base_pos,shoulder_angle,elbow_angle,target_pos],outputs=[residual_jvp],)print("residual_jvp =",np.round(residual_jvp.numpy()[0,:,0],4))
    residual_jvp = [-0.7071  0.7071]
    Jn=wp.JetSpace(4)# four scalars, width 4@wp.kernel(enable_backward=False)defsum_of_cubes_gradient(x:wp.array2d[float],gradient:wp.array[Jn.grad_type_scalar]):tid=wp.tid()total=Jn.constant(0.0)forkinrange(4):xk=Jn.variable(x[tid,k],k)total=total+xk*xk*xkgradient[tid]=total.gradx=wp.array([[1.0,2.0,3.0,4.0]],dtype=float)gradient=wp.zeros(1,dtype=Jn.grad_type_scalar)wp.launch(sum_of_cubes_gradient,dim=1,inputs=[x],outputs=[gradient])print("gradient =",gradient.numpy()[0])
    gradient = [ 3. 12. 27. 48.]
    rotation_space=wp.JetSpace((wp.vec3,))# a rotation vector, width 3@wp.kernel(enable_backward=False)defrotation_derivative(out:wp.array[rotation_space.grad_type_vec3]):theta=rotation_space.seed(wp.vec3(0.0,0.0,0.0))x=wp.quat_rotate(rotation_space.exp_map(theta),wp.vec3(1.0,0.0,0.0))out[0]=x.grad# row r: derivatives of component r along the three rotation axesout=wp.zeros(1,dtype=rotation...
  - https://nvidia.github.io/warp/v1.20/domain_modules/sparse.html#batches-of-vectors
    Sparse Matrices — Warp 1.20.0
    that implements common sparse matrix operations for simulation. The module provides efficient implementations of Block Sparse Row (BSR) matrices, with Compressed Sparse Row (CSR) matrices supported as a special case with 1x1 block size.
    importwarpaswpfromwarp.sparseimportbsr_from_triplets# Create a 4x4 sparse matrix with 2x2 blocksrows=wp.array([0,1,2],dtype=int)# Row indicescols=wp.array([1,2,3],dtype=int)# Column indicesvals=wp.array([...],dtype=float)# Block values# Create BSR matrixA=bsr_from_triplets(rows_of_blocks=2,# Number of rows of blockscols_of_blocks=2,# Number of columns of blocksrows=rows,# Row indicescolumns=cols,# Column indicesvalues=vals# Block values)
    fromwarp.sparseimportbsr_zeros,bsr_identity,bsr_diag# Create empty matrixA=bsr_zeros(rows_of_blocks=4,cols_of_blocks=4,block_type=wp.float32)# Create identity matrixI=bsr_identity(rows_of_blocks=4,block_type=wp.float32)# Create diagonal matrixD=bsr_diag(diag=wp.array([1.0,2.0,3.0,4.0]))
    BSR matrices support different block sizes. For example:
    # 1x1 blocks (CSR format)A=bsr_zeros(4,4,block_type=wp.float32)# 3x3 blocksA=bsr_zeros(2,2,block_type=wp.mat33)# Rectangular block sizesA=bsr_zeros(2,3,block_type=wp.mat23)
    fromwarp.sparseimportbsr_copy,bsr_assign# Convert block size from 2x2 to 1x1 (BSR to CSR)A_csr=bsr_copy(A,block_shape=(1,1))# Convert block size from 1x1 to 2x2 (CSR to BSR)A_bsr=bsr_copy(A,block_shape=(2,2))# Convert scalar type from float32 to float64A_double=bsr_copy(A,scalar_type=wp.float64)# Convert both block size and scalar typeA_new=bsr_copy(A,block_shape=(2,2),scalar_type=wp.float64)# In-place conversion using bsr_assignB=bsr_zeros(rows_of_blocks=4,cols_of_blocks=4,block_type=wp.mat22)bsr_assign(src=A,dest=B)# Converts A to 2x2 blocks and stores in B
    # Valid conversions:A=bsr_zeros(4,4,block_type=wp.mat22)# 8x8 matrix with 2x2 blocksB=bsr_copy(A,block_shape=(1,1))# 8x8 matrix with 1x1 blocksC=bsr_copy(A,block_shape=(4,4))# 8x8 matrix with 4x4 blocks# Invalid conversion (will raise ValueError):D=bsr_copy(A,block_shape=(3,3))# 3x3 blocks don't divide 8x8 evenly
    arrays may have additional allocated capacity. For compact matrices, the active count is stored on
    For padded matrices, this is the total row-capacity storage size, not
    changed by the capture. If the same capture has already recorded a topology
    If the stored block count has been changed from outside of the
    Row Capacity and Padded Topology#
    Warp also supports matrices with reserved row capacity. These matrices use
    offsets[row] + row_counts[row]     : offsets[row + 1]                slack capacity
    offsets[row]                       : offsets[row + 1]                total row capacity
    0 <= row_counts[row] <= offsets[row + 1] - offsets[row]
    may be unset. In that case sparse operations infer active row counts from adjacent offsets. For padded matrices,
    to identify the active entries in padded rows.
    to allocate an empty padded matrix with reserved storage:
    # Reserve eight block slots per row.A=bsr_zeros(rows,cols,block_type=wp.float32,row_capacity=8)# Or reserve per-row capacity from a Warp array.row_capacity=wp.array([2,0,4],dtype=int,device=device)A=bsr_zeros(3,cols,block_type=wp.float32,device=device,row_capacity=row_capacity)
    Padded matrices created during CUDA graph capture follow normal graph-capture allocation semantics.
    Inside CUDA capture, use a uniform integer
    Operations that may change topology accept a
    compact  rebuild compact topology, discarding row padding
    padded   write into existing per-row capacity
    For example, a compact source can be copied into an already padded destination:
    fromwarp.sparseimportbsr_assign,bsr_set_zero,bsr_zerosdest=bsr_zeros(src.nrow,src.ncol,src.values.dtype,device=src.device,row_capacity=src.ncol)bsr_set_zero(dest,topology="padded")# keep row capacity, clear active rowsbsr_assign(dest=dest,src=src,topology="padded")
    keeps row capacity only when the matrix size is unchanged. If a new size is provided, the resized empty matrix starts with no row capacity.
    Padded topology-changing operations ignore row-capacity overflow by default and record status on the destination matrix.
    reads device status on the host, it raises during live CUDA graph capture.
    updated in place using native compression support without
    to additionally pack active blocks into compact row storage:
    to preserve per-row capacity; compression cannot increase the active block count, so this padded mode does not report row-capacity overflow. The API does not guarantee that existing storage buffers are preserved.
    When entries are generated directly into existing padded BSR row capacity, call
    Repeated Fixed-Topology Value Assembly#
    dimensions and topology arrays must remain unchanged while a mapping is reused.
    changes made through Warp sparse APIs, custom kernels, external libraries, or a
    in a CUDA graph. Mapped value updates are dimensioned by the host-side
    If the goal is to copy the matrix or change its scalar type or block shape, use
    For matric...
- Compare 摘要: v1.19.0 -> v1.20.0
  - commits: 213
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 12102
  - deletions: 2089
  - top directories: .claude, .coderabbit.yml, .codex, .gitattributes, .github, .gitlab-ci.yml
  - representative files:
    - docs/user_guide/forward_mode_jets.rst (added, +722/-0)
    - docs/user_guide/interoperability/cutile.rst (added, +707/-0)
    - CHANGELOG.md (modified, +635/-1)
    - design/hanging-node-elimination.md (added, +621/-0)
    - asv/benchmarks/texture_render.py (added, +544/-0)
    - design/cutile-foreign-function-bridge.md (added, +543/-0)
    - design/forward-mode-jets.md (added, +538/-0)
    - design/cpu-block-dim-fibers.md (modified, +165/-351)

### v1.19.0
- 标题: v1.19.0
- 类型: 正式版
- 发布时间: 2026-11-02 13:20:44 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.19.0
- GitHub release body:
# Warp v1.19.0

Warp v1.19 is a regular feature release with updates across the library. Highlights include reusable sparse assembly, new sparse preconditioners, Surface Nets meshing, CPU performance improvements, and experimental texture-sampling gradients.

## New features

### Reuse sparse structure across updates

In time stepping or a nonlinear FEM solve, a matrix's coefficients can change repeatedly while the mesh connectivity and degrees of freedom stay fixed. Reusing the nonzero pattern avoids sorting and merging the same row and column indices at every assembly. `warp.sparse.bsr_set_from_triplets(..., build_mapping=True)` returns a `BsrTripletMap` for subsequent value updates with `bsr_set_from_mapped_values()` (#1923).

```python
import warp as wp
import warp.sparse as sparse

rows = wp.array([0, 0, 1], dtype=wp.int32)
cols = wp.array([0, 0, 1], dtype=wp.int32)
values = wp.array([1.0, 2.0, 3.0], dtype=wp.float32)
A = sparse.bsr_zeros(2, 2, block_type=wp.float32)
# New in 1.19: build a reusable map for later value updates.
mapping = sparse.bsr_set_from_triplets(
    A, rows, cols, values, prune_numerical_zeros=False, build_mapping=True
)
values.assign([4.0, 5.0, 6.0])
sparse.bsr_set_from_mapped_values(A, mapping, values)
print(A.values.numpy()[:A.nnz_sync()])  # [9. 6.]
```

Build mappings with compact topology and `prune_numerical_zeros=False`, and keep the destination topology unchanged. The default gather reduction avoids atomics. `reduction="atomic"` permits an accumulation order that can vary between runs.

For repeated FEM bilinear assembly, select the corresponding construction policy, then reuse the same output matrix:

```python
import warp as wp
import warp.fem as fem

@fem.integrand
def mass(s: fem.Sample, u: fem.Field, v: fem.Field):
    return u...
- 外链文档摘录:
  - https://nvidia.github.io/warp/v1.19/api_reference/_generated/warp.fem.integrate.html#warp.fem.integrate
    warp.fem.integrate — Warp 1.19.0
    warp.fem.integrate(integrand,domain=None,quadrature=None,fields=None,values=None,accumulate_dtype=warp.float64,output_dtype=None,output=None,device=None,temporary_store=None,kernel_options=None,assembly=None,add=False,bsr_options=None,)[source]#
    values(dict[str,Any]|None) – Additional variable values to be passed to the integrand, can be of any type accepted by warp kernel launches. Keys in the dictionary must match integrand parameter names.
    add(bool) – If True andoutputis provided, add the integration result tooutputinstead of replacing its content
    bsr_options(dict[str,Any]|None) – Additional options to be passed to the sparse matrix construction algorithm.
    In addition to sparse options,
    selection of a suitable construction method, whose choices may change in future releases;
    spaces, restrictions, and quadrature topology remain unchanged; call again with
    to rebuild the map after any of those change. Building the map does not synchronize with the host;
    the mapped assembly strategy must remain unchanged. Non-mapped FEM writes invalidate the cached map,
    but in-place changes made by custom kernels or external libraries cannot be detected; violating this
  - https://nvidia.github.io/warp/v1.19/user_guide/compatibility.html#array-subclass-compatibility
    Compatibility & Support — Warp 1.19.0
    Platform compatibility: What platforms, operating systems, and hardware Warp currently supports
    Array subclass compatibility: How initialized array subclasses interact with Warp APIs, including requirements and limitations
    Support policies: How Warp evolves over time, including versioning, deprecation, and lifecycle management
    This section describes the platforms, operating systems, and GPU architectures that Warp supports,
    Warp supports a range of operating systems and CPU architectures, with GPU acceleration available
    on platforms with NVIDIA CUDA support. The following table summarizes platform support:
    CUDA 13.4+
    Windows on Arm supports CPU execution and experimental CUDA acceleration. Starting with Warp 1.19.0,
    PyPI releases and release candidates include a Windows on Arm wheel; nightly builds do not.
    Python: Version 3.10 or newer
    Linux (GLIBC 2.28+ for
    , GLIBC 2.34+ for
    PyPI and nightly wheels for Linux and Windows use CUDA Toolkit 13.4. They require an
    NVIDIA R580-series or newer driver and a Turing (
    ) or newer GPU for CUDA acceleration.
    For CUDA 12 environments, download a
    wheel fromGitHub Releasesorbuild Warp from source with CUDA 12.
    CUDA 12.x
    GeForce GTX 9xx series
    CUDA 13.x
    GeForce RTX 20xx series
    To determine your GPU’s compute capability, seeNVIDIA CUDA GPUs.
    CUDA 12.9 builds for Linux AArch64, including
    For those targets on Linux AArch64, build from source with CUDA Toolkit 12.0 through 12.8;
    see theCUDA 12.9 limitation on Linux ARM platforms.
    Driver Requirements: The driver requirements are determined by the CUDA Toolkit version used to build the Warp
    can require a newer driver; seeCUDA Requirements.
    ) atomic operations require compute capability 7.0+ (Volta).
    requires compute capability 6.0+ (Pascal). When targeting older GPUs, it returns zero without modifying
    CPU-only executionis supported on all supported platforms for users without a compatible GPU or driver.
    Windows: Microsoft Visual Studio 2019+
    Linux: GCC 9.4+ (C++17 support)
    Python 3.10+
    CUDA Toolkit (required to build Warp with GPU support, not available on macOS):
    Minimum: CUDA Toolkit 12.0 (13.4 on Windows on Arm)
    For full libmathdx support: CUDA Toolkit 12.6.3+
    For conditional graph node support: CUDA Toolkit 12.4+
    Building from source with CUDA 12 remains supported on Windows x86-64 and Linux, subject to the
    driver and GPU architecture requirements above. A CUDA Toolkit is not needed for a CPU-only build.
    No API Stability: Command-line options, arguments, and programmatic interfaces may change between
    Users building Warp from source should expect build script interfaces to change between releases and
    Added in version 1.19.
    outputs, Python array operators, struct fields, and allocation/copy helpers.
    and other restrictions; subclassing does not add capabilities to a family.
    Copying, cloning, NumPy conversion, and filling remain unsupported for
    their existing dtype, layout, and device requirements; for example, CUDA
    A subclass can attach Python metadata while using ordinary array annotations:
- Compare 摘要: v1.18.0 -> v1.19.0
  - commits: 164
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 16787
  - deletions: 4137
  - top directories: .claude, .codex, .github, .gitlab-ci.yml, .gitlab, .nspect-allowlist.toml
  - representative files:
    - warp/_src/builtins.py (modified, +1740/-593)
    - warp/__init__.pyi (modified, +1705/-569)
    - warp/_src/context.py (modified, +1229/-287)
    - warp/_src/optim/fsai.py (added, +1231/-0)
    - warp/_src/geometry/surface_nets.py (added, +1084/-0)
    - warp/_src/deterministic.py (modified, +705/-274)
    - warp/_src/codegen.py (modified, +512/-144)
    - warp/_src/optim/linear.py (modified, +586/-6)

### v1.18.0
- 标题: v1.18.0
- 类型: 正式版
- 发布时间: 2026-10-05 08:24:57 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.18.0
- GitHub release body:
# Warp v1.18.0

Warp v1.18 introduces the `warp.geometry` module, with Python and kernel APIs for extracting meshes from implicit fields and sampled rigid motion, and improving 2D triangulations directly on the device. Experimental CPU block execution improves tile portability by supporting the same explicit `block_dim` on CPU and CUDA. The release also supports automatic differentiation through vector and matrix component updates in arrays and avoids unnecessary GPU-to-CPU transfers of sparse-matrix block counts.

> [!IMPORTANT]
> The default PyPI and nightly wheels for Linux and Windows now use CUDA Toolkit 13.4. CUDA acceleration requires an NVIDIA R580-series or newer driver and a Turing (`sm_75`) or newer GPU. CUDA 12 compatibility wheels remain available from [GitHub Releases](https://github.com/NVIDIA/warp/releases/tag/v1.18.0) with a `+cu12` version suffix.

## New features

### Sparse marching cubes

You can now extract an isosurface from a custom sparse volume or other geometry representation without converting it to a dense grid. `warp.geometry.sparse_marching_cubes()` accepts a callable that samples a scalar field at batches of query points, so your sampler can read directly from the existing data structure. Warp builds a Lipschitz octree to prune cells away from the requested surface and runs marching cubes on the remaining cells (#1803).

`nx`, `ny`, and `nz` specify grid-node counts, as in dense marching cubes. The field callable accepts `wp.vec3` query points in batches and returns `wp.float32` values on the same device. The output contains `wp.vec3` vertices and flat triangle indices, with three indices per face. This example evaluates a sphere field in a Warp kernel on the GPU and compares its evaluation count with sampling every node of a `257³` gr...
- 外链文档摘录:
  - https://github.com/NVIDIA/warp/releases/tag/v1.18.0
    Release v1.18.0 · NVIDIA/warp · GitHub
    github-actionsreleased this05 Oct 00:24
    Warp v1.18 introduces the
    module, with Python and kernel APIs for extracting meshes from implicit fields and sampled rigid motion, and improving 2D triangulations directly on the device. Experimental CPU block execution improves tile portability by supporting the same explicit
    on CPU and CUDA. The release also supports automatic differentiation through vector and matrix component updates in arrays and avoids unnecessary GPU-to-CPU transfers of sparse-matrix block counts.
    The default PyPI and nightly wheels for Linux and Windows now use CUDA Toolkit 13.4. CUDA acceleration requires an NVIDIA R580-series or newer driver and a Turing (
    ) or newer GPU. CUDA 12 compatibility wheels remain available fromGitHub Releaseswith a
    accepts a callable that samples a scalar field at batches of query points, so your sampler can read directly from the existing data structure. Warp builds a Lipschitz octree to prune cells away from the requested surface and runs marching cubes on the remaining cells (#1803).
    )print(f"Mesh:{vertices.shape[0]:,}vertices,{indices.shape[0]//3:,}triangles")print(f"Sparse field evaluations:{stats['field_evaluations']:,}")print(f"Dense grid samples:{n**3:,}")
    Mesh: 77,094 vertices, 154,184 triangles
    Sparse field evaluations: 400,259
    Dense grid samples: 16,974,593
    Here, sparse extraction uses about 2.4% of the field evaluations required by dense sampling.
    . Cell selection and mesh connectivity remain fixed during differentiation.
    works for a true signed distance function. Fields that change faster with distance need a larger bound. Setting it too low can discard cells containing the surface.
    updates a 2D triangle mesh's connectivity on the device after its vertices move. It flips non-Delaunay interior edges in place.
    importwarpaswpimportwarp.geometrypositions=wp.array([[-3.0,0.0], [3.0,0.0], [0.0,1.0], [0.0,-1.0]],dtype=wp.vec2)triangles=wp.array([[0,1,2], [1,0,3]],dtype=wp.int32)flips=warp.geometry.delaunay_edge_flip(positions,triangles)neighbors,neighbor_edges=warp.geometry.tri_tri_adjacency(triangles,vertex_count=4)print(int(flips.numpy()[0]))# 1faces=triangles.numpy().tolist()print(sorted(set(faces[0])&set(faces[1])))# [2, 3]
    The shared diagonal changes from
    is reached. If you supply reference positions, the algorithm skips flips that would create degenerate triangles in the reference mesh. Both APIs support CUDA graph capture. Supply
    builds a single mesh of the space occupied by a rigid assembly across sampled poses. It samples a signed distance field on a dense grid. Each grid point queries every mesh at every supplied pose, so finer grids and more pose samples increase computation. Use the result for motion visualization or as an input to robotics clearance checks (#1824).
    importnumpyasnpimportwarpaswpimportwarp.geometrypoints=wp.array([[0,0,0], [1,0,0], [0,1,0], [0,0,1]],dtype=wp.vec3)faces=wp.array([0,2,1,0,3,2,0,1,3,1,2,3],dtype=wp.int32)mesh=wp.Mesh(points,faces,support_winding_number=True)poses=np.zeros((1,8,7),dtype=np.float32)poses[...,6]=1.0# Identity rotations, quaternion order xyzw.poses[0, :,0]=np.linspace(0.0,1.0,8)vertices,indices=warp.geometry.swept_volume_mesh(
    [mesh],poses,voxel_size=0.1,threshold=0.09)v=vertices.numpy()print(np.round(v.min(axis=0),2))# [-0.09 -0.09 -0.09]print(np.round(v.max(axis=0),2))# [2.09 1.09 1.09]
    See theswept-volume examplefor a procedural robot arm, animated USD input, and alternative sign modes.
    on the class to return vertices and triangle indices without creating an extractor instance (#1614):
    array with at least two nodes on every axis. You can differentiate the extracted vertex positions with respect to field values, with mesh connectivity held fixed. Theisosurface examplehas moved into
    This is an experimental feature. The API may change without a formal deprecation cycle.
    Tile kernels that require multiple cooperating logical threads within a block can now produce matching results on CPU and CUDA using the same explicit
    CPU execution defaults to one logical kernel thread per block. Cooperative CPU blocks schedule their logical threads on a single operating-system thread and can be substantially slower. They do not add CPU parallelism or vectorize execution across those logical threads. AddressSanitizer builds reject enabled CPU launches with
    Automatic differentiation now supports assignments and updates to individual components of array elements, such as vectors and matrices. Supported patterns include
    You no longer need to load the whole array element, modify a local copy, and write it back to differentiate a supported component assignment.
    option. Inlining removes call overhead by inserting the function body at each call site, which can increase code size. Set
    to let the compiler decide. The choice also applies to generated backward functions (#1849).
    importwarpaswpimportwarp.sparseassparserows=wp.array([0,0,1],dtype=wp.int32)columns=wp.array([0,0,1],dtype=wp.int...
  - https://github.com/NVIDIA/warp/blob/v1.18.0/docs/user_guide/programming_model/tiles.rst#cpu-tile-semantics
    warp/docs/user_guide/programming_model/tiles.rst at v1.18.0 · NVIDIA/warp · GitHub
    1919 lines (1426 loc) · 80.7 KB
    Block-based programming models such as those in OpenAI Triton have proved to be effective ways of expressing high-performance kernels that can leverage cooperative operations on modern GPUs.
    With Warp 1.5.0[1], developers now have access to new tile-based programming primitives in Warp kernels.
    SeeBuilding with MathDxfor more details when building the Warp locally with support for
    For guidance on MathDx LTO compile costs and development-time fallback flags,
    Warp's execution model allows users to specify a grid of logical threads with up to 4 dimensions for kernel execution at launch time.
    In the following example, we launch a grid of threads where each block is responsible for loading a row of data from a 2D array and computing its sum:
    :skipif: wp.get_cuda_device_count() == 0
    def compute(a: wp.array2d[float], b: wp.array2d[float]):
    a_np = np.arange(N).reshape(-1, 1) * np.ones((1, 256), dtype=float)
    b = wp.zeros((N,1), dtype=float)
    wp.launch_tiled(compute, dim=[a.shape[0]], inputs=[a, b], block_dim=TILE_THREADS)
    b = [   0.  256.  512.  768. 1024. 1280. 1536. 1792. 2048. 2304.]
    element in the launch grid. Each block then loads an entire row of 256 values from the
    cooperate to process it. A tile does not need one thread per element: in this example, 64
    threads process a 256-element tile. Define tile dimensions explicitly and use them for
    execution and performance choice rather than as the tile's logical extent.
    In Warp, tile objects are arrays of data where the tile elements may be scalars, vectors, matrices, or user-defined structures. Tiles can have up to four dimensions. We can load 2D tiles directly from 2D global memory arrays as follows:
    into 2D tiles of shape 16 x 16.
    For example, if the block dimension at launch is set to 64, a register tile with
    will result in each thread storing 4 elements.
    For this reason, operations on tiles tend to be expressed as higher-level maps, reductions, and reshaping operations that may transfer values through shared memory.
    Note that shared memory tile allocations are guaranteed to be 16-byte aligned.
    operation that returns a new tile adds its own storage to the request:
    TILE_DIM=32# one 32x32 float32 tile = 4,096 B@wp.kerneldefchained(a:wp.array3d[float],b:wp.array3d[float],out:wp.array3d[float]):i=wp.tid()A=wp.tile_load(a[i],shape=(TILE_DIM,TILE_DIM),storage="shared")# site 1B=wp.tile_load(b[i],shape=(TILE_DIM,TILE_DIM),storage="shared")# site 2T1=wp.tile_matmul(A,B)# site 3T2=wp.tile_matmul(T1,B)# site 4T3=wp.tile_matmul(T2,B)# site 5wp.tile_store(out[i],T3)# requests 5 x 4,096 = 20,480 B, although at most three tiles are ever live
    @wp.kernel(enable_backward=False)defreused_forward_only(a:wp.array3d[float],b:wp.array3d[float],out:wp.array3d[float]):i=wp.tid()A=wp.tile_load(a[i],shape=(TILE_DIM,TILE_DIM),storage="shared")# site 1B=wp.tile_load(b[i],shape=(TILE_DIM,TILE_DIM),storage="shared")# site 2T=wp.tile_zeros(shape=(TILE_DIM,TILE_DIM),dtype=float,storage="shared")# site 3for_inrange(3):wp.tile_matmul(A,B,T,alpha=1.0,beta=0.0)# writes into T, no new tilewp.tile_assign(A,T)wp.tile_store(out[i],A)# requests 3 x 4,096 = 12,288 B
    so a later call reuses the same bytes instead of adding to the request. A kernel reserves
    a total, so a chain of nested calls adds up along the deepest path.
    would raise the request by 1,024 B. It takes a maximum over
    would not change it at all.
    To bring a kernel back within the budget, start with the changes that apply to any kernel:
    is a compile-time constant no greater than :attr:`warp.config.max_unroll` (16 by default), and
    instead of staying flat. Measured on sm_86, a blocked multiply with two 1,024 B slices and a
    1,024 B accumulator requests 3,072 B when the loop bound arrives as a kernel argument, and
    17,408 B when the same loop reads
    the request flat can change gradients while leaving the forward result intact. Roll one freely
    tiles a kernel creates, so a smaller grid or batch leaves it unchanged.
    - Use the in-place forms, which do not support automatic differentiation:
    accumulate into it, instead of binding each product to a new name.
    memory for global memory and additional launches.
    compile time; seeShared memory overflowfor how the failure surfaces.
    Shared Tile Load Performance
    - Vectorized float4 (2D+ tiles):Reinterprets memory as 128-bit
    Requires the last dimension to be float4-aligned (
    last_dim * sizeof(T) % 16 == 0
    source array, 16-byte aligned base address, tile in-bounds, and float4-aligned outer-dimension strides.
    - Coalesced byte-copy (large element types, ``sizeof(T) > 16``):For types like
- Compare 摘要: v1.17.0 -> v1.18.0
  - commits: 178
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 8908
  - deletions: 5711
  - top directories: .clang-format, .claude, .codex, .gitattributes, .github, .gitlab-ci.yml
  - representative files:
    - .github/workflows/ci.yml (modified, +519/-80)
    - design/cpu-block-dim-fibers.md (added, +598/-0)
    - .claude/skills/changelog-audit/SKILL.md (removed, +0/-531)
    - .codex/skills/changelog-audit/SKILL.md (removed, +0/-531)
    - .claude/skills/release-audit/references/report-template.md (removed, +0/-521)
    - .codex/skills/release-audit/references/report-template.md (removed, +0/-521)
    - .claude/skills/warp-release-audit/SKILL.md (added, +493/-0)
    - .codex/skills/warp-release-audit/SKILL.md (added, +493/-0)

### v1.17.0
- 标题: v1.17.0
- 类型: 正式版
- 发布时间: 2026-08-31 15:13:49 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.17.0
- GitHub release body:
# Warp v1.17.0

Warp v1.17 expands geometry queries with sphere and capsule searches over BVHs, exact sphere queries against mesh triangles, and direct access to a mesh's BVH. Tiles now support matrix-row indexing, CG and CR solvers can restart periodically, and new controls let you tune and inspect CUDA kernel resource use. The release also includes experimental native build hooks for external C++ and CUDA integrations, along with native CPU support when building Warp from source on Windows ARM64.

If you are upgrading, note that implicit conversion of Python and Warp numeric scalars to composite types has been removed; see [Removals and deprecations](#rn-v117-removals-and-deprecations) for migration guidance.

## New features

### Sphere and capsule spatial queries

A BVH can now be queried with a sphere or capsule instead of first converting the search region to an AABB. `wp.bvh_query_sphere()` finds item bounds that overlap a sphere using an exact sphere-AABB test. `wp.bvh_query_capsule()` searches for item bounds that overlap the volume swept by moving a sphere along a line segment. Capsule queries are conservative: they do not miss bounds within the requested radius, but they can return extra candidates near AABB corners (#1741).

A capsule query takes a start point and a direction rather than two endpoints. To query the segment from `p0` to `p1`, pass `p0` as the start and `p1 - p0` as the direction to `wp.bvh_query_capsule()`. By default, traversal continues indefinitely along that direction. Pass `max_dist=1.0` to `wp.bvh_query_next()` to limit the query to the full segment, including both endpoints. If `p0 == p1`, use `wp.bvh_query_sphere()` instead.

`wp.mesh_get_bvh()` exposes a mesh's internal BVH to the general `wp.bvh_query_*()` APIs. This makes BVH-on...
- 外链文档摘录:
  - https://github.com/NVIDIA/warp/releases
    github-actionsreleased this30 Nov 23:46
    This is an experimental feature. The API may change without a formal deprecation cycle.
    Warp 1.20 adds experimental forward-mode jets. A jet carries derivatives along with its value, so one forward pass through an ordinary
    to add second derivatives (#1813).
    fromtypingimportAnyimportwarpaswp# New in 1.20: a second-order jet space over two scalar inputs (width 2).J2=wp.JetSpace2((wp.float32,wp.float32))@wp.funcdefrosenbrock(x:Any,y:Any):return(1.0-x)**2.0+100.0*(y-x*x)**2.0@wp.kernel(enable_backward=False)defevaluate(points:wp.array[wp.vec2],grad:wp.array[J2.grad_type_scalar],hess:wp.array[J2.hess_type_scalar]):i=wp.tid()x,y=J2.seed(points[i][0],points[i][1])# each input gets its own derivative directionf=rosenbrock(x,y)# value, gradient, and Hessian in one forward passgrad[i]=f.grad# the jet's derivatives (df/dx, df/dy), not a reverse-mode wp.array.gradhess[i]=f.hess# the jet's dense Hessian, a 2x2 matrix of second derivativespoints=wp.array([(0.5,0.5), (1.0,1.0)],dtype=wp.vec2)# the second point is the minimumgrad=wp.zeros(len(points),dtype=J2.grad_type_scalar)hess=wp.zeros(len(points),dtype=J2.hess_type_scalar)wp.launch(evaluate,dim=len(points),inputs=[points],outputs=[grad,hess])print(f"grad =\n{grad.numpy()}")print(f"hess =\n{hess.numpy()}")
    Every intermediate jet carries all seeded directions, and second-order jets also carry the full Hessian. Register use and compile time therefore grow linearly with the number of inputs for first-order jets and quadratically for second-order jets. Kernels that only use jets can skip reverse-mode code generation with
    and other built-ins without jet support accept plain values only.
    sets up a CG, CR, BiCGSTAB, or GMRES solve once and allocates its workspace up front (#2205). Each
    One call can solve several right-hand sides as independent systems and start from an initial guess. Iteration counts and residuals stay in device arrays, so solves can be captured in CUDA graphs after a warm-up call.
    Later solves use coefficients changed in place, as the example shows, but changing the sparsity pattern requires a new
    . A fixed preconditioner can be passed as
    and the other solver functions,
    . It does not support reverse-mode differentiation.
    now also accepts a contiguous 2-D array with one vector per row, so one call multiplies a sparse matrix by a batch of vectors.
    uses it for multiple right-hand sides (#2204). The
    , so simulations and optimizations that apply sparse operators can differentiate through them. Gradients flow to the input vector and to the stored values of the input matrices (#2286,#2287). In Warp 1.19,
    importwarpaswpimportwarp.sparseassparserows,cols=wp.array([0,0,1],dtype=int),wp.array([0,1,1],dtype=int)A=sparse.bsr_from_triplets(2,2,rows,cols,wp.array([2.0,1.0,3.0],dtype=float))A.values.requires_grad=Truex=wp.array([1.0,2.0],dtype=float,requires_grad=True)withwp.Tape()astape:# New in 1.20: bsr_mv() records its adjoint on the tape.y=sparse.bsr_mv(A,x)tape.backward(grads={y:wp.ones_like(y)})print("x.grad:",x.grad.numpy())# column sums of A: [2. 4.]print("A.values.grad:",A.values.grad.numpy())# x at each stored block's column: [1. 2. 2.]
    computes an LU factorization with partial pivoting (#2237).
    computes a Bunch-Kaufman LDLᵀ factorization of a symmetric matrix that may be indefinite (#2238). It uses symmetric row and column interchanges, and
    has 1×1 and 2×2 diagonal blocks. Both functions accept square
    tiles on CPU and CUDA.
    referencedescribes how the pivots mark the 2×2 blocks. Gradients flow through the factors with the pivots held fixed.
    adjoint needs extra shared memory in kernels compiled with backward support, which can limit the tile size. Theshared memory budgetsection describes forward-only options.
    roto5296, anish-01, and 5 other contributors
    github-actionsreleased this02 Nov 05:20
    Warp v1.19 is a regular feature release with updates across the library. Highlights include reusable sparse assembly, new sparse preconditioners, Surface Nets meshing, CPU performance improvements, and experimental texture-sampling gradients.
    In time stepping or a nonlinear FEM solve, a matrix's coefficients can change repeatedly while the mesh connectivity and degrees of freedom stay fixed. Reusing the nonzero pattern avoids sorting and merging the same row and column indices at every assembly.
    importwarpaswpimportwarp.sparseassparserows=wp.array([0,0,1],dtype=wp.int32)cols=wp.array([0,0,1],dtype=wp.int32)values=wp.array([1.0,2.0,3.0],dtype=wp.float32)A=sparse.bsr_zeros(2,2,block_type=wp.float32)# New in 1.19: build a reusable map for later value updates.mapping=sparse.bsr_set_from_triplets(A,rows,cols,values,prune_numerical_zeros=False,build_mapping=True)values.assign([4.0,5.0,6.0])sparse.bsr_set_from_mapped_values(A,mapping,values)print(A.values.numpy()[:A.nnz_sync()])# [9. 6.]
    , and keep the destination topology unchanged. The default gather reduction avoids atomics.
    importwarpaswpimportwarp.femasfem@fem.integranddefmass(s:fem.Sa...
  - https://nvidia.github.io/warp/v1.17/user_guide/installation.html#building-from-source
    Installation — Warp 1.17.0
    Warp requires Python 3.10 or newer. We publish
    wheels on PyPI for Windows (x86-64), Linux (x86-64 and AArch64), and macOS (Apple Silicon). The Windows x86-64 and Linux wheels support CPU execution and CUDA acceleration. CUDA acceleration requires a supported NVIDIA GPU and driver. The macOS wheels support CPU execution but not Metal acceleration.
    If you plan to install nightly builds regularly, you can simplify future installations by adding NVIDIA’s package
    By default, the CUDA variant with the latest toolkit version is installed:
    # CPU-only (no CUDA dependencies)$condainstallconda-forge::warp-lang=*=*cpu*# CUDA 12.9$condainstallconda-forge::warp-lang=*=*cuda129*
    Copy the URL of the appropriate wheel file (
    warp-lang-{ver}+cu13-py3-none-{platform}.whl
    flag changes the driver requirements.
    The quick build skips CUDA backward compatibility, so the minimum required driver is determined by the CUDA Toolkit version.
    Refer to thelatest CUDA Toolkit release notesto find the minimum required driver for different CUDA Toolkit versions
    (e.g.,this table from CUDA Toolkit 12.9).
    Insufficient CUDA driver version.
    The minimum required CUDA driver version is 12.0, but the installed CUDA driver version is 11.8.
    This will make CUDA devices unavailable, but the CPU can still be used.
    Build Warp from source using a CUDA Toolkit that’s compatible with the installed driver.
    Also note that full support for tile-based MathDx features requires CUDA version 12.6.3 or later. SeeFailed to compile LTO Error Messagefor more information.
    CUDA 12.9 limitation on Linux ARM platforms#
    When building Warp from source with CUDA 12.9 on a Linux ARM platform (including NVIDIA Jetson platforms),
    the resulting binary will not support Maxwell, Pascal, or Volta GPU architectures due to abugin the CUDA 12.9 Toolkit which limits the number of architectures that
    can be compiled at once.
    If support for these architectures is required, build Warp using a CUDA Toolkit prior to 12.9.
    Note that CUDA 13.0 dropped support for the same architectures entirely.
    Warp supports Python versions 3.10 onwards. Note thatsome optional dependencies may not support the latest version of Python.
    The following optional dependencies are required to support certain features:
    usd-core: Required for some Warp examples, tests, and the
    On Linux aarch64 systems where
    wheels are not available,usd-exchangecan be installed as a drop-in replacement.
    Paddle: Required for Paddle interoperability (seePaddle).
    NVTX for Python: Required to use
    (Windows) Microsoft Visual Studio, minimum version 2019
    (Linux) GCC, minimum version 9.4
    A CUDA Toolkit is not required for a CPU-only build. CUDA-enabled builds on Windows and Linux requireCUDA Toolkit12.0 or newer.
    Upon success, the script will output platform-specific binary files in
    Unless a CUDA Toolkit path is provided explicitly,
    The CUDA Toolkit containing
    The standard CUDA installation locations for the operating system
    If no CUDA Toolkit is found,
    builds Warp without CUDA support.
    By default, CUDA libraries (cudart, NVRTC, nvJitLink, MathDx) are linked statically
    to produce self-contained binaries. To link against shared CUDA libraries instead,
    library will be reflected in the Python package.
    The commands shown below require CMake 3.24 or newer and Ninja. CMake also uses
    a Python 3.10+ environment with NumPy installed to regenerate derived native
    From the repository root, the recommended path usesuvto prepare the Python environment before
    , use a Python environment you manage and install NumPy before
    The default CMake build enables CUDA on Linux and Windows, disables CUDA on
    for a CPU-only CMake build. CUDA builds default to a
- Compare 摘要: llvm-sdk-22.1.8-warp.1 -> v1.17.0
  - commits: 152
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 9379
  - deletions: 5704
  - top directories: .claude, .codex, .github, .gitignore, .gitlab-ci.yml, .gitlab
  - representative files:
    - docs/project/contribution_guide.rst (removed, +0/-629)
    - CONTRIBUTING.md (modified, +567/-4)
    - .github/workflows/ci.yml (modified, +448/-114)
    - .claude/skills/changelog-audit/SKILL.md (removed, +0/-531)
    - .codex/skills/changelog-audit/SKILL.md (removed, +0/-531)
    - .claude/skills/release-audit/references/report-template.md (removed, +0/-521)
    - .codex/skills/release-audit/references/report-template.md (removed, +0/-521)
    - .claude/skills/warp-release-audit/SKILL.md (added, +493/-0)

### llvm-sdk-22.1.8-warp.1
- 标题: LLVM SDK 22.1.8 (llvm-sdk-22.1.8-warp.1)
- 类型: 正式版
- 发布时间: 2026-08-07 09:54:26 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/llvm-sdk-22.1.8-warp.1
- GitHub release body:
Prebuilt LLVM/Clang SDKs that Warp's CPU-JIT compiler (`warp-clang`) links against. This is not a Warp release, and nothing here is required: if you install Warp from PyPI you can ignore this page, and if you build from source you can compile LLVM yourself with `build_lib.py --build-llvm`, which takes about an hour. These archives are the shortcut.

Warp builds its own rather than using the upstream clang+llvm binaries because the SDK ends up inside a PyPI wheel, and the upstream builds are far too large for that. These are cut down to clang and static libraries with no external dependencies, targeting the host backend and NVPTX, compiled for size.

Built from the [LLVM 22.1.8 source release](https://github.com/llvm/llvm-project/releases/tag/llvmorg-22.1.8) by the `Build LLVM SDK` workflow. The Linux archives are produced inside manylinux containers, which puts their glibc floor at 2.28 on x86_64 and 2.34 on aarch64. windows-x86_64 is built with the v142 toolset so that it remains linkable from VS2019, while windows-arm64 uses v143 and is still experimental. Per-platform build details are in `llvm-source-and-build-info.json`.

`sha256sum -c SHA256SUMS --ignore-missing` verifies the downloads. Once extracted, the tree works directly as `build_lib.py --llvm-path` or `WARP_LLVM_PATH`. See [tools/llvm/README.md](https://github.com/NVIDIA/warp/blob/f452084886ec38662d0e32ebba8813719951a8d5/tools/llvm/README.md) if you want to build one yourself.
- 外链文档摘录:
  - https://github.com/llvm/llvm-project/releases/tag/llvmorg-22.1.8
    Release LLVM 22.1.8 · llvm/llvm-project · GitHub
    github-actionsreleased this16 Jun 13:48
    - Linux x86_64(signature)
    - Linux Arm64(signature)
    - macOS Apple Silicon(ARM64) (signature)
    - Windows x64 (64-bit):installer(signature),archive(signature)
    - Windows on Arm (ARM64):installer(signature),archive(signature)
    Download links for common platforms will appear above once builds have completed, if they are available. Check the full list of release packages at the bottom of this release page if you do not find a link above.
    If you do not find a release package for your platform, you may be able to find a community built package on the LLVM Discourse forum thread for this release. Remember that these are built by volunteers and may not always be available. If you rely on a platform or configuration that is not one of the defaults, we suggest you use the binaries that your platform provides, or build your own release packages.
    Each platform has one binary release package. The file name starts with either
    and ends with the platform's name. For example,
    contains LLVM binaries for Arm64 Linux.
    In addition, source archives are available:
    👍44Matrix3600, Lev275568, RLR64, tnodir, deadmarshal, a5632645, Safari77, 0x00MagicKey, pancaker7777, samurai-busido, and 34 more reacted with thumbs up emoji😄10RLR64, SenseiDeElite, IvyXu420, fabyr, heenaset, william9523, lin72h, FIRESTARS-ZFYX, xgupta, and HelloWorldU reacted with laugh emoji🎉150xfeeddeadbeef, franckgaga, RLR64, tnodir, uwu-420, SenseiDeElite, pedroMVicente, fabyr, muguqti, selimozturk13, and 5 more reacted with hooray emoji❤️18RLR64, tnodir, Islam-Imad, uwu-420, LB--, SenseiDeElite, lucascampolimm, ameaninglessname, KAban24, fabyr, and 8 more reacted with heart emoji🚀16TotallyAaron, RLR64, marcauberer, uwu-420, hhoffstaette, SenseiDeElite, debohman, lucascampolimm, lin72h, FIRESTARS-ZFYX, and 6 more reacted with rocket emoji👀7RLR64, SenseiDeElite, brianhoy23, FIRESTARS-ZFYX, xgupta, kmplexr, and HelloWorldU reacted with eyes emoji
    - 👍44 reactions
    - 😄10 reactions
    - 🎉15 reactions
    - ❤️18 reactions
    - 🚀16 reactions
    - 👀7 reactions
  - https://github.com/NVIDIA/warp/blob/f452084886ec38662d0e32ebba8813719951a8d5/tools/llvm/README.md
    warp/tools/llvm/README.md at f452084886ec38662d0e32ebba8813719951a8d5 · NVIDIA/warp · GitHub
    92 lines (71 loc) · 4.17 KB
    SDKs Warp links its CPU-JIT compiler (
    Requires Python, a host C++ toolchain, and ~50 GB of disk. cmake and ninja
    pip install conan==2.30.0 cmake ninja
    conan create tools/llvm --version 22.1.8 \
    -pr:h tools/llvm/profiles/<platform> -pr:b default
    . On Windows and macOS pass the platform profile for
    -e LLVM_VERSION=22.1.8 -e BUNDLE_REVISION=1 \
    -e PROFILE=linux-x86_64 -e IMAGE_DIGEST=local -e OUTPUT_DIR=/warp/_sdk_assets \
    -e CONAN_VERSION=2.30.0 -e CMAKE_PIN=3.31.6 -e NINJA_PIN=1.11.1.4 \
    runners. To cross-compile from an
    x64 machine instead (fallback), pair the profiles; the recipe detects the
    cross build and compiles native x64 tablegen tools first:
    - windows-x86_64 builds require the MSVC v142 toolset (VS2019 floor: MSVC
    link compatibility is directional, so a v143-built SDK could not be
    linked by VS2019 users). CI installs the v142 component on the
    Visual Studio is newer than the profile's IDE mapping, add
    -c:a "tools.microsoft.msbuild:vs_version=<installed major, e.g. 17>"
    - windows-arm64 uses v143; its floor is VS2022.
    conan install --requires clang-warp/22.1.8 \
    -pr:h tools/llvm/profiles/<platform> -pr:b default \
    all five platforms, checks and packages each SDK, and runs a consumer smoke
    per the LLVM SDK distribution plan. Partial-platform dispatches build
    - Add the new version's source URL and sha256 to
- Compare 摘要: v1.16.0 -> llvm-sdk-22.1.8-warp.1
  - commits: 0
  - files changed: 0
  - additions: 0
  - deletions: 0
  - top directories: (none)
  - representative files:

### v1.16.0
- 标题: v1.16.0
- 类型: 正式版
- 发布时间: 2026-08-03 10:32:53 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.16.0
- GitHub release body:
# Warp v1.16.0

Warp v1.16 adds in-place rebuilding for fixed-capacity NanoVDB volumes, including during CUDA graph capture. This lets fluid simulations update sparse-grid topologies without allocating new volumes. The release also adds grouped HashGrid queries for multi-environment workloads, NumPy-style tile slicing, CPU support for JAX FFI wrappers, experimental support for replaying more operations in CPU graphs and saved `.wrp` graphs, and CUDA profiler range controls.

## New features

### Rebuild sparse NanoVDB volumes in place

Previously, a volume's sparse topology was fixed at allocation time. Simulations whose active grid changed from one step to the next, such as the affine particle-in-cell (APIC) fluid example, had to allocate a new volume. That allocation required host synchronization and could not be replayed inside a CUDA graph. Warp 1.16 adds fixed-capacity, in-place rebuilding so simulations can reuse the same volume and dependent FEM topology buffers across graph replays (#1606).

The excerpt below follows that example's allocation, rebuild, and replay flow. It omits particle initialization, capacity estimation, FEM space construction, and the APIC transfer and solve.

```python
import warp as wp
import warp.fem as fem

# API-shape excerpt. Simulation setup and solver work are omitted.
# particle_q, voxel_size, grid_capacity, and frame_count come from that setup.

grid_status = wp.zeros(1, dtype=wp.uint32, device=particle_q.device)
volume = wp.Volume.allocate_by_voxels(
    voxel_points=particle_q,
    voxel_size=voxel_size,
    device=particle_q.device,
    rebuildable=True,
    **grid_capacity,
    status=grid_status,
)
grid = fem.Nanogrid(volume, rebuildable=True)

# ... build linear_basis_space and strain_space once from grid ...

def simulate(...
- 外链文档摘录:
  - https://nvidia.github.io/warp/v1.16/user_guide/interoperability/jax.html#cuda-block-dimensions-and-tile-kernels
    JAX Interoperability — Warp 1.16.1
    Interoperability with JAX arrays is supported through the following methods.
    Internally these use the DLPack protocol to exchange data in a zero-copy way with JAX:
    It may be preferable to use theDLPackprotocol directly for better performance and control over stream synchronization.
    importwarpaswpimportjaximportjax.numpyasjnpfromwarpimportjax_kernel@wp.kerneldeftriple_kernel(input:wp.array[float],output:wp.array[float]):tid=wp.tid()output[tid]=3.0*input[tid]# create a Jax primitive from a Warp kerneljax_triple=jax_kernel(triple_kernel)# use the Warp kernel in a Jax jitted function@jax.jitdeff():x=jnp.arange(0,64,dtype=jnp.float32)returnjax_triple(x)print(f())
    The same wrapper works on CPU and CUDA without a Warp device argument. Warp
    For example, when JAX exposes both CPU and CUDA devices and Warp includes CUDA
    support, the same jitted function can run on either device:
    importnumpyasnpjax_triple=wp.jax_kernel(triple_kernel)@jax.jitdeff(x):returnjax_triple(x)[0]x=np.arange(64,dtype=np.float32)cpu_result=f(jax.device_put(x,jax.devices("cpu")[0]))cuda_result=f(jax.device_put(x,jax.devices("cuda")[0]))
    importjaximportjax.numpyasjnpimportwarpaswpfromwarpimportjax_kernel@wp.kerneldefadd_kernel(a:wp.array[int],b:wp.array[int],output:wp.array[int]):tid=wp.tid()output[tid]=a[tid]+b[tid]jax_add=jax_kernel(add_kernel)@jax.jitdeff():n=10a=jnp.arange(n,dtype=jnp.int32)b=jnp.ones(n,dtype=jnp.int32)returnjax_add(a,b)print(f())
    importmathimportjaximportjax.numpyasjnpimportwarpaswpfromwarpimportjax_kernel@wp.kerneldefsincos_kernel(angle:wp.array[float],# outputssin_out:wp.array[float],cos_out:wp.array[float]):tid=wp.tid()sin_out[tid]=wp.sin(angle[tid])cos_out[tid]=wp.cos(angle[tid])jax_sincos=jax_kernel(sincos_kernel,num_outputs=2)# specify multiple outputs@jax.jitdeff():a=jnp.linspace(0,2*math.pi,32)returnjax_sincos(a)s,c=f()print(s)print(c)
    Here is a kernel with no inputs that initializes an array of 3x3 matrices with the diagonal values (1, 2, 3).
    @wp.kerneldefdiagonal_kernel(output:wp.array[wp.mat33]):tid=wp.tid()output[tid]=wp.mat33(1.0,0.0,0.0,0.0,2.0,0.0,0.0,0.0,3.0)jax_diagonal=jax_kernel(diagonal_kernel)@jax.jitdeff():# launch dimensions determine the output shapereturnjax_diagonal(launch_dims=4)print(f())
    Scalar input arguments are supported, although there are some limitations. Currently, scalars passed to Warp kernels must be constant or static values in JAX:
    @wp.kerneldefscale_kernel(a:wp.array[float],s:float,# scalar inputoutput:wp.array[float]):tid=wp.tid()output[tid]=a[tid]*sjax_scale=jax_kernel(scale_kernel)@jax.jitdeff():a=jnp.arange(10,dtype=jnp.float32)returnjax_scale(a,2.0)# ok: constant scalar argumentprint(f())
    @jax.jitdeff(a,s):returnjax_scale(a,s)# ERROR: traced scalar argumenta=jnp.arange(10,dtype=jnp.float32)print(f(a,2.0))
    fromfunctoolsimportpartial# make scalar arguments static@partial(jax.jit,static_argnames=["s"])deff(a,s):returnjax_scale(a,s)# ok: static scalar argumenta=jnp.arange(10,dtype=jnp.float32)print(f(a,2.0))
    @wp.kerneldefmatmul_kernel(a:wp.array2d[float],# NxK inputb:wp.array2d[float],# KxM inputc:wp.array2d[float],# NxM output):# launch dimensions should be (N, M)i,j=wp.tid()N=a.shape[0]K=a.shape[1]M=b.shape[1]ifi<Nandj<M:s=wp.float32(0)forkinrange(K):s+=a[i,k]*b[k,j]c[i,j]=s# no need to specify launch dims herejax_matmul=jax_kernel(matmul_kernel)@jax.jitdeff():N1,M1,K1=3,4,2a1=jnp.full((N1,K1),2,dtype=jnp.float32)b1=jnp.full((K1,M1),3,dtype=jnp.float32)# use custom launch dimsresult1=jax_matmul(a1,b1,launch_dims=(N1,M1))N2,M2,K2=4,3,2a2=jnp.full((N2,K2),2,dtype=jnp.float32)b2=jnp.full((K2,M2),3,dtype=jnp.float32)# use custom launch dimsresult2=jax_matmul(a2,b2,launch_dims=(N2,M2))returnresult1,result2r1,r2=f()print(r1)print(r2)
    Arrays of Warp vector and matrix types are supported.
    will have a JAX array shape of (…, 3)
    will have a JAX array shape of (…, 2, 2):
    @wp.kerneldefvecmat_kernel(a:wp.array[float],b:wp.array[wp.vec3],c:wp.array[wp.mat22],# outputsd:wp.array[float],e:wp.array[wp.vec3],f:wp.array[wp.mat22]):...jax_vecmat=jax_kernel(vecmat_kernel,num_outputs=3)@jax.jitdeff():n=10a=jnp.zeros(n,dtype=jnp.float32)# scalar arrayb=jnp.zeros((n,3),dtype=jnp.float32)# vec3 arrayc=jnp.zeros((n,2,2),dtype=jnp.float32)# mat22 arrayd,e,f=jax_vecmat(a,b,c)
    CUDA Block Dimensions and Tile Kernels#
    uses 256 threads per
    block on CUDA. Pass
    when a kernel needs another CUDA execution
    value is fixed when the wrapper is constructed. CPU execution continues to
    This example uses 64 CUDA threads to reduce each of four rows containing 256
    importwarpaswpfromwarpimportjax_kernelimportjaximportjax.numpyasjnp@wp.kerneldefadd_kernel(a:wp.array[float],b:wp.array[float],output:wp.array[float]):tid=wp.tid()output[tid]=a[tid]+b[tid]jax_add=jax_kernel(add_kernel)# batched inputsa=jnp.arange(3*4,dtype=jnp.float32).reshape((3,4))b=jnp.ones(3*4,dtype=jnp.float32).reshape((3,4))(output,)=jax.jit(jax.vmap(jax_add))(a,b)print(output)
    @wp.kerneldefrowsum_kernel(matrix:wp.array2d[fl...
  - https://nvidia.github.io/warp/v1.16/user_guide/runtime.html#cpu-graphs
    Runtime — Warp 1.16.1
    This section describes the Warp Python runtime API, how to manage memory, launch kernels, and high-level functionality
    for dealing with objects such as meshes and volumes. The APIs described in this section are intended to be used at
    thePython Scopeand run inside the CPython interpreter. For a comprehensive list of functions available at
    Kernels are defined via Python functions that are annotated with the
    All arguments of the Python function must be annotated with their respective type.
    The following example shows a simple kernel that adds two arrays together:
    wp.launch(add_kernel,dim=1024,inputs=[a,b],outputs=[c],device="cuda")
    Kernels launched on CUDA devices will be launched in parallel with a fixed block-size.
    In the WarpCompilation Model, kernels are just-in-time compiled into dynamic libraries and PTX using
    C++/CUDA as an intermediate representation.
    Note that these functions only clear Warp’s own cache. The NVIDIA CUDA driver
    Warp allows generating kernels on-the-fly with various customizations, including closure support.
    overheads of CUDA graphs and also allow for the modification of launch
    wp.empty(shape=1024,dtype=wp.vec3,device="cpu")wp.zeros(shape=1024,dtype=float,device="cuda")wp.full(shape=1024,value=10,dtype=int,device="cuda")
    r=np.random.rand(1024)# copy to Warp owned arraya=wp.array(r,dtype=float,device="cpu")# return a Warp array wrapper around the NumPy data (zero-copy)a=wp.array(r,dtype=float,copy=False,device="cpu")# return a Warp copy of the array data on the GPUa=wp.array(r,dtype=float,device="cuda")
    r=np.random.rand((1024,3))# initialize as an array of vec3 objectsa=wp.array(r,dtype=wp.vec3,device="cuda")
    importcupyimportwarpaswpdevice=wp.get_cuda_device()r=cupy.arange(10)# return a Warp array wrapper around the cupy data (zero-copy)a=wp.array(r,device=device)
    , it is important to pass the correct CUDA device to the Warp array constructor.  The
    host_array=wp.array(a,dtype=float,device="cpu")# allocate and copy to GPUdevice_array=host_array.to("cuda")
    Additionally, data can be copied between arrays in different memory spaces using
    The following constructs a 2D array of size 1024 x 16:
    wp.zeros(shape=(1024,16),dtype=float,device="cuda")
    e.g. to pass a 2D array to a kernel, use the
    # returns a float from the 2d arrayvalue=input[i,j]
    # returns an 1d array slice representing a row of the 2d arrayrow=input[i]
    [[ 5.  6.  7.  8.  9.]
    [15. 16. 17. 18. 19.]]
    importwarpaswpimportnumpyasnp@wp.structclassFoo:i:intf:float# allocate a Warp array on the CPUa=wp.zeros(5,dtype=Foo,device="cpu")# view it in NumPy without copyingna=a.numpy()# modify via NumPyna["i"][0]=42na["f"][2]=13.37print(a)
    [(42,  0.  ) ( 0,  0.  ) ( 0, 13.37) ( 0,  0.  ) ( 0,  0.  )]
    importwarpaswpimportnumpyasnpimportmathrng=np.random.default_rng(123)@wp.structclassBoid:vel:wp.vec3fwander_angles:wp.vec2fmass:floatgroup:intnum_boids=3npboids=np.zeros(num_boids,dtype=Boid.numpy_dtype())angles=math.pi-2*math.pi*rng.random(num_boids)npboids["vel"][:,0]=20*np.sin(angles)npboids["vel"][:,2]=20*np.cos(angles)npboids["wander_angles"][:,0]=math.pi*rng.random(num_boids)npboids["wander_angles"][:,1]=2*math.pi*rng.random(num_boids)npboids["mass"][:]=0.5+0.5*rng.random(num_boids)# create Warp array from prepared NumPy arrayboids=wp.array(npboids,dtype=Boid)
    This approach leverages NumPy’s vectorized operations to initialize all array elements efficiently, avoiding Python loops.
    Structured arrays fully support nested structs and Warp vector (and matrix) types:
    importwarpaswpimportnumpyasnp@wp.structclassBar:x:wp.vec3@wp.structclassFoo:i:intf:floatbar:Barna=np.zeros(5,dtype=Foo.numpy_dtype())na["i"][0]=42na["f"][2]=13.37na["bar"]["x"][4]=wp.vec3(1.0)a=wp.array(na,dtype=Foo,device="cuda:0")print(a.numpy())
    [(42,  0.  , ([0., 0., 0.],)) ( 0,  0.  , ([0., 0., 0.],))
    ( 0, 13.37, ([0., 0., 0.],)) ( 0,  0.  , ([0., 0., 0.],))
    ( 0,  0.  , ([1., 1., 1.],))]
    While arrays are typically created at the Python scope and passed to kernels as arguments,
    Warp also supports creating arrays directly inside kernels. This capability is limited to two specific approaches:
    @wp.kerneldefsum_rows_kernel(flat_arr:wp.array[int],out:wp.array[int],):tid=wp.tid()# Reinterpret the flat array as a 2D array of 3x4 elements.arr=wp.array(ptr=flat_arr.ptr,shape=(3,4),dtype=int)# Compute sum of row.sum=int(0)forjinrange(arr.shape[1]):sum+=arr[tid,j]out[tid]=sumflat_arr=wp.array(range(12),dtype=int)row_sums=wp.zeros(3,dtype=int)wp.launch(sum_rows_kernel,dim=3,inputs=(flat_arr,row_sums))print(row_sums.numpy())
    [ 6 22 38]
    Allocating fixed-size arrays: Allocate a new zero-initialized array with a compile-time constant shape
    The following scalar storage types are supported for array structures:
    Brain Floating Point (16-bit)
    bfloat16 and NumPy Interop#
    NumPy does not natively support the bfloat16 format, so Warp stores
    >>>a=wp.array([1.0,2.5,3.14],dtype=wp.bfloat16)>>>a.numpy()array([16256, 16416, 16457], dtype=uint16)>>>print(a)[16256 16416 16457]>>>a.list()[b...
- Compare 摘要: v1.15.0 -> v1.16.0
  - commits: 150
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 15644
  - deletions: 4168
  - top directories: .claude, .codex, .github, .gitignore, .gitlab-ci.yml, .gitlab
  - representative files:
    - warp/_src/builtins.py (modified, +2139/-285)
    - warp/__init__.pyi (modified, +1580/-189)
    - uv.lock (modified, +830/-623)
    - warp/_src/context.py (modified, +925/-178)
    - warp/_src/codegen.py (modified, +859/-242)
    - warp/_src/fem/geometry/nanogrid.py (modified, +845/-113)
    - docs/user_guide/faq.rst (modified, +729/-167)
    - warp/_src/types.py (modified, +752/-89)

### v1.15.0
- 标题: v1.15.0
- 类型: 正式版
- 发布时间: 2026-07-08 06:40:23 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.15.0
- GitHub release body:
# Warp v1.15.0

Warp v1.15 adds opt-in deterministic execution for supported atomic patterns, broader replay for CPU and saved CUDA graphs, CUDA managed-memory allocation, and mipmapped textures. It also extends Warp functions with in-place references and function arguments, adds struct support to tile operations, and lets sparse matrices reserve BSR row capacity.

## New features

### Reproducible atomic execution

Simulation, validation, and regression-test workloads can now trade some performance for reproducible ordering of common atomic updates. `wp.DeterministicMode.RUN_TO_RUN` produces bit-exact repeated results on the same GPU architecture, while `wp.DeterministicMode.GPU_TO_GPU` uses a more conservative path intended to preserve results across GPU architectures (#1443).

> [!NOTE]
> Deterministic mode changes the execution algorithm and uses temporary storage, so its performance impact depends on the atomic pattern and contention. Highly contended accumulations may run faster because deterministic reduction replaces a serialized atomic hotspot with parallel sort-and-reduce work. Sparse accumulations usually slow down because normal atomics have little contention, while deterministic mode still pays for recording and sorting. Counter-based slot allocation also requires counting, scanning, and replaying the kernel to assign stable slots, so it usually slows down. The more conservative `GPU_TO_GPU` mode can also be slower than `RUN_TO_RUN`. Benchmark affected kernels before enabling deterministic mode broadly.

The following kernel compacts even thread IDs into an output array. Since each thread uses the return value from `wp.atomic_add()` as its slot, deterministic mode assigns the same output ordering across repeated launches.

```python
import warp as wp

wp...
- 外链文档摘录:
  - https://nvidia.github.io/warp/v1.15/user_guide/deterministic_execution.html
    Deterministic Execution — Warp 1.15.0
    change can make a later frame hard to compare.
    atomic operation on CUDA.  If many threads execute
    at the same time, CUDA is free to apply those updates in different
    orders.  Floating-point addition is not associative, so different orders can
    deterministic lowering happens when the module is compiled.
    For an existing Warp module, set a module option near the top of the Python
    importwarpaswpwp.set_module_options({"deterministic":wp.DeterministicMode.RUN_TO_RUN})@wp.kerneldefaccumulate(values:wp.array[wp.float32],bins:wp.array[wp.int32],out:wp.array[wp.float32],):tid=wp.tid()wp.atomic_add(out,bins[tid],values[tid])n=4096values=wp.ones(n,dtype=wp.float32,device="cuda")bins=wp.zeros(n,dtype=wp.int32,device="cuda")out=wp.zeros(1,dtype=wp.float32,device="cuda")wp.launch(accumulate,dim=n,inputs=[values,bins],outputs=[out],device="cuda")
    defined in that Python module uses deterministic lowering when it contains a
    before modules are compiled:
    If you only want to experiment with one kernel in an otherwise shared Python
    compiled module, not just to one line of Python.
    in the current Python file should all share the same deterministic setting.
    should have its own compiled module and deterministic setting.
    compiles the kernels and
    helpers in a Python module into one module
    binary.  Deterministic lowering can change generated code for a kernel’s
    reachable helper functions, especially when supported atomics live in
    gives that kernel its own compiled
    @wp.kernel(module="unique",module_options={"deterministic":wp.DeterministicMode.RUN_TO_RUN})defbin_values(values:wp.array[wp.float32],bins:wp.array[wp.int32],out:wp.array[wp.float32],):tid=wp.tid()wp.atomic_add(out,bins[tid],values[tid])
    the value to add, subtract, minimize, or maximize.
    pattern used in CUDA programming.  Internally, Warp uses CUB device-wide
    Values are added in a fixed order.
    Values are negated and added in a fixed order.
    because the final result is already deterministic for the supported operations.
    Pattern 2: Slot Allocation#
    @wp.kernel(module="unique",module_options={"deterministic":wp.DeterministicMode.RUN_TO_RUN})defcompact_positive(values:wp.array[wp.float32],count:wp.array[wp.int32],compacted:wp.array[wp.float32],):tid=wp.tid()v=values[tid]ifv>0.0:slot=wp.atomic_add(count,0,1)compacted[slot]=v
    Run a segmented prefix scan.  This computes the deterministic starting slot
    The prefix scan is the same concept as an exclusive scan in CUDA libraries.
    On CUDA, Warp’s scan utilities are implemented with CUB primitives such asCUB DeviceScan.
    This pattern currently supports:
    wp.atomic_add(counters[world],0,1)
    because their semantics are not prefix-sum slot allocation.
    not supported automatically.  The backward pass would need the exact slot that
    and provide a custom replay function, as shown inExample 2: Custom Replay Function.  If the kernel is only bookkeeping, mark it with
    Deterministic mode also applies to generated CUDA backward kernels launched by
    lane, that gradient accumulation is an atomic add.  With deterministic mode
    sort, and reduce path used for Pattern 1.
    written in Warp code using supported atomic patterns:
    compiled hidden ABI, but forward launches pass inert helper buffers for those
    The unsupported autodiff case is Pattern 2 slot allocation with a consumed
    elements.  Deterministic mode rejects that launch instead.  The supported fix
    launch boundaries, or performance.
    each output element one thread and visit the inputs in a fixed order:
    @wp.kerneldefcount_positive(values:wp.array[wp.float32],counts:wp.array[wp.int32],):tid=wp.tid()counts[tid]=wp.int32(values[tid]>0.0)@wp.kerneldefwrite_positive(values:wp.array[wp.float32],offsets:wp.array[wp.int32],out:wp.array[wp.float32],):tid=wp.tid()ifvalues[tid]>0.0:out[offsets[tid]]=values[tid]counts=wp.empty(n,dtype=wp.int32,device="cuda")offsets=wp.empty(n,dtype=wp.int32,device="cuda")wp.launch(count_positive,dim=n,inputs=[values],outputs=[counts],device="cuda",)wp.utils.array_scan(counts,offsets,inclusive=False)wp.launch(write_positive,dim=n,inputs=[values,offsets],outputs=[compacted],device="cuda",)
    Pattern 2 slot allocation uses the same count-scan-write algorithm in both
    rewrites the supported atomic patterns described above.
    For Pattern 1, Warp allocates temporary scatter buffers.  The default capacity
  - https://nvidia.github.io/warp/v1.15/user_guide/runtime.html#cpu-graphs
    Runtime — Warp 1.15.0
    This section describes the Warp Python runtime API, how to manage memory, launch kernels, and high-level functionality
    for dealing with objects such as meshes and volumes. The APIs described in this section are intended to be used at
    thePython Scopeand run inside the CPython interpreter. For a comprehensive list of functions available at
    Kernels are defined via Python functions that are annotated with the
    All arguments of the Python function must be annotated with their respective type.
    The following example shows a simple kernel that adds two arrays together:
    wp.launch(add_kernel,dim=1024,inputs=[a,b],outputs=[c],device="cuda")
    Kernels launched on CUDA devices will be launched in parallel with a fixed block-size.
    In the WarpCompilation Model, kernels are just-in-time compiled into dynamic libraries and PTX using
    C++/CUDA as an intermediate representation.
    Note that these functions only clear Warp’s own cache. The NVIDIA CUDA driver
    Warp allows generating kernels on-the-fly with various customizations, including closure support.
    overheads of CUDA graphs and also allow for the modification of launch
    wp.empty(shape=1024,dtype=wp.vec3,device="cpu")wp.zeros(shape=1024,dtype=float,device="cuda")wp.full(shape=1024,value=10,dtype=int,device="cuda")
    r=np.random.rand(1024)# copy to Warp owned arraya=wp.array(r,dtype=float,device="cpu")# return a Warp array wrapper around the NumPy data (zero-copy)a=wp.array(r,dtype=float,copy=False,device="cpu")# return a Warp copy of the array data on the GPUa=wp.array(r,dtype=float,device="cuda")
    r=np.random.rand((1024,3))# initialize as an array of vec3 objectsa=wp.array(r,dtype=wp.vec3,device="cuda")
    importcupyimportwarpaswpdevice=wp.get_cuda_device()r=cupy.arange(10)# return a Warp array wrapper around the cupy data (zero-copy)a=wp.array(r,device=device)
    , it is important to pass the correct CUDA device to the Warp array constructor.  The
    host_array=wp.array(a,dtype=float,device="cpu")# allocate and copy to GPUdevice_array=host_array.to("cuda")
    Additionally, data can be copied between arrays in different memory spaces using
    The following constructs a 2D array of size 1024 x 16:
    wp.zeros(shape=(1024,16),dtype=float,device="cuda")
    e.g. to pass a 2D array to a kernel, use the
    # returns a float from the 2d arrayvalue=input[i,j]
    # returns an 1d array slice representing a row of the 2d arrayrow=input[i]
    [[ 5.  6.  7.  8.  9.]
    [15. 16. 17. 18. 19.]]
    importwarpaswpimportnumpyasnp@wp.structclassFoo:i:intf:float# allocate a Warp array on the CPUa=wp.zeros(5,dtype=Foo,device="cpu")# view it in NumPy without copyingna=a.numpy()# modify via NumPyna["i"][0]=42na["f"][2]=13.37print(a)
    [(42,  0.  ) ( 0,  0.  ) ( 0, 13.37) ( 0,  0.  ) ( 0,  0.  )]
    importwarpaswpimportnumpyasnpimportmathrng=np.random.default_rng(123)@wp.structclassBoid:vel:wp.vec3fwander_angles:wp.vec2fmass:floatgroup:intnum_boids=3npboids=np.zeros(num_boids,dtype=Boid.numpy_dtype())angles=math.pi-2*math.pi*rng.random(num_boids)npboids["vel"][:,0]=20*np.sin(angles)npboids["vel"][:,2]=20*np.cos(angles)npboids["wander_angles"][:,0]=math.pi*rng.random(num_boids)npboids["wander_angles"][:,1]=2*math.pi*rng.random(num_boids)npboids["mass"][:]=0.5+0.5*rng.random(num_boids)# create Warp array from prepared NumPy arrayboids=wp.array(npboids,dtype=Boid)
    This approach leverages NumPy’s vectorized operations to initialize all array elements efficiently, avoiding Python loops.
    Structured arrays fully support nested structs and Warp vector (and matrix) types:
    importwarpaswpimportnumpyasnp@wp.structclassBar:x:wp.vec3@wp.structclassFoo:i:intf:floatbar:Barna=np.zeros(5,dtype=Foo.numpy_dtype())na["i"][0]=42na["f"][2]=13.37na["bar"]["x"][4]=wp.vec3(1.0)a=wp.array(na,dtype=Foo,device="cuda:0")print(a.numpy())
    [(42,  0.  , ([0., 0., 0.],)) ( 0,  0.  , ([0., 0., 0.],))
    ( 0, 13.37, ([0., 0., 0.],)) ( 0,  0.  , ([0., 0., 0.],))
    ( 0,  0.  , ([1., 1., 1.],))]
    While arrays are typically created at the Python scope and passed to kernels as arguments,
    Warp also supports creating arrays directly inside kernels. This capability is limited to two specific approaches:
    @wp.kerneldefsum_rows_kernel(flat_arr:wp.array[int],out:wp.array[int],):tid=wp.tid()# Reinterpret the flat array as a 2D array of 3x4 elements.arr=wp.array(ptr=flat_arr.ptr,shape=(3,4),dtype=int)# Compute sum of row.sum=int(0)forjinrange(arr.shape[1]):sum+=arr[tid,j]out[tid]=sumflat_arr=wp.array(range(12),dtype=int)row_sums=wp.zeros(3,dtype=int)wp.launch(sum_rows_kernel,dim=3,inputs=(flat_arr,row_sums))print(row_sums.numpy())
    [ 6 22 38]
    Allocating fixed-size arrays: Allocate a new zero-initialized array with a compile-time constant shape
    The following scalar storage types are supported for array structures:
    Brain Floating Point (16-bit)
    bfloat16 and NumPy Interop#
    NumPy does not natively support the bfloat16 format, so Warp stores
    >>>a=wp.array([1.0,2.5,3.14],dtype=wp.bfloat16)>>>a.numpy()array([16256, 16416, 16457], dtype=uint16)>>>print(a)[16256 16416 16457]>>>a.list()[b...
- Compare 摘要: v1.14.0 -> v1.15.0
  - commits: 139
  - files changed: 289
  - additions: 11180
  - deletions: 4857
  - top directories: .claude, .codex, .github, .gitlab-ci.yml, .gitlab, .pre-commit-config.yaml
  - representative files:
    - docs/user_guide/deterministic_execution.rst (added, +826/-0)
    - notebooks/core_01_basics.ipynb (removed, +0/-797)
    - design/hardware-coherent-memory-access.md (modified, +618/-126)
    - uv.lock (modified, +426/-317)
    - warp/_src/builtins.py (modified, +470/-88)
    - notebooks/core_04_meshes.ipynb (removed, +0/-554)
    - .claude/skills/release-audit/scripts/diff_public_api.py (added, +539/-0)
    - .codex/skills/release-audit/scripts/diff_public_api.py (added, +539/-0)

### v1.14.0
- 标题: v1.14.0
- 类型: 正式版
- 发布时间: 2026-06-01 23:29:00 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.14.0
- GitHub release body:
# Warp v1.14.0

Warp v1.14 expands serialized CPU capture support: captured graphs can now include backward launches, tiled kernels, richer launch arguments, and `.wrp` files with arrays nested inside structs or `wp.indexedarray` arguments. This release also adds multi-environment FEM support for batched simulations, reusable and batched linear solvers, pluggable logging, portable tile FFT and solver fallbacks, stable JAX integration APIs, and relaxed CPU/GPU array access for Heterogeneous Memory Management (HMM) and Address Translation Services (ATS) systems.

## New features

### API Capture expands to cover more workflows

Building on the initial API Capture serialization support in [Warp v1.13](https://github.com/NVIDIA/warp/releases/tag/v1.13.0), Warp v1.14 primarily broadens the set of CPU graph patterns that can be saved and replayed. CPU captures can now include forward execution and reverse-mode passes from `wp.Tape().backward()`, `wp.launch_tiled()` kernels, and scalar parameters of any size (#1431). The shared `.wrp` serialization format also now supports `@wp.struct` arguments that contain arrays and `wp.indexedarray` arguments that carry data, gradient, and index buffers.

> [!IMPORTANT]
> **Upgrade impact for APIC users:**
>
> - Recapture `.wrp` files saved by Warp v1.13. Warp v1.14 writes APIC format version 10 and rejects the previous format.
> - Update native C/C++ APIC handle declarations to explicit pointers such as `APICState*` and `APICGraph*`. Ownership and destroy calls are unchanged. See the [APIC migration diff](#rn-v114-apic-migration).

Saved APIC graphs can still be consumed from standalone C++ through the C API declared in `warp/native/apic.h`. Native replay behavior is unchanged apart from the explicit pointer spelling for APIC handles....
- 外链文档摘录:
  - https://github.com/NVIDIA/warp/releases/tag/v1.13.0
    Release v1.13.0 · NVIDIA/warp · GitHub
    github-actionsreleased this04 May 04:52
    Warp v1.13 introduces experimental graph capture serialization with CPU replay, letting captured simulations roundtrip through a portable
    file and load from standalone C++ on either GPU or CPU. It also adds an experimental cuBQL BVH backend for
    scalar type, a pluggable CUDA allocator interface with built-in RAPIDS Memory Manager (RMM) integration, scoped memory tracking with C++-layer call-site attribution, and a batch of new tile primitives (
    This is an experimental feature. The API may change without a formal deprecation cycle.
    Warp v1.13 introduces a portable serialized-graph format. Operations recorded during
    and replayed from either Python or standalone C++ via
    , enabling cross-process and cross-language graph reuse (#1349). CPU graph capture is also new in this release: the same
    , and the underlying APIC operation log is what gets serialized. A new
    importwarpaswpwithwp.ScopedDevice("cpu"):a=wp.zeros(64,dtype=float)b=wp.zeros(64,dtype=float)wp.capture_begin(apic=True)wp.copy(b,a)graph=wp.capture_end()wp.capture_save(graph,"demo",inputs={"a":a},outputs={"b":b})# Later (in the same process or a fresh one): replay from disk.withwp.ScopedDevice("cpu"):loaded=wp.capture_load("demo")loaded.set_param("a",wp.array([1.0]*64,dtype=float))wp.capture_launch(loaded)
    Loading and replaying from standalone C++ (CPU device shown). The full example also walks the
    APICGraph graph = wp_apic_load_graph(nullptr,"demo.wrp",1);//1 = CPU device//(Walk demo_modules/, load each .o, and register kernels. See linked example.)wp_apic_set_param(graph,"a", a_buffer, a_size);wp_apic_cpu_replay_graph(graph);//For CUDA: cudaGraphLaunch(wp_apic_get_cuda_graph_exec(graph), stream)wp_apic_get_param(graph,"b", b_buffer, b_size);wp_apic_destroy_graph(graph);
    warp/examples/cpp/02_apic_visualization
    warp/examples/cpp/03_apic_visualization_cpu
    <hash>.cubin / .meta  # one per CUDA kernel module, arch-pinned
    registers named bindings so the consumer side can swap in fresh inputs and read outputs by name without touching the graph topology.
    support replay on both CPU and CUDA. Loaded graphs expose
    for each registered binding, plus
    remaplet kernels accept mesh handles whose underlying objects are reconstructed on load. APIC walks
    API Capture is experimental, and we plan to keep adding capabilities and closing gaps over future releases (tracker:#1388). For now, regenerate
    artifacts when upgrading Warp. The current operation set, handle types, and platform constraints are documented in theGraphs section of the user guide.
    to build its acceleration structure withcuBQL, an Apache 2.0-licensed header-only CUDA library for fast BVH construction and traversal (#1286). For ray-heavy workloads on dense static meshes, where the existing SAH builder's exhaustive construction dominates setup time and where ray traversal sits on the simulation hot path, cuBQL typically delivers faster ray queries alongside consistently lower build times than the SAH, median, and LBVH builders. As one specific data point, a Warp-based renderer benchmark on an RTX 4090 (Franka Emika Panda visual mesh, 8192 parallel worlds) saw simulation time drop from 1.41 s to 0.98 s after switching the constructor with no other changes. Speedups depend heavily on mesh size, query mix, and how much of the frame the mesh queries occupy, so benchmark on your own scene before relying on a particular win.
    through cuBQL's traversal kernels. Extending it to point queries, AABB queries, grouped queries, and winding-number support is future work. Today, passing
    importwarpaswpmesh=wp.Mesh(points=points,# wp.array of wp.vec3indices=tri_indices,# wp.array of wp.int32, shape (num_tris * 3,)bvh_constructor="cubql",
    Pluggable CUDA allocator and RMM integration
    CUDA device-memory allocations can now be routed through any object implementing the
    delegates to RAPIDS Memory Manager so Warp can share a memory pool with PyTorch, CuPy, or any other RMM-aware framework, eliminating duplicate caching on GPUs that train and simulate in the same process.
    importrmmimportwarpaswprmm.reinitialize(pool_allocator=True,initial_pool_size=2**30)wp.set_cuda_allocator(wp.utils.AllocatorRmm())a=wp.zeros(1024,dtype=wp.float32,device="cuda:0")# served from the RMM pool
    flag enable allocation tracking with call-site attribution and per-category reports across GPU, host, and pinned-host memory (#1269). Tracking is implemented in the C++ native layer by intercepting all
    calls, so internal allocations from BVH, hash-grid, mesh, volume, and sparse subsystems show up alongside Python-originated arrays, labeled with their subsystem (e.g.
    importwarpaswp@wp.kerneldeffill(x:wp.array[float]):i=wp.tid()x[i]=float(i)withwp.ScopedMemoryTracker("training step"):a=wp.zeros(1_000_000,dtype=wp.float32,device="cuda:0")b=wp.zeros(2_000_000,dtype=wp.float32,device="cuda:0")wp.launch(fill,dim=a.size,inputs=[a])wp.launch(fill,dim=b.size,inputs=[b])
    cuda:0           2 (11.44...
  - https://clang.llvm.org/docs/AddressSanitizer.html
    - Clang Compiler Userâs Manual
    - C++ Type Aware Allocators
    - 1. Available Checkers
    - 2. User Docs
    - 2.1. Command Line Usage: scan-build and CodeChecker
    - 2.2. Configuring the Analyzer
    - 2.3. Running the analyzer within Xcode
    - 2.4. Filing Bugs and Feature Requests
    - 2.5. Cross Translation Unit (CTU) Analysis
    - 2.6. Taint Analysis Configuration
    - 2.7. Source Annotations
    - 2.8. FAQ and How to Deal with Common False Positives
    - 3. Developer Docs
    - 3.1. Debug Checks
    - 3.2. Inlining
    - 3.3. Initializer List
    - 3.4. Nullability Checks
    - 3.5. Region Store
    - 3.6. Performance Investigation
    - 3.7. Analysis Statistics
    - C++ Safe Buffers
    - 1. Source Edit Generation
    - 2. Summary Extraction
    - 1. Force-Linker Headers
    - 2. How to Extend the Framework
    - 3. Summary Extraction Internals
    - AddressSanitizer
    - Hardware-assisted AddressSanitizer
    - 1.
    - 2. Adoption Guide for
    - 3. Implementation plans for
    - Return Address Authentication Hardening
    - Standard C++ Modules
    - OpenCL Support
    - OpenMP Support
    - SYCL Compiler and Runtime architecture design
    - HIP Support
    - HLSL Support
    - API Notes: Annotations Without Modifying Headers
    - Debugging C++ Coroutines
    - AMDGPU Support
    - RISC-V Support
    - 1. ClangIR ABI Lowering Design Document
    - 2. ClangIR Cleanup and Exception Handling Design
    - 3. ClangIR Code Duplication Roadmap
    - 4. ClangIR Emit Points
    - 5. ClangIR Points-to Analysis
    - clang - the Clang C, C++, and Objective-C compiler
- Compare 摘要: v1.13.0 -> v1.14.0
  - commits: 137
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 14473
  - deletions: 3402
  - top directories: .claude, .codex, .github, .gitignore, .gitlab-ci.yml, .gitlab
  - representative files:
    - design/hardware-coherent-memory-access.md (added, +1076/-0)
    - notebooks/core_01_basics.ipynb (removed, +0/-797)
    - .claude/skills/release-notes/references/style-rules.md (added, +663/-0)
    - .codex/skills/release-notes/references/style-rules.md (added, +663/-0)
    - docs/user_guide/runtime.rst (modified, +540/-57)
    - .claude/skills/release-notes/scripts/list_contributors.py (added, +596/-0)
    - .codex/skills/release-notes/scripts/list_contributors.py (added, +596/-0)
    - notebooks/core_04_meshes.ipynb (removed, +0/-554)

### v1.13.0
- 标题: v1.13.0
- 类型: 正式版
- 发布时间: 2026-05-04 12:52:26 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.13.0
- GitHub release body:
# Warp v1.13.0

Warp v1.13 introduces experimental graph capture serialization with CPU replay, letting captured simulations roundtrip through a portable `.wrp` file and load from standalone C++ on either GPU or CPU. It also adds an experimental cuBQL BVH backend for `wp.Mesh` that accelerates ray-heavy mesh queries, the `wp.bfloat16` scalar type, a pluggable CUDA allocator interface with built-in RAPIDS Memory Manager (RMM) integration, scoped memory tracking with C++-layer call-site attribution, and a batch of new tile primitives (`tile_dot`, `tile_axpy`, `tile_stack`, scatter helpers).

## New features

### Graph capture serialization and CPU replay

> [!IMPORTANT]
> This is an experimental feature. The API may change without a formal deprecation cycle.

Warp v1.13 introduces a portable serialized-graph format. Operations recorded during `wp.capture_begin(apic=True)` / `wp.capture_end()` can be saved to a `.wrp` file with `wp.capture_save()` and replayed from either Python or standalone C++ via `wp.capture_load()`, enabling cross-process and cross-language graph reuse (#1349). CPU graph capture is also new in this release: the same `wp.Graph` object now replays on CPU through `wp.capture_launch()`, and the underlying APIC operation log is what gets serialized. A new `wp.handle` (a `uint64` alias) carries `wp.Mesh` handles across save and load so kernels can keep referencing meshes after deserialization.

```python
import warp as wp

with wp.ScopedDevice("cpu"):
    a = wp.zeros(64, dtype=float)
    b = wp.zeros(64, dtype=float)

    wp.capture_begin(apic=True)
    wp.copy(b, a)
    graph = wp.capture_end()

    wp.capture_save(graph, "demo", inputs={"a": a}, outputs={"b": b})

# Later (in the same process or a fresh one): replay from disk.
with wp.ScopedDevice("cp...
- Compare 摘要: v1.12.1 -> v1.13.0
  - commits: 349
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 6156
  - deletions: 27007
  - top directories: .coderabbit.yml, .gitattributes, .github, .gitignore, .gitlab-ci.yml, .gitlab
  - representative files:
    - exts/omni.warp/data/scenes/prim_flocking.usda (removed, +0/-14512)
    - exts/omni.warp.core/docs/CHANGELOG.md (removed, +0/-2129)
    - docs/user_guide/interoperability.rst (modified, +106/-1831)
    - docs/user_guide/interoperability_pytorch.rst (added, +881/-0)
    - docs/user_guide/interoperability_jax.rst (added, +834/-0)
    - docs/user_guide/tiles.rst (modified, +680/-14)
    - docs/user_guide/runtime.rst (modified, +578/-87)
    - exts/omni.warp/data/scenes/wave_deformation.usda (removed, +0/-615)

### v1.12.1
- 标题: v1.12.1
- 类型: 正式版
- 发布时间: 2026-04-06 14:17:55 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.12.1
- GitHub release body:
# Warp v1.12.1

Warp v1.12.1 is a bugfix release following v1.12.0. For a complete list of changes, see the [changelog](https://github.com/NVIDIA/warp/blob/v1.12.1/CHANGELOG.md).

## Highlights

- **Tile Correctness**: Fixed several tile kernel issues, including kernel dispatch using incorrect `block_dim` across devices (#1254), `wp.tile_matmul()` and `wp.tile_fft()` ignoring module-level `enable_backward` (#1320), and `@wp.func` with tile parameters failing to compile with shared-memory tiles (#1313). Tile parameters in `@wp.func` are now passed by reference for both register and shared storage, matching Python's semantics for mutable objects.

- **Silent Correctness Bugs**: Fixed compile-time constants silently losing precision when passed to 64-bit scalar constructors like `wp.float64()` (#485), `wp.HashGrid` neighbor queries missing results for negative coordinates (#1256), and augmented assignments with subscript or attribute targets (e.g., `s.field += expr`, `arr[i] *= expr`) double-evaluating the target expression (#1233).

- **Type System and Tooling**: Fixed struct field assignments converting Warp scalar types to plain Python types (#1288), `wp.array[dtype]` not being recognized by mypy (#1278), and array annotation `repr()` displaying raw internal class paths (#1341).

- **Kit Extensions Removed**: The Omniverse Kit extensions have been removed from this repository (#1296).

- **New Examples**: Added a differentiable 2-D Navier-Stokes optimization example and three `warp.fem` examples for Taylor-Green vortex, Kelvin-Helmholtz instability, and shallow water equations.

## Announcements

### Upcoming removals

The following deprecations will be finalized in **Warp 1.13.0**:

- **Python 3.9 support will be removed.** Python 3.10 becomes the minimum supported...
- 外链文档摘录:
  - https://github.com/NVIDIA/warp/blob/v1.12.1/CHANGELOG.md
    warp/CHANGELOG.md at v1.12.1 · NVIDIA/warp · GitHub
    2390 lines (2048 loc) · 155 KB
    - Remove the Kit extensions from this repository (GH-1296).
    - Fix silent precision loss in compile-time constants passed to 64-bit scalar type constructors
    - Fix
    - Fix augmented assignments double-evaluating sub-expressions for subscript and attribute targets
    with tile parameters failing to compile when called with shared-memory tiles
    - Fix kernel dispatch using incorrect
    exceeds the tile element count (GH-1133).
    - Fix a potential crash when multiple processes compile CUDA kernels concurrently with a shared kernel cache
    for Warp builds using CUDA Toolkit 12.8/12.9 (GH-1284).
    and other complex type annotations (GH-1300).
    - Fix struct field assignment converting Warp scalar types (e.g.,
    to plain Python types, causing subsequent reads to return
    - Fix element assignment for boolean vectors (e.g.,
    - Fix array annotation
    - Add differentiable 2-D Navier-Stokes example (
    for optimal initial perturbation, complementing the solver in
    - Add
    - Fix internal module path
    - Fix spectral Poisson solver in 2-D Navier-Stokes examples using incorrect modified wavenumbers
    - Experimental: Add
    for hardware-accelerated texture sampling on CUDA devices,
    Includes CUDA interop APIs for array↔texture copies and surface handle access
    while keeping libmathdx available for Cholesky/FFT (GH-1228).
    - Add subscript-style type hints for array and tile types (e.g.,
    - Add support for
    for element-wise and broadcast multiplication (GH-1006).
    for element-wise and broadcast division (GH-1009).
    - Add differentiability support for
    - Add optional
    to ensure FFI calls are always executed by JAX (GH-1240).
    including software versions, CUDA info, build flags, and devices (GH-1221).
    to query CUDA versions
    ) suffixes to the
    for CUDA devices (GH-1243).
    - Add quaternion and spatial transformation helpers (
    ) on GPU. Only floating-point types are supported;
    falls back to exact arithmetic on CPU (GH-1199).
    - Add public API for marching cubes lookup tables as class attributes on
    for advanced use cases like sparse volume extraction (GH-1151).
    to the public API for graph coloring (GH-1145).
    : Add B-spline shape functions with
    (3D), supporting degrees 1-3. Use via
    skipping CUDA toolkit detection and
    - Remove deprecated support for constructing matrices from vectors via
    at the Python and kernel scopes
    : Remove the deprecated
- Compare 摘要: v1.12.0 -> v1.12.1
  - commits: 90
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 908
  - deletions: 32532
  - top directories: .github, .gitignore, .gitlab-ci.yml, .gitlab, .greptile, .nspect-allowlist.toml
  - representative files:
    - exts/omni.warp/data/scenes/prim_flocking.usda (removed, +0/-14512)
    - exts/omni.warp.core/docs/CHANGELOG.md (removed, +0/-2129)
    - exts/omni.warp/omni/warp/nodes/_impl/kernel.py (removed, +0/-787)
    - exts/omni.warp/data/scenes/wave_deformation.usda (removed, +0/-615)
    - exts/omni.warp/omni/warp/nodes/_impl/OgnSamplePrimFlocking.py (removed, +0/-560)
    - exts/omni.warp/data/scenes/ocean.usda (removed, +0/-518)
    - exts/omni.warp/omni/warp/nodes/tests/test_api_from_omni_graph.py (removed, +0/-444)
    - exts/omni.warp/omni/warp/nodes/_impl/OgnWaveSolve.py (removed, +0/-415)

### v1.12.0
- 标题: v1.12.0
- 类型: 正式版
- 发布时间: 2026-03-07 04:21:37 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.12.0
- GitHub release body:
# Warp v1.12.0

Warp v1.12 adds experimental hardware-accelerated texture sampling on CUDA GPUs, extends tile programming with element-wise arithmetic operators and differentiable FFT, and broadens JAX interoperability with `jax.vmap` support. This release also introduces subscript-style type hints for better IDE integration, new quaternion and approximate-math builtins, B-spline shape functions in `warp.fem`, and a collection of utility and diagnostics APIs.

## New features

### Hardware-accelerated textures

> **Experimental.** This API may change without a formal deprecation cycle.

Warp v1.12 introduces `wp.Texture1D`, `wp.Texture2D`, and `wp.Texture3D` classes that leverage CUDA texture memory for hardware-accelerated interpolation directly inside Warp kernels. On GPU, texture reads are routed through dedicated texture units that perform filtered lookups in a single instruction, making them ideal for rendering, volume sampling, signed-distance-field queries, and simulation lookup tables. On CPU, a software fallback provides identical semantics so the same kernel code runs on both devices.

```python
import warp as wp
import numpy as np

wp.init()

# 64x64 single-channel height map
data = np.random.rand(64, 64).astype(np.float32)

# Create a 2D texture with bilinear filtering
tex = wp.Texture2D(data, filter_mode=wp.Texture.FILTER_LINEAR)

@wp.kernel
def sample_texture(tex: wp.Texture2D, coords: wp.array[wp.vec2f], out: wp.array[float]):
    i = wp.tid()
    # Coordinates are in [0, 1]; bilinear interpolation is automatic
    out[i] = wp.texture_sample(tex, coords[i], dtype=float)

coords = wp.array(np.random.rand(1024, 2).astype(np.float32), dtype=wp.vec2f)
result = wp.zeros(1024, dtype=float)
wp.launch(sample_texture, dim=1024, inputs=[tex, coords, result])

pr...
- 外链文档摘录:
  - https://github.com/NVIDIA/warp/blob/v1.12.0/CHANGELOG.md
    warp/CHANGELOG.md at v1.12.0 · NVIDIA/warp · GitHub
    2324 lines (1991 loc) · 150 KB
    - Experimental: Add
    for hardware-accelerated texture sampling on CUDA devices,
    Includes CUDA interop APIs for array↔texture copies and surface handle access
    - Add
    while keeping libmathdx available for Cholesky/FFT (GH-1228).
    - Add subscript-style type hints for array and tile types (e.g.,
    - Add support for
    for element-wise and broadcast multiplication (GH-1006).
    for element-wise and broadcast division (GH-1009).
    - Add differentiability support for
    - Add optional
    to ensure FFI calls are always executed by JAX (GH-1240).
    including software versions, CUDA info, build flags, and devices (GH-1221).
    to query CUDA versions
    ) suffixes to the
    for CUDA devices (GH-1243).
    - Add quaternion and spatial transformation helpers (
    ) on GPU. Only floating-point types are supported;
    falls back to exact arithmetic on CPU (GH-1199).
    - Add public API for marching cubes lookup tables as class attributes on
    for advanced use cases like sparse volume extraction (GH-1151).
    to the public API for graph coloring (GH-1145).
    : Add B-spline shape functions with
    (3D), supporting degrees 1-3. Use via
    skipping CUDA toolkit detection and
    - Remove deprecated support for constructing matrices from vectors via
    at the Python and kernel scopes
    : Remove the deprecated
    - Deprecate Python 3.9 support. A
    when using Python 3.9. Support will be removed in Warp 1.13.
    - Deprecate the implicit conversion of scalar values to composite types (vectors, matrices, etc.)
    : Add deprecation warnings for the
    (scheduled for removal in 1.14).
    - Breaking: Return Warp scalar types (
    ) continue to return Python
    - Allow NVRTC compilation without a CUDA driver, enabling
    particularly when source arrays fit within L2 cache (GH-1239).
    by passing a tuple of 2D arrays
    - Change
    - Fix kernel code generation silently ignoring invalid namespace paths
    - Fix
    support for assigning register tiles (e.g.,
    and fix reverse-mode gradients for overwritten destinations (GH-1232).
    causing wrong kernel execution (GH-1211).
    - Fix generic kernels incorrectly reusing a cached module
    - Fix crashes on Linux caused by C++ standard library symbols leaking from the Warp shared library,
- Compare 摘要: v1.11.1 -> v1.12.0
  - commits: 440
  - files changed: 300+ returned files (GitHub compare API file list cap)
  - additions: 18294
  - deletions: 16115
  - top directories: .coderabbit.yml, .github, .gitignore, .gitlab-ci.yml, .gitlab, .pre-commit-config.yaml
  - representative files:
    - docs/modules/functions.rst (removed, +0/-7928)
    - warp/__init__.pyi (modified, +2501/-1788)
    - warp/_src/builtins.py (modified, +2734/-1397)
    - exts/omni.warp/docs/CHANGELOG.md (modified, +3/-1902)
    - warp/_src/context.py (modified, +1516/-266)
    - uv.lock (modified, +1141/-497)
    - .gitlab-ci.yml (modified, +1031/-0)
    - docs/generate_reference.py (added, +755/-0)

### v1.11.1
- 标题: v1.11.1
- 类型: 正式版
- 发布时间: 2026-02-04 05:20:35 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.11.1
- GitHub release body:
# Warp v1.11.1

Warp v1.11.1 is a bugfix release following v1.11.0. For a complete list of changes, see the [changelog](https://github.com/NVIDIA/warp/blob/v1.11.1/CHANGELOG.md).

## Highlights

This is primarily a bugfix release with no major new features. Key fixes include:

- **Tile Operations**: Fixed `wp.tile_matmul()` sometimes producing NaN results when using the `c = wp.tile_matmul(a, b)` form due to reading uninitialized output memory (#1180). Also fixed tile multiplication with scalar constants when one operand is a vector or matrix type (#1175), and enabled scalar, vector, and matrix arguments in `wp.tile_map()` (#1136).

- **Code Generation**: Fixed `wp.static()` incorrectly resolving loop variables to same-named global Python variables when used for static loop unrolling in kernels (e.g., `wp.static(i)` inside `for i in range(n)` would use a global `i` if one existed, instead of the loop iteration value) (#1139). Also fixed a segfault in conditional expressions (ternary `if`/`else`) when one branch accesses an array element and the other branch is taken.

- **CUDA Graphs**: Fixed CUDA graphs with multiple temporary allocations using more memory than necessary. Previously, memory freed during graph capture wasn't properly sequenced for reuse by later allocations, causing memory to accumulate (e.g., three sequential 1GB allocations would consume 3GB instead of reusing the same 1GB).

- **Developer Experience**: Fixed `@wp.func` decorated functions showing generic `_Wrapped` types in Pyright/Pylance instead of their actual signatures on Python 3.10+. Also fixed multiple issues with IDE autocomplete stubs that caused type checker errors in mypy and Pyright, including incorrect `@overload` usage, shadowed `bool` type references, and missing `Literal[]` syntax...
- 外链文档摘录:
  - https://github.com/NVIDIA/warp/blob/v1.11.1/CHANGELOG.md
    warp/CHANGELOG.md at v1.11.1 · NVIDIA/warp · GitHub
    2175 lines (1855 loc) · 140 KB
    - Fix
    - Fix tile * constant multiplication when one operand is a vector or matrix type (GH-1175).
    - Fix CPU kernel assertions in debug mode not aborting the program.
    incorrectly capturing global Python variables instead of loop variables when used inside for-loops
    - Fix excessive memory usage in CUDA graphs with multiple allocations/deallocations
    - Fix a segfault in conditional expressions (ternary
    and the other branch is taken (GH-1094).
    support for kernels involving arrays with data types
    other than single-precision floats (GH-1113).
    - Raise a clear error when a kernel has a return type annotation (GH-1109).
    signatures on Python 3.10+ (GH-1163).
    - Fix IDE autocomplete stubs to show all valid signatures for functions that have both Python API
    definitions where appropriate (GH-1156).
    - Fix JAX FFI deadlock when using cached graphs across multiple GPUs
    - Fix inverted
    retain stale values instead of being set to zero (GH-1170).
    - Add
    - Add a Random Number Generation section to the runtime documentation, describing seed management strategies
    to avoid correlated random number sequences (GH-1043).
    - Add missing docstrings across the API Reference and Language Reference documentation, including built-in
    - Add group-aware construction and queries for
    to support multi-environment workloads,
    - Add tiled query functions for cooperative thread-block parallel queries in tiled kernels on CUDA devices.
    ) are also available (GH-1005).
    for ray any-hit queries with group-aware support
    - Add a
    ray–triangle intersection counting (GH-938).
    - Add in-place variants of tile linear algebra functions to reduce shared memory usage in kernels:
    - Add support for
    to support generating tiles of random numbers
    decorator to specify CUDA
    or a tuple of 1-2 integers for
    - Add type introspection functions to query Warp types (e.g.,
    - Add support for the unpack operator (
    and 1D array slices into individual arguments, enabling syntax like
    kernel compile time and runtime performance. Can be configured globally or per-module. Currently only affects
    kernels compiled for GPU devices (GH-1084).
    - Add support for parallel module compilation and loading via
    - Add support forprecompiled headersin CUDA compilation,
    - Add staged graph capture modes (
    re-capturing graphs when input/output buffer addresses change between calls
    - Drop support for Python 3.8. Python 3.9 is now the minimum supported version
    - Remove
    (deprecated since 1.8.1).
    - Deprecate accepting integer inputs in
    accept floating-point arguments in a future release (GH-847).
- Compare 摘要: v1.11.0 -> v1.11.1
  - commits: 79
  - files changed: 168
  - additions: 10057
  - deletions: 7616
  - top directories: .github, .gitlab-ci.yml, .gitlab, .pre-commit-config.yaml, AGENTS.md, CHANGELOG.md
  - representative files:
    - warp/__init__.pyi (modified, +1788/-1686)
    - warp/_src/builtins.py (modified, +1967/-1289)
    - exts/omni.warp/docs/CHANGELOG.md (modified, +3/-2014)
    - warp/_src/types.py (modified, +433/-269)
    - warp/_src/context.py (modified, +486/-90)
    - warp/native/tile.h (modified, +306/-231)
    - .gitlab-ci.yml (modified, +127/-204)
    - warp/examples/optim/example_particle_repulsion.py (added, +327/-0)

### v1.11.0
- 标题: v1.11.0
- 类型: 正式版
- 发布时间: 2026-01-02 21:26:06 CST
- 链接: https://github.com/NVIDIA/warp/releases/tag/v1.11.0
- GitHub release body:
# Warp v1.11.0

Warp v1.11 introduces group-aware spatial queries for multi-world workloads, provides new options for managing JIT compilation overhead, and expands differentiation capabilities with `wp.grad()`. This release also includes expanded tile operations, the unpack operator in kernels, C++ integration examples, and a major API cleanup clarifying public versus internal interfaces.

## New features

### Group-aware spatial queries

Warp v1.11 introduces group-aware construction and queries for `wp.Bvh` and `wp.Mesh` data structures, enabling efficient spatial queries across multiple independent environments. This feature allows you to build a single acceleration structure containing geometry from multiple worlds or scenes, then query each world independently without traversing primitives from other worlds.

When constructing a BVH or Mesh, assign each primitive to a group using the `groups` parameter. Warp builds isolated sub-trees for each group within a unified structure:

```python
# Build a BVH in Python containing multiple worlds
lowers = wp.array(...)  # Shape bounds for all worlds
uppers = wp.array(...)
world_ids = wp.array([0, 0, 1, 1, 2, 2, ...], dtype=int)

bvh = wp.Bvh(lowers, uppers, groups=world_ids)

@wp.kernel
def raycast_world(
    bvh_id: wp.uint64,
    world_id: int,
    ray_origin: wp.vec3,
    ray_dir: wp.vec3
):
    # Get the root node for this world's sub-tree
    root = wp.bvh_get_group_root(bvh_id, world_id)

    # Query only intersects geometry from this world
    query = wp.bvh_query_ray(bvh_id, ray_origin, ray_dir, root)

    # Process hits
    shape_idx = int(0)
    while wp.bvh_query_next(query, shape_idx):
        # Handle intersection with shape_idx
        pass

# Launch kernel to query world 2
wp.launch(raycast_world, dim=1, i...
- 外链文档摘录:
  - https://docs.nvidia.com/cuda/nvrtc/index.html#precompiled-headers-cuda-12-8
    1. Introduction â NVRTC 13.5 documentation
    - 1.Introduction
    - v13.5 |PDF|ArchiveÂ
    NVRTC is a runtime compilation library for CUDA C++. It accepts CUDA C++ source code in
    character string form and creates handles that can be used to obtain the GPU executable code. The PTX/cubin/cuda_tile IR
    generated by NVRTC can be loaded bycuModuleLoadDataandcuModuleLoadDataEx. In addition, the PTX or cubin modules can be linked with other modules by using the nvJitLink library or usingcuLinkAddDataof the
    CUDA Driver API. This facility can often provide optimizations and performance not
    In the absence of NVRTC (or any runtime compilation support in CUDA), users needed to
    NVRTC addresses these issues by providing a library interface that eliminates overhead associated with spawning separate processes, disk I/O, and so on, while keeping application deployment simple.
    NVRTC is supported on the following platforms: Linux x86_64, Linux aarch64, Windows x86_64.
    Note: NVRTC does not depend on any other libraries or headers from the CUDA toolkit, and can be run on a system without a GPU.
    NVRTC is part of the CUDA Toolkit release and the components are organized as follows in the CUDA toolkit installation directory:
    This chapter presents the API of NVRTC. Basic usage of the API is explained inBasic Usage.
    Precompiled header (PCH) (CUDA 12.8+)
    Bundled Headers (CUDA 13.3+)
    NVRTC defines the following enumeration type and function for API call error handling.
    The enumerated type nvrtcResult defines API call result codes.
    NVRTC API functions return nvrtcResult to indicate the call result.
    resultâ[in]CUDA Runtime Compilation API result code.
    nvrtcGetNumSupportedArchs sets the output parameter
    with the number of architectures supported by NVRTC.
    nvrtcGetSupportedArchs populates the array passed via the output parameter
    with the architectures supported by NVRTC.
    with the CUDA Runtime Compilation version number.
    This can then be used to pass an array tonvrtcGetSupportedArchsto get the supported architectures.
    numArchsâ[out]number of supported architectures.
    The array is sorted in the ascending order. The size of the array to be passed can be determined usingnvrtcGetNumSupportedArchs.
    supportedArchsâ[out]sorted array of supported architectures.
    majorâ[out]CUDA Runtime Compilation major version number.
    minorâ[out]CUDA Runtime Compilation minor version number.
    nvrtcResultnvrtcAddNameExpression(nvrtcProgram prog, const char *const name_expression)
    nvrtcAddNameExpression notes the given name expression denoting the address of aglobalfunction ordevice/__constant__ variable.
    nvrtcResultnvrtcCompileProgram(nvrtcProgram prog, int numOptions, const char *const *options)
    nvrtcCompileProgram compiles the given program.
    nvrtcSetFlowCallback registers a callback function that the compiler will invoke at different points during a call to nvrtcCompileProgram, and the callback function can decide whether to cancel compilation by returning specific values.
    progâ[in]CUDA Runtime Compilation program.
    name_expressionâ[in]constant expression denoting the address of aglobalfunction ordevice/__constant__ variable.
    It supports compile options listed inSupported Compile Options.
    numOptionsâ[in]Number of compiler options passed.
    optionsâ[in]Compiler options in the form of C string array.
    progâ[out]CUDA Runtime Compilation program.
    must be greater than or equal to 0.
    includeNamesâ[in]Name of each header by which they can be included in the CUDA program source.
    is 0. These headers must be included with the exact names specified here.
    to extract the cuda_tile IR generated for Tile code.
    cubinâ[out]Compiled and assembled result.
    The value of cubinSizeRet is set to 0 if the value specified to
    No LTO IR is available if the program was compiled without

# xr-environment

Modular Agent Skill catalog for real-time XR spatial environment synthesis.

[English](#english) · [简体中文](#中文说明)

---

<a id="english"></a>

## Overview

`xr-environment` is an extensible catalog of AI coding agent skills, mathematical specifications, and shader reference kernels for synthesizing real-time 3D and Extended Reality environments (`WebXR`, `OpenXR`, `PICO Spatial`, `Unity XR`, `WebGL 2`, `WebGPU`).

Instead of storing monolithic application projects or heavy binary assets, this repository encodes reusable rendering pipelines organized by optical and visual paradigm. Agents consume these specifications to reproduce, compose, or port spatial environments deterministically within strict frame-time (`60–90+ Hz`) and GPU memory budgets.

## Architecture

The repository uses a **Three-Tier Progressive-Disclosure Skill Architecture** so multiple environment styles can coexist as the catalog grows without context-window saturation or incompatible shader assumptions:

```mermaid
flowchart LR
    Manifest[".agents/skills.json<br/>Discovery Manifest"] --> Styles["Tier 1: styles/&lt;style-id&gt;/<br/>Paradigm Isolation"]
    Styles --> Skills["Tier 2: skills/&lt;skill-id&gt;/SKILL.md<br/>Orchestrator + Atomic Subsystems"]
    Skills --> Refs["Tier 3: references/*.md<br/>On-Demand Shader &amp; CPU Kernels"]
```

1. **Tier 1 — Paradigm Isolation (`styles/<style-id>/`)**: Isolates each optical model within its own directory so coordinate units, framebuffer layouts, and tone-mapping curves remain internally consistent.
2. **Tier 2 — Orchestrator + Atomic Subsystems (`skills/<skill-id>/SKILL.md`)**: Factors a style into independent physical subsystems (stochastic noise basis, terrain geomorphology, volumetric media, water optics, atmospheric scattering) coordinated by a pipeline orchestrator that manages pass dependencies, lazy dirty-key updates, and binocular stereo XR state.
3. **Tier 3 — Progressive Context Disclosure (`references/*.md`)**: Registered via [`.agents/skills.json`](./.agents/skills.json), an agent loads ~50 tokens of YAML frontmatter per skill at idle, reads `SKILL.md` architectural invariants upon task match, and loads `references/` implementation code only during synthesis.

## Style Catalog

| ID | Style | Paradigm & Scope | Status |
| :--- | :--- | :--- | :--- |
| `01` | [**Physically-Based Procedural Naturalism**](./styles/physically-based-naturalism/OVERVIEW.md) | Continuum physical approximations & band-limited stochastic fields (`0 B` external assets) for **macro / far-field** outdoor natural landscapes (`~50 m – 64 km`). | **Active** |

---

### Style 01: Physically-Based Procedural Naturalism

Colloquially referred to as a "realistic outdoor style," **Physically-Based Procedural Naturalism** synthesizes macroscopic natural environments directly from mathematical fields and first-order physical transport approximations without scanned textures or pre-authored 3D meshes (`0 Bytes` asset payload, `~11.8 MB` static GPU VRAM). See [`styles/physically-based-naturalism/OVERVIEW.md`](./styles/physically-based-naturalism/OVERVIEW.md) for governing equations and boundary conditions.

* **Physical Models**: Analytic Rayleigh/Mie sky luminance; Beer-Lambert cloud extinction with dual-lobe Henyey-Greenstein anisotropic scattering ($g_1=0.8, g_2=0.533$) and orthographic Exponential Depth Moment shadow maps; 2-stage domain-warped heightfields with 7-octave zero-contour gradient folding (`periods 16..1024`) on a stationary 4-ring Geometry Clipmap; half-space planar water reflection with distance-LOD capillary wave normals and Schlick Fresnel reflectance ($F_0 = 0.022$).

#### Applicable Scale & Known Limitations

> [!IMPORTANT]
> Style 01 is engineered specifically for **macro vistas and mid-to-far-field backdrops (`~50 m – 64 km`)**—such as elevated valley overlooks, flight/aerial views, and distant XR horizon shells. **It degrades severely when used alone for close-up, human-eye-level ground scenes (`< 30–50 m`, such as walking along a narrow creek bank or forest floor).**

1. **Near-Field / Close-Up Visual Breakdown (`< 30–50 m`)**:
   * **Single-Valued 2.5D Heightfield ($y = h(x, z)$)**: A heightmap cannot represent discrete 3D objects, overhangs, caves, rock crevices, undercut riverbanks, or independent cobbles/boulders with contact ambient occlusion. Viewed from `< 20 m`, heightfield bumps look like smooth, stretched slopes rather than solid rocks.
   * **Single-Triangle Canopy Impostors (`1 triangle / tree`)**: The `102,400` spruce canopy uses one camera-facing triangle per tree, intended strictly to occupy `4–15 px` on distant slopes (`150 m – 2.7 km`) before dissolving into dark-green terrain albedo. Within `< 50 m`, trees have no 3D trunk/branch parallax or volumetric self-shadowing and appear as flat paper cutouts.
   * **Continuum Noise vs. Discrete Botanical/Geological Detail**: Band-limited Perlin/Worley fields excel at statistical continuum media (volumetric clouds, atmospheric haze, distant rock strata, far water ripples), where the eye only resolves statistical roughness. At `1–15 m`, human vision expects discrete structural individuals (grass blades, ferns, twigs, bark fissures, individual pebbles), which pure procedural noise blending cannot synthesize convincingly.
2. **Single Horizontal Planar Water Datum ($y = 0\text{ km}$)**:
   * Planar mirror reflection assumes one unified flat water elevation (lakes, fjords, calm seas). It cannot natively model sloped/stepped mountain streams, multi-tier waterfalls, 3D flow wrapping around emergent boulders, or volumetric splash/spray.
3. **Radiative & Spatiotemporal Approximations**:
   * **Empirical Multi-Scattering**: Cloud internal luminance uses a 2-term exponential decay ($e^{-\tau}$ and $e^{-0.24\tau}$) rather than Monte Carlo path tracing; extreme optical densities ($\sigma_e > 25\text{ km}^{-1}$) are empirical approximations.
   * **Checkerboard Convergence Window**: Quarter-resolution (`2×2` subpixel) cloud raymarching relies on temporal accumulation and requires a `4–12` frame settling window after instantaneous camera cuts.
4. **Recommended Hybrid Pattern for Close-Up XR Scenes**:
   * When an application requires close-up foreground walkability (`0.5 m – 50 m`), use Style 01 as the **far-field environment shell** (`> 100 m` sky, volumetric clouds, lighting ephemeris, and distant alpine skyline), and render the near-field foreground (`< 50–80 m`) with dedicated 3D geometry (GPU-instanced PBR rock/foliage meshes, dedicated 3D water meshes, or 3DGS/photogrammetry assets).

#### Subsystems (`styles/physically-based-naturalism/skills/`)

| Skill | Subsystem | Core Mechanisms |
| :--- | :--- | :--- |
| [`xr-env-noise`](./styles/physically-based-naturalism/skills/xr-env-noise/SKILL.md) | Periodic Stochastic Fields | Texel-centered periodic 2D/3D Perlin; $O(N)$ reverse-sphere-splatted `96³ RG8` Worley volume; `512² RGBA8` 4-channel displacement; toroidal `128² R8` blue noise. |
| [`xr-env-mountains`](./styles/physically-based-naturalism/skills/xr-env-mountains/SKILL.md) | Alpine Geomorphology & Canopy | `1536² R32F` 64 km valley/massif heightfield + 7-octave zero-contour crags; 4-ring Geometry Clipmap; `dFdx/dFdy` facet normal mixing; altitude-tilted rock strata & slope-coupled snow shedding; `102,400` single-triangle barycentric spruces. |
| [`xr-env-clouds`](./styles/physically-based-naturalism/skills/xr-env-clouds/SKILL.md) | Volumetric Cloudscapes | Dual-layer subtractive altitude threshold strip (`1×128`); orthogonal dual-plane 3D warp; dual-scale 4-channel Worley carving; `384²` Exponential Depth Moment shadow map; curved shell ($R=420\text{ km}$) raymarch; `2×2` checkerboard + wind-compensated temporal resolve. |
| [`xr-env-water`](./styles/physically-based-naturalism/skills/xr-env-water/SKILL.md) | Planar Specular Water | Unified ray-plane depth limit (`limitAt`); `0.45×` mirrored terrain & volumetric cloud passes; `log2(distance)` anisotropic counter-drifting waves; sub-texel shoreline sky-leak guard; Schlick Fresnel. |
| [`xr-env-sky-atmosphere`](./styles/physically-based-naturalism/skills/xr-env-sky-atmosphere/SKILL.md) | Atmospheric Optics & Composite | Continuous 24h sun-to-moon ephemeris; exponential horizon sky & 3-lobe solar corona + night stars; 8 km wind-sheared cirrus veil; silhouette-depth-compatible bilateral cloud upsampling; 10-step lower-air crepuscular rays; ACES shoulder tonemap. |
| [`xr-env-scene-orchestrator`](./styles/physically-based-naturalism/skills/xr-env-scene-orchestrator/SKILL.md) | Pipeline & Stereo XR Orchestrator | 6-pass DAG scheduling; dirty-key lazy pass throttling & 12-frame paused `0%` GPU sleep; `RGBA16F` / `RGBA8` fallback; pixel-budget clamping; stereo XR per-eye history buffers & binocular reflection disparity rules. |

## Repository Structure

```text
xr-environment/
├── .agents/
│   └── skills.json                                  # Skill discovery manifest
├── styles/
│   └── physically-based-naturalism/                 # Style 01
│       ├── OVERVIEW.md                              # Physical models, approximations & boundaries
│       └── skills/
│           ├── xr-env-noise/                        # SKILL.md + references/
│           ├── xr-env-mountains/                    # SKILL.md + references/
│           ├── xr-env-clouds/                       # SKILL.md + references/
│           ├── xr-env-water/                        # SKILL.md + references/
│           ├── xr-env-sky-atmosphere/               # SKILL.md + references/
│           └── xr-env-scene-orchestrator/           # SKILL.md + references/
└── README.md
```

## Installation

**Workspace Auto-Discovery**  
Clone and open `xr-environment` in Antigravity. Active skill directories declared in [`.agents/skills.json`](./.agents/skills.json) are mounted automatically.

**Global Machine Installation**  
Copy the style's skills into `~/.agents/skills/`:

```bash
# macOS / Linux
mkdir -p ~/.agents/skills
cp -R ./styles/physically-based-naturalism/skills/* ~/.agents/skills/
```

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse -Force ".\styles\physically-based-naturalism\skills\*" "$HOME\.agents\skills\"
```

---

<a id="中文说明"></a>

## 项目概述

`xr-environment` 是一个面向 AI 编程智能体的可扩展空间环境技能目录，收录了用于合成实时三维与扩展现实环境（`WebXR`、`OpenXR`、`PICO Spatial`、`Unity XR`、`WebGL 2`、`WebGPU`）的数学规范、物理近似模型与着色器参考核。

本仓库不存储单体应用工程或庞大的二进制美术资产，而是按光学与视觉范式对可复用的实时渲染管线进行模块化编码，使智能体能够在严格的帧时间（`60–90+ Hz`）与显存预算约束下，确定性地复现、组合或迁移空间环境。

## 系统架构

本仓库采用**三层渐进式披露技能架构（Three-Tier Progressive-Disclosure Skill Architecture）**，便于后续扩展不同光学范式的环境风格，同时避免撑满智能体上下文窗口或混用不兼容的着色器契约：

1. **第一层：渲染范式隔离层（`styles/<style-id>/`）**  
   按光学模型分目录隔离，确保同一风格内部的度量单位、帧缓冲通道语义与色调映射曲线完全自洽。
2. **第二层：编排器与原子子系统层（`skills/<skill-id>/SKILL.md`）**  
   在单一风格内部，渲染能力被拆解为相互正交的原子物理子系统（随机噪声基底、地貌与林冠、体积云介质、水面光学、大气散射），并由一个管线编排技能统一管理通道依赖拓扑、Dirty-Key 惰性更新策略与双目立体 XR 视差状态。各子系统既可独立移植，也可组合为完整场景。
3. **第三层：渐进式上下文披露层（`references/*.md`）**  
   通过 [`.agents/skills.json`](./.agents/skills.json) 注册后，智能体在待命时每个技能仅加载约 50 Tokens 的 YAML 摘要；命中任务后读取 `SKILL.md` 中的物理约束与防劣化清单；仅在实际编码阶段按需加载 `references/` 下的 GLSL/CPU 参考核。

## 环境风格目录

| 编号 | 风格名称 | 渲染范式与适用范畴 | 当前状态 |
| :--- | :--- | :--- | :--- |
| `01` | [**基于物理的程序化自然写实风格**](./styles/physically-based-naturalism/OVERVIEW.md)<br/>`physically-based-naturalism` | 基于连续物理输运近似与带限随机场的零外部资产（`0 B`）**宏观中远景**户外自然景观合成（`~50 m – 64 km`）。 | **已收录** |

---

### 风格 01 详述：基于物理的程序化自然写实风格

**基于物理的程序化自然写实风格（Physically-Based Procedural Naturalism）** 在不依赖任何外部扫描贴图与预制三维网格（外部资产体积 `0 Bytes`，静态 GPU 纹理显存约 `11.8 MB`）的前提下，依靠连续数学场与一阶物理输运近似实时重建宏观自然环境。完整控制方程与边界条件见 [`styles/physically-based-naturalism/OVERVIEW.md`](./styles/physically-based-naturalism/OVERVIEW.md)。

* **核心物理与数学机制**：解析瑞利/米氏天空亮度分布；遵循比尔-朗伯消光定律的体积云介质、双瓣 Henyey-Greenstein 各向异性散射（$g_1=0.8, g_2=0.533$）与正交指数深度矩阴影图；在静止对齐 4 环 Geometry Clipmap 上构建的二级域扭曲高度场与 7 倍频零等值线梯度折叠（倍频 `16..1024`）；基于半空间水下镜像相机、距离对数 LOD 毛细水波法线与 Schlick 菲涅尔反射率（$F_0 = 0.022$）的平面水体。

#### 适用尺度与已知局限性（重要）

> [!IMPORTANT]
> 本风格专为**宏观远景与中远景尺度（`~50 m – 64 km`）**设计——例如高空俯瞰峡谷平湖、飞行漫游视角以及 XR 场景的远方天际线背景壳。**若单独用于人眼贴地尺度的近景环境（`< 30–50 m`，如抵近观察林间溪流岸石、林下地面细节或庭院近景），画面效果会显著劣化，不适合直接充当近景渲染方案。**

1. **近景与贴地人眼尺度（`< 30–50 m`）下的几何与材质失真**：
   * **单值 `2.5D` 高度场限制（$y = h(x, z)$）**：高度图只能表达单一高程函数，无法表达悬挑峭壁、洞穴、岩石缝隙、内凹河岸，也无法生成彼此独立、带底部接触环境光遮蔽（Contact AO）的三维鹅卵石与溪石。抵近到 `20 m` 以内观察时，高度场隆起会呈现类似“拉伸橡皮泥缓坡”的伪影。
   * **单三角形树木替身限制（`1 Triangle / Tree`）**：`10.2` 万棵微距云杉采用“单三角形面片/棵”的极简表达，其设计目标是在 `150 m – 2.7 km` 的远山斜坡上仅占据 `4–15` 个像素并平滑融入森林地表反照率。一旦相机拉近至 `< 50 m`（单棵树占数百像素），由于缺乏真实三维树干分叉、枝叶前后视差与体积自遮挡，树木会暴露为扁平剪纸片。
   * **连续统计噪声无法替代近景离散个体结构**：带限 Perlin/Worley 随机场擅长刻画连续统计介质（体积云、大气雾霾、远山岩层肌理、远景水面波纹），因为人眼在远距离仅感知统计粗糙度；而在 `1–15 m` 近景下，人眼期望看到离散的几何与植物结构（独立草叶、蕨类、枯枝、树皮裂纹、分明卵石），纯程序化噪声混合在近地面会产生模糊涂抹感。
2. **单一水平水面基准假设（$y = 0\text{ km}$）**：
   * 水下虚拟镜像反射假设全局水体处于同一水平平面（适用于高山湖泊、峡湾、平静海面），原生不支持带坡降的阶梯状山涧溪流、多级落差瀑布、水流对露出石块的三维包裹绕流以及立体水花飞沫。
3. **辐射传输与时空采样近似边界**：
   * **经验多重散射近似**：云体内部透光采用双指数衰减（$e^{-\tau}$ 与 $e^{-0.24\tau}$）经验近似而非蒙特卡洛路径追踪，在极端光学厚度（$\sigma_e > 25\text{ km}^{-1}$）下属于近似表达。
   * **时空棋盘格收敛窗口**：`1/4` 分辨率（`2×2` 子像素）体积云步进依赖时域累积，在镜头瞬时跳切或快速转头后需要 `4–12` 帧的收敛窗口。
4. **近景 XR 场景的推荐工程组合方式**：
   * 若应用需要高品质的近距离贴地交互体验（`0.5 m – 50 m`），建议仅将本风格作为**远景环境壳层（Far-Field Environment Shell）**（负责 `> 100 m` 的大气星历、实时体积云海、丁达尔光束与远方雪山天际线），而在近景区域（`< 50–80 m`）叠加真正的三维几何资产（如 GPU Instancing PBR 岩石/植被/草叶网格、独立三维水流网格，或 3DGS / 摄影测量重建资产）。

#### 子系统技能清单（`styles/physically-based-naturalism/skills/`）

| 技能标识 | 子系统模块 | 核心技术机制 |
| :--- | :--- | :--- |
| [`xr-env-noise`](./styles/physically-based-naturalism/skills/xr-env-noise/SKILL.md) | 周期随机噪声与蓝噪声基底 | 纹素中心对齐周期 2D/3D Perlin；$O(N)$ 反向球体光栅化 `96³ RG8` Worley 侵蚀体积；`512² RGBA8` 四通道位移图；渐进最佳候选环形 `128² R8` 蓝噪声。 |
| [`xr-env-mountains`](./styles/physically-based-naturalism/skills/xr-env-mountains/SKILL.md) | 高山冰川地貌与针叶林冠 | `1536² R32F` 64 km 周期峡谷/主峰高度场与 7 倍频零等值线折痕；无缝 4 环 Geometry Clipmap；`dFdx/dFdy` 折面法线混合；斜向岩层与坡度耦合自动脱雪；10.2 万棵单三角形重心插值贴地微距云杉。 |
| [`xr-env-clouds`](./styles/physically-based-naturalism/skills/xr-env-clouds/SKILL.md) | 实时体积云与阴影时域重建 | 双层减法阈值高度剖面（`1×128`）；正交双平面三维域扭曲；双尺度四通道 Worley 雕刻；`384²` 指数深度矩阴影图；球壳曲率（$R=420\text{ km}$）步进；`2×2` 棋盘格与风速平流运动补偿时域重建。 |
| [`xr-env-water`](./styles/physically-based-naturalism/skills/xr-env-water/SKILL.md) | 平面镜面水体与风驱水波 | 统一射线-平面深度截断（`limitAt`）；`0.45×` 水下镜像地形与体积云通道；`log2(distance)` 各向异性对流波纹；亚纹素岸线防漏天偏移；Schlick 菲涅尔混合。 |
| [`xr-env-sky-atmosphere`](./styles/physically-based-naturalism/skills/xr-env-sky-atmosphere/SKILL.md) | 大气光学、高空卷云与合成 | 24 小时日月连续星历；指数地平线大气梯度、三瓣日冕与夜间星空；8 km 风切变纤维卷云；山脊轮廓深度兼容双边云层上采样；10 步低空丁达尔光束积分与 ACES 肩部色调映射。 |
| [`xr-env-scene-orchestrator`](./styles/physically-based-naturalism/skills/xr-env-scene-orchestrator/SKILL.md) | 渲染管线调度与双目 XR 适配 | 6 通道 DAG 执行拓扑；Dirty-Key 惰性重绘与暂停 12 帧后 `0%` GPU 休眠；`RGBA16F` / `RGBA8` 自动回退；像素预算钳制；双目 XR 独立历史缓冲与水面倒影视差规范。 |

## 安装与使用

**工作区自动加载**  
克隆并在 Antigravity 中打开 `xr-environment`，系统将依据 [`.agents/skills.json`](./.agents/skills.json) 自动发现并挂载已启用风格下的所有技能。

**本机全局安装**  
将风格目录下的 `skills/*` 复制至 `~/.agents/skills/`（命令见上方英文区 `Installation` 章节），即可在本机任意新工程中直接通过自然语言或技能名调用。

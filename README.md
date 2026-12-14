# xr-environment

Modular Agent Skill catalog for real-time XR spatial environment synthesis across multiple visual and physical rendering paradigms.

[English](#english) · [简体中文](#中文说明)

---

<a id="english"></a>

## Overview

`xr-environment` is an extensible catalog of AI coding agent skills, mathematical specifications, and shader reference kernels for synthesizing real-time 3D and Extended Reality environments (`WebXR`, `OpenXR`, `PICO Spatial`, `Unity XR`, `WebGL 2`, `WebGPU`).

Instead of storing monolithic application projects or heavy binary assets, this repository encodes reusable rendering pipelines organized by optical and visual paradigm. Agents consume these specifications to reproduce, compose, or port spatial environments deterministically within strict frame-time (`60–90+ Hz`) and GPU memory budgets.

## Architecture

The repository uses a **Three-Tier Progressive-Disclosure Skill Architecture** so dozens of environment styles can coexist without context-window saturation or incompatible shader assumptions:

```mermaid
flowchart LR
    Manifest[".agents/skills.json<br/>Discovery Manifest"] --> Styles["Tier 1: styles/&lt;style-id&gt;/<br/>Paradigm Isolation"]
    Styles --> Skills["Tier 2: skills/&lt;skill-id&gt;/SKILL.md<br/>Orchestrator + Atomic Subsystems"]
    Skills --> Refs["Tier 3: references/*.md<br/>On-Demand Shader &amp; CPU Kernels"]
```

1. **Tier 1 — Paradigm Isolation (`styles/<style-id>/`)**: Separates distinct optical models (e.g., continuum radiative transfer vs. quantized NPR shading vs. signed-distance ambient fields) so coordinate units, buffer layouts, and tone-mapping curves remain consistent within each style.
2. **Tier 2 — Orchestrator + Atomic Subsystems (`skills/<skill-id>/SKILL.md`)**: Factors each style into independent physical subsystems (stochastic noise basis, terrain geomorphology, volumetric media, water optics, atmospheric scattering) coordinated by a pipeline orchestrator that manages pass dependencies, lazy dirty-key updates, and binocular stereo XR state.
3. **Tier 3 — Progressive Context Disclosure (`references/*.md`)**: Registered via [`.agents/skills.json`](./.agents/skills.json), an agent loads ~50 tokens of YAML frontmatter per skill at idle, reads `SKILL.md` architectural invariants upon task match, and loads `references/` implementation code only during synthesis.

## Style Catalog

| ID | Style | Paradigm & Scope | Status |
| :--- | :--- | :--- | :--- |
| `01` | [**Physically-Based Procedural Naturalism**](./styles/physically-based-naturalism/OVERVIEW.md) | Continuum physical approximations & band-limited stochastic fields (`0 B` external assets) for outdoor natural landscapes. | **Active** |
| `02` | **Stylized & Non-Photorealistic (`stylized-npr`)** | Quantized luminance bands, painterly color gradients, stylized foliage impostors, and illustrative sky domes. | Planned |
| `03` | **Spatial Minimalist & Ambient (`spatial-minimalist-ambient`)** | Low-cognitive-load XR home spaces: analytic SDF horizons, soft studio light fields, subtle reference grids, and comfort fogging. | Planned |
| `04` | **Architectural & Analytical PBR (`architectural-analytical-pbr`)** | Analytical area-light interiors/exteriors, procedural architectural materials, irradiance probes, and calibrated exposure. | Planned |
| `05` | **Neural & 3DGS Hybrid (`neural-hybrid-fields`)** | Reconstructed 3D Gaussian Splatting / radiance backdrops integrated with dynamic procedural skies, water planes, and shadow catchers. | Planned |

---

### Style 01: Physically-Based Procedural Naturalism

Colloquially referred to as a "realistic outdoor style," **Physically-Based Procedural Naturalism** synthesizes macroscopic natural environments directly from mathematical fields and first-order physical transport approximations without scanned textures or pre-authored 3D meshes (`0 Bytes` asset payload, `~11.8 MB` static GPU VRAM). See [`styles/physically-based-naturalism/OVERVIEW.md`](./styles/physically-based-naturalism/OVERVIEW.md) for governing equations and boundary conditions.

* **Physical Models**: Analytic Rayleigh/Mie sky luminance; Beer-Lambert cloud extinction with dual-lobe Henyey-Greenstein anisotropic scattering ($g_1=0.8, g_2=0.533$) and orthographic Exponential Depth Moment shadow maps; 2-stage domain-warped heightfields with 7-octave zero-contour gradient folding (`periods 16..1024`) on a stationary 4-ring Geometry Clipmap; half-space planar water reflection with distance-LOD capillary wave normals and Schlick Fresnel reflectance ($F_0 = 0.022$).
* **Approximation Boundaries**: Single-valued 2.5D heightfield $y = h(x, z)$ (no overhangs or caves); single horizontal water plane ($y = 0\text{ km}$); 2-term empirical multi-scattering decay rather than Monte Carlo path tracing; 4-frame spatiotemporal `2×2` checkerboard convergence window after discontinuous camera cuts.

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
│   └── skills.json                                  # Multi-style skill discovery manifest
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
Copy the desired style's skills into `~/.agents/skills/`:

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

本仓库不存储单体应用工程或庞大的二进制美术资产，而是按光学与视觉范式对可复用的实时渲染管线进行模块化编码，使智能体能够在严格的帧时间（`60–90+ Hz`）与显存预算约束下，确定性地复现、组合或迁移各类空间环境。

## 系统架构

本仓库采用**三层渐进式披露技能架构（Three-Tier Progressive-Disclosure Skill Architecture）**，使数十种不同风格的环境效果能够在同一仓库中持续演进，同时避免撑满智能体上下文窗口或混用不兼容的着色器契约：

1. **第一层：渲染范式隔离层（`styles/<style-id>/`）**  
   不同 XR 环境遵循截然不同的光学假设（例如连续介质辐射传输、离散色阶非真实感渲染、或有向距离场极简空间）。按范式分目录隔离，可确保各风格内部的度量单位、帧缓冲通道语义与色调映射曲线保持自洽。
2. **第二层：编排器与原子子系统层（`skills/<skill-id>/SKILL.md`）**  
   在单一风格内部，渲染能力被拆解为相互正交的原子物理子系统（随机噪声基底、地貌与林冠、体积云介质、水面光学、大气散射），并由一个管线编排技能统一管理通道依赖拓扑、Dirty-Key 惰性更新策略与双目立体 XR 视差状态。各子系统既可独立移植，也可组合为完整场景。
3. **第三层：渐进式上下文披露层（`references/*.md`）**  
   通过 [`.agents/skills.json`](./.agents/skills.json) 注册后，智能体在待命时每个技能仅加载约 50 Tokens 的 YAML 摘要；命中任务后读取 `SKILL.md` 中的物理约束与防劣化清单；仅在实际编码阶段按需加载 `references/` 下的 GLSL/CPU 参考核。

## 环境风格目录大纲

| 编号 | 风格名称 | 渲染范式与适用范畴 | 当前状态 |
| :--- | :--- | :--- | :--- |
| `01` | [**基于物理的程序化自然写实风格**](./styles/physically-based-naturalism/OVERVIEW.md)<br/>`physically-based-naturalism` | 基于连续物理输运近似与带限随机场的零外部资产（`0 B`）宏观户外自然景观合成。 | **已收录** |
| `02` | **风格化与非真实感环境**<br/>`stylized-npr` | 面向艺术化 XR 体验的色阶量化照明、大气色带渐变、风格化植被面片与笔触天空穹顶。 | 规划中 |
| `03` | **空间极简与抽象氛围环境**<br/>`spatial-minimalist-ambient` | 面向系统主空间与生产力场景的低认知负荷环境：解析 SDF 地平线、柔和影棚光场、无限基准网格与舒适度雾化。 | 规划中 |
| `04` | **建筑与解析级 PBR 环境**<br/>`architectural-analytical-pbr` | 面向空间设计评审的解析面光源照明、程序化建筑表面材质、辐照度探针与物理校准曝光。 | 规划中 |
| `05` | **神经场与 3DGS 混合环境**<br/>`neural-hybrid-fields` | 将三维高斯泼溅（3DGS）/神经辐射场重建背景与动态程序化天空、实时反射水面及可重打光阴影接收面结合。 | 规划中 |

---

### 风格 01 详述：基于物理的程序化自然写实风格

通常被称为“写实自然风格”的渲染效果，在本仓库中严格定义为**基于物理的程序化自然写实风格（Physically-Based Procedural Naturalism）**：在不依赖任何外部扫描贴图与预制三维网格（外部资产体积 `0 Bytes`，静态 GPU 纹理显存约 `11.8 MB`）的前提下，依靠连续数学场与一阶物理输运近似实时重建宏观自然环境。完整控制方程与边界条件见 [`styles/physically-based-naturalism/OVERVIEW.md`](./styles/physically-based-naturalism/OVERVIEW.md)。

* **核心物理与数学机制**：解析瑞利/米氏天空亮度分布；遵循比尔-朗伯消光定律的体积云介质、双瓣 Henyey-Greenstein 各向异性散射（$g_1=0.8, g_2=0.533$）与正交指数深度矩阴影图；在静止对齐 4 环 Geometry Clipmap 上构建的二级域扭曲高度场与 7 倍频零等值线梯度折叠（倍频 `16..1024`）；基于半空间水下镜像相机、距离对数 LOD 毛细水波法线与 Schlick 菲涅尔反射率（$F_0 = 0.022$）的平面水体。
* **已知物理简化边界**：单值 2.5D 高程函数 $y = h(x, z)$ 不支持倒悬峭壁或洞穴；平面镜像假设单一水平水面基准（$y = 0\text{ km}$）；云内多重散射采用双指数衰减经验近似而非蒙特卡洛路径追踪；`2×2` 时空棋盘格步进在镜头瞬时跳切后需要 4–12 帧的时域收敛窗口。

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
按需将对应风格目录下的 `skills/*` 复制至 `~/.agents/skills/`（命令见上方英文区 `Installation` 章节），即可在本机任意新工程中直接通过自然语言或技能名调用。

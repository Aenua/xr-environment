# xr-environment

**Modular Agent Skill Catalog for Real-Time XR Spatial Environment Synthesis**  
**面向实时 XR 空间环境合成的模块化智能体技能目录**

---

## 1. Purpose & Scope · 目标与范畴

**EN:** `xr-environment` is a structured repository of AI Coding Agent skills, mathematical specifications, and shader reference kernels for synthesizing real-time 3D and Extended Reality (WebXR, OpenXR, PICO Spatial, Unity XR, WebGL 2 / WebGPU) environments. Rather than storing monolithic application projects or heavy binary assets, this repository encodes reusable rendering pipelines across multiple visual and physical paradigms so an AI agent can deterministically reproduce, combine, or adapt spatial environments under strict frame-time and memory budgets.

**CN：** `xr-environment` 是一个面向 AI 编程智能体的结构化技能仓库，收录了用于构建实时三维与扩展现实（WebXR、OpenXR、PICO Spatial、Unity XR、WebGL 2 / WebGPU）空间环境的算法规范、数学模型与着色器参考实现。本仓库不存放庞大的单体工程或二进制美术资产，而是对不同视觉与物理范式下的实时渲染管线进行模块化编码，使智能体能够在严格的帧率与显存预算约束下，确定性地复现、组合或迁移各类空间环境效果。

---

## 2. System Architecture · 系统架构说明

**EN:** This repository adopts a **Three-Tier Progressive-Disclosure Agent Skill Architecture** designed to scale across heterogeneous rendering styles without polluting an agent's context window or mixing incompatible shader contracts:

**CN：** 本仓库采用**三层渐进式披露智能体技能架构（Three-Tier Progressive-Disclosure Agent Skill Architecture）**，旨在支持异构渲染风格的持续扩展，同时避免污染智能体上下文窗口或混用不兼容的着色器数据契约：

```mermaid
flowchart TD
    Registry[".agents/skills.json<br/>Multi-Style Discovery Manifest · 多风格自动发现清单"]
    S1["styles/physically-based-naturalism/<br/>01. Physically-Based Procedural Naturalism · 基于物理的程序化自然写实风格"]
    S2["styles/stylized-npr/<br/>02. Stylized & Non-Photorealistic (Planned) · 风格化与非真实感渲染（规划中）"]
    S3["styles/spatial-minimalist-ambient/<br/>03. Spatial Minimalist & Abstract Ambient (Planned) · 空间极简与抽象氛围环境（规划中）"]
    S4["styles/architectural-analytical-pbr/<br/>04. Architectural & Analytical PBR (Planned) · 建筑与解析级室内外 PBR（规划中）"]
    S5["styles/neural-hybrid-fields/<br/>05. Neural & 3DGS Hybrid Environments (Planned) · 神经辐射场/3DGS 混合环境（规划中）"]

    Orch["Orchestrator Skill · 管线编排技能<br/>Pass DAG · Dirty-Key Scheduling · Stereo XR State"]
    Sub["Atomic Subsystem Skills · 原子子系统技能<br/>Noise · Terrain · Clouds · Water · Atmosphere"]
    Ref["references/*.md<br/>On-Demand Executable GLSL / CPU Kernels · 按需加载的着色器与算法核"]

    Registry --> S1 & S2 & S3 & S4 & S5
    S1 --> Orch & Sub
    Orch --> Sub
    Sub --> Ref
```

1. **Tier 1: Style Paradigm Isolation (`styles/<style-id>/`) · 第一层：渲染范式隔离层**
   * **EN:** Different XR environments obey fundamentally different optical assumptions (e.g., continuum radiative transfer in realistic outdoor landscapes vs. quantized luminance bands in NPR cel-shading vs. signed-distance ambient fields in abstract XR home spaces). Isolating each paradigm under `styles/<style-id>/` prevents coordinate unit collisions, tone-curve mismatches, and buffer layout conflicts.
   * **CN：** 不同的 XR 环境遵循截然不同的光学假设（例如：户外写实景观遵循连续介质辐射传输，非真实感渲染依赖离散色阶量化，抽象空间界面依赖有向距离场与柔和渐变照明）。将不同范式隔离在独立的 `styles/<style-id>/` 目录下，可避免坐标尺度冲突、色调映射曲线失配与帧缓冲通道语义混乱。

2. **Tier 2: Orchestrator + Atomic Subsystems (`skills/<skill-id>/`) · 第二层：编排器与原子子系统解耦层**
   * **EN:** Within each style, capabilities are factored into independent **atomic subsystem skills** (e.g., stochastic noise basis, geomorphology/terrain, volumetric clouds, water optics, sky/atmosphere) plus one **scene orchestrator skill** defining frame-pass execution order, FBO lifecycles, lazy dirty-key updates, and binocular stereo XR adaptations. Subsystems can be invoked standalone or assembled as a complete world.
   * **CN：** 在单一风格内部，渲染能力被拆解为正交的**原子子系统技能**（如随机噪声基底、地貌与植被、体积云介质、水体光学、大气散射）以及一个**场景管线编排技能**（负责定义多通道执行拓扑、FBO 生命周期、惰性按需重绘策略以及双目立体 XR 视差适配）。各子系统既可单独移植到现有工程，也可组装为完整世界。

3. **Tier 3: Progressive Context Disclosure (`SKILL.md` → `references/`) · 第三层：渐进式上下文披露层**
   * **EN:** Registered via [`.agents/skills.json`](./.agents/skills.json), an AI agent loads only ~50 tokens of YAML frontmatter (`name` + `description`) per skill during normal operation. When a task matches, the agent reads `SKILL.md` for mathematical invariants, resource contracts, and anti-regression checks, and loads `references/*.md` code kernels only at implementation time.
   * **CN：** 通过 [`.agents/skills.json`](./.agents/skills.json) 注册后，智能体在待命状态下每个技能仅加载约 50 Tokens 的 YAML 元数据摘要；命中任务后才按需读取 `SKILL.md` 中的数学约束、接口契约与防劣化检查清单，并仅在编码阶段读取 `references/*.md` 中的具体实现代码，从而在仓库收录数十种环境效果后仍保持极低的上下文开销。

---

## 3. Repository Catalog Outline · 仓库目录总纲

> **Status Legend · 状态说明**: `[Active · 已收录]` Implemented and verified · 已完成规范与参考核验证 ｜ `[Planned · 规划中]` Reserved taxonomy slot for upcoming styles · 预留分类槽位

### 3.1 `[Active · 已收录]` Style 01: Physically-Based Procedural Naturalism · 基于物理的程序化自然写实风格

* **Path · 路径**: [`styles/physically-based-naturalism/`](./styles/physically-based-naturalism/)
* **Specification · 风格详述**: [`OVERVIEW.md`](./styles/physically-based-naturalism/OVERVIEW.md)
* **Scientific Characterization · 科学特征界定**:
  * **EN:** What is colloquially termed "Realistic Style" is formally defined here as **Physically-Based Procedural Naturalism**: real-time synthesis of macroscopic outdoor natural phenomena driven by continuum physical approximations and band-limited stochastic fields, requiring **0 bytes** of external image textures or 3D meshes (~11.8 MB total static GPU VRAM). Specifically, it models atmospheric sky luminance via analytic Rayleigh/Mie approximations, cloud decks via Beer-Lambert extinction with dual-lobe Henyey-Greenstein anisotropic scattering and exponential depth moment shadow maps, alpine geomorphology via domain-warped multi-octave zero-contour gradient folding on a 4-ring Geometry Clipmap, and calm water bodies via half-space planar mirror reflection with distance-filtered capillary wave normals and Schlick Fresnel reflectance. Known physical boundaries include single-valued 2.5D terrain elevation (no overhanging caves), a single horizontal water datum ($y = 0\text{ km}$), and 4-frame spatiotemporal checkerboard convergence.
  * **CN：** 通常所说的“真实风格”，在本工程体系中严格界定为**基于物理的程序化自然写实风格（Physically-Based Procedural Naturalism）**：在不依赖任何外部位图贴图与三维网格文件（外部资产 `0 Bytes`，静态 GPU 显存占用约 `11.8 MB`）的前提下，通过连续物理输运近似方程与带限随机场实时合成宏观户外自然景观。具体而言：天空亮度采用解析瑞利/米氏散射近似；体积云采用比尔-朗伯消光定律、双瓣 Henyey-Greenstein 各向异性散射与指数深度矩阴影图；高山地貌基于二级域扭曲的 7 倍频零等值线梯度折叠与 4 环静止对齐 Geometry Clipmap；湖泊水体采用半空间水下镜像相机、距离对数 LOD 滤波的毛细水波法线与 Schlick 菲涅尔反射方程。其明确的物理近似边界包括：2.5D 单值高程地形（不支持倒悬洞穴）、单一水平水面基准（$y = 0\text{ km}$），以及依赖 4 帧时域收敛的 `2×2` 棋盘格步进策略。

#### Included Skills · 已包含子技能 (`styles/physically-based-naturalism/skills/`)

| Skill ID · 技能标识 | Subsystem · 子系统模块 | Technical Scope · 核心技术范畴 |
| :--- | :--- | :--- |
| [`xr-env-noise`](./styles/physically-based-naturalism/skills/xr-env-noise/SKILL.md) | **Periodic Stochastic Fields**<br/>周期随机噪声与蓝噪声基底 | Texel-centered periodic 2D/3D Perlin gradient fields; $O(N)$ reverse-sphere-splatted `96³ RG8` 3D Worley erosion volume; `512² RGBA8` 4-channel displacement map; toroidal progressive best-candidate `128² R8` blue noise.<br/>纹素中心对齐的周期 2D/3D Perlin 梯度场；$O(N)$ 反向球体光栅化 `96³` Worley 体积纹理；`512²` 四通道位移图；渐进最佳候选环形蓝噪声掩码。 |
| [`xr-env-mountains`](./styles/physically-based-naturalism/skills/xr-env-mountains/SKILL.md) | **Alpine Geomorphology & Canopy**<br/>高山冰川地貌与针叶林冠 | `1536² R32F` 64 km periodic valley/massif heightfield with 7-octave zero-contour crags (`periods 16..1024`); crack-free 4-ring Geometry Clipmap; `dFdx/dFdy` facet normal blending & altitude-tilted rock strata; slope-coupled snow shedding; `102,400` single-triangle barycentric-grounded micro-spruces.<br/>`1536²` 64 km 周期峡谷与主峰高度场及 7 倍频零等值线折痕；无缝 4 环 Geometry Clipmap；屏幕偏导折面法线与斜向岩层纹理；坡度耦合自动脱雪；10.2 万棵重心插值贴地单三角形微距云杉。 |
| [`xr-env-clouds`](./styles/physically-based-naturalism/skills/xr-env-clouds/SKILL.md) | **Volumetric Cloudscapes**<br/>实时体积云与阴影时域重建 | Dual-layer subtractive altitude threshold strip (`1×128`); orthogonal dual-plane 3D domain warp; dual-scale 4-channel Worley carving; `384²` orthographic Exponential Depth Moment shadow map; curved shell ($R=420\text{ km}$) dual-attenuation multi-scattering; `2×2` checkerboard raymarch + wind-compensated temporal reconstruction.<br/>双层减法阈值高度剖面；正交双平面三维域扭曲；双尺度四通道联合雕刻；`384²` 正交指数深度矩阴影图；球壳曲率双衰减多重散射；`2×2` 棋盘格步进与风速平流运动补偿时域重建。 |
| [`xr-env-water`](./styles/physically-based-naturalism/skills/xr-env-water/SKILL.md) | **Planar Specular Water Bodies**<br/>平面反射水体与风驱水波 | Unified ray-plane depth limit (`limitAt`); `0.45×` virtual mirrored terrain & volumetric cloud passes; `log2(distance)` mip-filtered anisotropic counter-drifting ripples; sub-texel shoreline sky-leak guard; cloud-shadowed water absorption & Schlick Fresnel.<br/>统一射线-平面深度截断；`0.45×` 水下镜像山体与镜像体积云通道；对数距离 LOD 各向异性对流波纹；亚纹素岸线防漏天保护；云影调制水体吸收与 Schlick 菲涅尔混合。 |
| [`xr-env-sky-atmosphere`](./styles/physically-based-naturalism/skills/xr-env-sky-atmosphere/SKILL.md) | **Atmospheric Optics & Composite**<br/>大气光学、高空卷云与合成 | Continuous 24h solar-to-lunar ephemeris; exponential horizon Rayleigh/Mie sky & 3-lobe solar corona + night starfield; 8 km wind-sheared fibrous cirrus plane; silhouette-depth-compatible bilateral cloud upsampling; 10-step lower-air shadow integral (crepuscular rays); ACES shoulder tonemap.<br/>24 小时日月连续星历；指数地平线大气梯度、三瓣日冕与夜间程序化星空；8 km 风切变纤维卷云层；山脊深度兼容双边云层上采样（消除轮廓白边）；10 步低空丁达尔光束积分与 ACES 色调映射。 |
| [`xr-env-scene-orchestrator`](./styles/physically-based-naturalism/skills/xr-env-scene-orchestrator/SKILL.md) | **Pipeline & Stereo XR Orchestrator**<br/>渲染管线调度与双目 XR 适配 | 6-pass DAG execution order; dirty-key lazy pass throttling & 12-frame paused `0%` GPU sleep; `RGBA16F` / `RGBA8` (`uRange=4`) automatic fallback; pixel-budget clamping; stereo WebXR/OpenXR per-eye history buffers & binocular reflection disparity rules; pre-delivery quality checklist.<br/>6 通道有向无环图调度；Dirty-Key 惰性更新与暂停 12 帧收敛后 `0%` GPU 休眠；浮点 HDR 与 LDR 自动回退；高分屏像素预算钳制；双目 XR 左右眼独立历史缓冲与双目水面倒影视差规范；交付质量核查清单。 |

---

### 3.2 `[Planned · 规划中]` Reserved Taxonomy Branches · 后续扩展目录大纲

**EN:** Future environment styles will be added as peer directories under `styles/` and registered in `.agents/skills.json`:  
**CN：** 后续新增的空间环境风格将作为同级独立目录置于 `styles/` 下，并在 `.agents/skills.json` 中按需注册：

* **Style 02 — `styles/stylized-npr/` · Stylized & Non-Photorealistic XR Environments (风格化与非真实感 XR 环境)**
  * **EN:** Quantized cel/painterly lighting, atmospheric color-band gradients, stylized foliage impostors, and brush-stroke sky domes for artistic XR experiences.
  * **CN：** 面向艺术化 XR 体验的色阶量化照明、手绘感大气色带渐变、风格化植被面片与笔触天空穹顶。
* **Style 03 — `styles/spatial-minimalist-ambient/` · Spatial Minimalist & Abstract Ambient Environments (空间极简与抽象氛围环境)**
  * **EN:** Low-cognitive-load XR home/productivity environments: analytic SDF horizons, soft studio light fields, infinite subtle grid floors, and perceptual comfort fogging.
  * **CN：** 面向生产力与系统级 XR 主空间的低认知负荷环境：解析有向距离场地平线、柔和影棚光场、无限渐变基准地面与视觉舒适度雾化。
* **Style 04 — `styles/architectural-analytical-pbr/` · Architectural & Analytical PBR Environments (建筑与解析级室内外 PBR 环境)**
  * **EN:** Precomputed analytical area-light environments, procedural architectural surfaces, baked/hybrid irradiance probes, and physically calibrated lumen/lux exposure for spatial design review.
  * **CN：** 面向空间设计评审的解析面光源照明、程序化建筑材质表面、混合辐照度探针以及物理校准的照度/曝光体系。
* **Style 05 — `styles/neural-hybrid-fields/` · Neural & 3D Gaussian Splatting Hybrid Environments (神经场与 3DGS 混合空间环境)**
  * **EN:** Combining reconstructed 3D Gaussian Splatting / radiance backdrops with dynamic procedural skies, real-time water planes, and relightable shadow catchers in XR.
  * **CN：** 将三维高斯泼溅（3DGS）/神经辐射场重建背景与动态程序化天空、实时反射水面及可重打光阴影接收面相结合的混合 XR 环境。

---

## 4. Directory Layout · 仓库物理结构

```text
xr-environment/
├── README.md                                        # Master taxonomy outline & architecture spec · 仓库目录总纲与架构规范
├── .agents/
│   └── skills.json                                  # Multi-style Agent Skill discovery manifest · 多风格技能自动发现配置
└── styles/
    └── physically-based-naturalism/                 # Style 01 · 基于物理的程序化自然写实风格
        ├── OVERVIEW.md                              # Physical models, approximations & boundaries · 物理模型、近似策略与边界
        └── skills/
            ├── xr-env-noise/
            │   ├── SKILL.md
            │   └── references/noise-baking-reference.md
            ├── xr-env-mountains/
            │   ├── SKILL.md
            │   └── references/terrain-shaders-and-heightfield.md
            ├── xr-env-clouds/
            │   ├── SKILL.md
            │   └── references/volumetric-clouds-pipeline.md
            ├── xr-env-water/
            │   ├── SKILL.md
            │   └── references/lake-reflection-shader.md
            ├── xr-env-sky-atmosphere/
            │   ├── SKILL.md
            │   └── references/sky-and-compositing.md
            └── xr-env-scene-orchestrator/
                ├── SKILL.md
                └── references/pipeline-and-presets.md
```

---

## 5. Installation & Discovery · 安装与加载方式

### Workspace Discovery · 工作区自动发现
**EN:** Cloning and opening `xr-environment` in Antigravity automatically mounts all active style skill directories listed in [`.agents/skills.json`](./.agents/skills.json).  
**CN：** 克隆并在 Antigravity 中打开 `xr-environment` 目录后，系统将根据 [`.agents/skills.json`](./.agents/skills.json) 自动挂载所有已启用的风格技能目录。

### Machine-Global Installation · 本机全局安装
**EN:** To make a specific style's skills available across all local projects, copy its `skills/*` folders into `~/.agents/skills/`:  
**CN：** 若需在本机所有工程中全局启用某一风格的技能，可将该风格下的 `skills/*` 复制至 `~/.agents/skills/`：

```powershell
# Windows PowerShell (Style 01: Physically-Based Procedural Naturalism)
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse -Force ".\styles\physically-based-naturalism\skills\*" "$HOME\.agents\skills\"
```

```bash
# macOS / Linux (Style 01: Physically-Based Procedural Naturalism)
mkdir -p ~/.agents/skills
cp -R ./styles/physically-based-naturalism/skills/* ~/.agents/skills/
```

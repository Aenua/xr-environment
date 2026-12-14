# Style 01: Physically-Based Procedural Naturalism

[English](#english) · [简体中文](#中文说明)

---

<a id="english"></a>

## 1. Definition

**Physically-Based Procedural Naturalism** is a real-time environment synthesis paradigm that reconstructs macroscopic natural scenes—atmosphere, cloud decks, alpine geomorphology, vegetation canopies, and water bodies—directly from continuous mathematical fields and simplified physical transport equations, using zero external texture bitmaps or pre-authored 3D meshes.

Visual realism in this paradigm derives from enforcing first-order physical invariants (exponential optical attenuation, anisotropic phase scattering, Fresnel surface reflectance, and scale-dependent geomorphological erosion) rather than empirical hand-painted textures.

## 2. Physical & Mathematical Models

| Subsystem | Governing Physical / Mathematical Model | Real-Time Implementation Strategy |
| :--- | :--- | :--- |
| **Stochastic Fields** | Band-limited periodic gradient & cellular distance fields | Pre-baked CPU textures (`96³ RG8`, `512² RGBA8`, `128² R8` blue noise) keep inner shader loops restricted to $O(1)$ hardware trilinear/bilinear fetches. |
| **Cloud Radiative Transfer** | Beer-Lambert extinction ($T = e^{-\tau}$) & Henyey-Greenstein scattering | Dual-lobe HG phase ($g_1=0.8, g_2=0.533$) paired with dual-rate optical depth ($\tau$ for direct beam, $0.24\tau$ for multi-scattered light) and a density-gated $1/\pi$ Lambertian floor. |
| **Volumetric Self-Shadowing** | Directional optical depth integral along solar rays | 5-step local raymarch for fine self-shadowing + `384²` orthographic Exponential Depth Moment map (`exp(-1.7 * depth), T`) for macro cloud-to-cloud and cloud-to-ground shadows. |
| **Geomorphology** | Tectonic uplift, glacial trough incision & multi-scale ridge folding | `1536² R32F` heightfield combining 2-stage domain warping, explicit sheared conical massifs, and 7-octave zero-contour gradient folding (`periods 16..1024`) on a stationary 4-ring Geometry Clipmap. |
| **Water Surface Optics** | Specular planar reflection, capillary wave perturbation & Fresnel equations | Half-space `0.45×` virtual mirrored camera pass for land + clouds, explicit `log2(distance)` wave normal LOD filtering, and Schlick Fresnel reflectance ($F_0 = 0.022$). |
| **Atmospheric Scattering** | Rayleigh/Mie sky luminance distribution & filmic tone reproduction | Analytic exponential horizon gradient, 3-lobe solar corona, 8 km wind-sheared cirrus plane, 10-step lower-air shadow-map integration, and ACES shoulder curve. |

## 3. Physical Simplifications & Operational Boundaries

1. **2.5D Terrain Representation**: Heightfield clipmaps represent single-valued elevation functions $y = h(x, z)$ and cannot model overhanging cliffs, natural arches, or caves.
2. **Single Horizontal Water Datum**: Planar mirror reflection assumes a unified water elevation ($y = 0\text{ km}$); multi-elevation waterfalls or sloped rivers require local probes or screen-space raymarching.
3. **Empirical Multi-Scattering**: Cloud internal luminance uses a 2-term exponential decay approximation rather than Monte Carlo path tracing; extreme optical thicknesses ($\sigma_e > 25\text{ km}^{-1}$) remain empirical approximations.
4. **Spatiotemporal Checkerboard Window**: Quarter-resolution (`2×2` subpixel) raymarching relies on 4-frame temporal accumulation; instantaneous camera cuts require a 4–12 frame settling window.

## 4. Resource Profile

* **External Asset Payload**: `0 Bytes` (100% procedural code synthesis)
* **Static GPU Texture VRAM**: `~11.8 MB` (`96³ RG8` = `1.77 MB`, `512² RGBA8` + mips = `1.40 MB`, `128² R8` = `16 KB`, `1536² R32F` = `9.44 MB`, `1×128 RGBA8` = `0.5 KB`)
* **Coordinate Convention**: Right-handed metric space in **kilometers (`km`)**, `+Y` up, water datum at $y = 0.0\text{ km}$, planetary shell curvature radius $R = 420\text{ km}$.

---

<a id="中文说明"></a>

## 1. 风格定义

**基于物理的程序化自然写实风格（Physically-Based Procedural Naturalism）** 是一种实时环境合成范式：在不依赖任何外部位图贴图与预制三维网格的前提下，直接利用连续数学场与简化的物理输运方程重建宏观自然景观（大气层、云层、高山地貌、植被冠层与水体）。

该范式下的写实质感来源于对一阶物理不变量（指数光学消光衰减、各向异性相函数散射、菲涅尔表面反射率以及尺度相关的地貌侵蚀规律）的遵循，而非经验性的手工绘制贴图。

## 2. 物理与数学模型

| 子系统 | 控制物理与数学模型 | 实时计算实现策略 |
| :--- | :--- | :--- |
| **随机场基底** | 带限周期梯度场与细胞距离场 | 启动阶段在 CPU 一次性预烘焙周期纹理（`96³ RG8`、`512² RGBA8`、`128² R8` 蓝噪声），将着色器内层循环简化为 $O(1)$ 硬件纹理读取。 |
| **云层辐射传输** | 比尔-朗伯消光定律（$T = e^{-\tau}$）与 HG 各向异性散射 | 双瓣 HG 相函数（$g_1=0.8, g_2=0.533$）配合双衰减光学厚度（直射项 $\tau$ 与多重散射近似项 $0.24\tau$）及密度门控的 $1/\pi$ 朗伯散射底值。 |
| **体积自阴影** | 沿太阳射线方向的光学厚度积分 | 5 步局部步进处理高频自阴影，配合 `384²` 正交指数深度矩阴影图（`exp(-1.7 * depth), T`）处理宏观云间与云地投射阴影。 |
| **地貌形态学** | 构造隆起、冰川槽谷切割与多尺度脊线折叠 | `1536² R32F` 高度场结合二级域扭曲、显式斜切圆锥主峰与 7 倍频零等值线梯度折叠（倍频 `16..1024`），由静止网格对齐的 4 环 Geometry Clipmap 渲染。 |
| **水体表面光学** | 平面镜面反射、毛细波法线扰动与菲涅尔方程 | `0.45×` 分辨率水下镜像相机渲染山体与体积云，结合显式 `log2(distance)` 波浪法线 LOD 滤波与 Schlick 菲涅尔混合（$F_0 = 0.022$）。 |
| **大气散射与色调** | 瑞利/米氏天空亮度分布与胶片色调重现 | 解析指数地平线梯度、三瓣日冕、8 km 风切变卷云平面、10 步低空阴影图积分与 ACES 肩部色调映射曲线。 |

## 3. 物理简化前提与适用边界

1. **2.5D 地形表达限制**：高度场 Clipmap 表达单值高程函数 $y = h(x, z)$，无法表达倒悬峭壁、天生桥或地下洞穴。
2. **单一水平水面假设**：平面镜像反射假设全局水体处于同一水平基准面（$y = 0\text{ km}$）；多级落差瀑布或倾斜河道需改用局部探针或屏幕空间步进。
3. **经验多重散射近似**：云体内部透光亮度采用双指数衰减经验近似而非蒙特卡洛路径追踪，在极端消光系数（$\sigma_e > 25\text{ km}^{-1}$）下属于近似表达。
4. **时空棋盘格收敛窗口**：1/4 分辨率（`2×2` 子像素）步进依赖 4 帧时域累积；相机机位发生瞬时跳切时需要 4–12 帧的收敛窗口。

## 4. 资源与度量基线

* **外部资产体积**：`0 Bytes`（100% 纯代码数学合成）
* **静态 GPU 纹理显存**：约 `11.8 MB`（`96³ RG8` = `1.77 MB`，`512² RGBA8` + Mipmap = `1.40 MB`，`128² R8` = `16 KB`，`1536² R32F` = `9.44 MB`，`1×128 RGBA8` = `0.5 KB`）
* **空间坐标系约定**：右手度量坐标系，单位为**千米（`km`）**，`+Y` 朝上，水面基准 $y = 0.0\text{ km}$，大气壳层曲率半径 $R = 420\text{ km}$。

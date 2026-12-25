# gltf

纯 Lin、零依赖的 glTF 2.0 / GLB 加载器，面向 [Lin](https://github.com/linlang-dev/lin) 3D 引擎、软光栅渲染器与工具链，支持静态网格、骨骼蒙皮、关键帧动画、相机解析与 `SampleSkinMatrices` 蒙皮矩阵采样。

[English](./README.md) | [简体中文](#简体中文)

---

## 简体中文

### 定位

`gltf 0.2.0` 是 Lin 3D 引擎、软件光栅化与原生 GPU 渲染器的资产加载层。它 100% 纯 Lin（无 `std.ffi` / `core.ffi` / `@Extern` / `@Link`）、零第三方依赖、可编译到全部 Lin 目标平台，并输出确定性的 GPU 无关数据模型。

### 特性

- **GLB 二进制容器**：校验魔数 `glTF`、版本 2、声明总长度精确匹配、JSON 必须位于首块、必须存在 JSON 块、可选 BIN 块、块长度 4 字节对齐/填充、重复 JSON/BIN 拒绝、未知块跳过、溢出安全边界检查。
- **glTF JSON 文档**：严格 RFC 8259 语法校验（拒绝重复对象键、128 层嵌套上限）、UTF-8 校验、允许 BOM，并要求 `asset.version == "2.0"`。
- **Buffer 与 Image**：支持 GLB BIN 块、`data:...;base64,` 内嵌 buffer/image，以及通过调用方回调 `(String) -> ?List[U8]` 解析外部 URI；核心不做文件 I/O。
- **Scene 与 Node**：解析 `scenes` / `nodes` / `children` / `mesh` / `skin` / `camera`，支持 TRS 与列主序 4x4 `matrix`；计算局部/世界矩阵，检测环与多父节点，限制层级深度，校验场景根节点并缓存拓扑序。
- **Mesh 与 Primitive**：支持多 mesh、多 primitive、任意属性语义（含 `JOINTS_*` / `WEIGHTS_*`）、必需 `POSITION`、可选索引（缺省生成顺序索引）、primitive mode 0..6 与材质引用。
- **Accessor**：组件类型 `UNSIGNED_BYTE`(5121)、`UNSIGNED_SHORT`(5123)、`UNSIGNED_INT`(5125)、`FLOAT`(5126)；类型 `SCALAR`/`VEC2`/`VEC3`/`VEC4`/`MAT4`；归一化整数转换、交错 `byteStride`；紧致 4 字节对齐 `FLOAT` 快路径配 IEEE-754 位掩码有限数检查（`IsFiniteBitsF32`）及非对齐安全回退；支持无 `bufferView` 的零填充访问器。
- **骨骼蒙皮、关键帧动画与相机**：解析 `skins`（含可选 `skeleton` 与 `inverseBindMatrices`，缺省为单位矩阵）、`animations`（`STEP`、`LINEAR` 四元数最短弧 Slerp 与 `CUBICSPLINE` Hermite 样条插值）、`cameras`（`perspective` 与 `orthographic`）；提供运行时 `SampleSkinMatrices`（二分查找关键帧，≤128 节点使用栈暂存零稳态堆分配）。
- **材质、纹理与图像**：`pbrMetallicRoughness`、`normalTexture`、`doubleSided`；校验纹理 source/sampler 索引；图像字节可来自 `bufferView`、data URI 或外部回调。
- **安全上限**：`Limits` 默认启用并在解析前校验；所有偏移/长度/步长运算均防溢出；解码 `inverseBindMatrices` 与动画 `inputs`/`outputs` 时在分配前计入累计预算。
- **结构化错误**：`GltfError { kind, message }`、`GltfErrorKind`（`Parse` / `InvalidFormat` / `OutOfBounds` / `Unsupported` / `LimitExceeded` / `Io`）与 `ToString()`。
- **值类型 JSON 依赖隔离**：所有 `std.json` 解析与 JSON 字段提取仅位于 `src/json_{anim,extract,fields,raw}.lin`。

### 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/gltf" = ">=0.2.0"
```

然后拉取并构建：

```bash
lin fetch
lin build
```

要求 Lin `>=0.21.0`（已用 Lin `0.21.3` 完整验证，并在 Lin `0.21.0` 完成冒烟检查）。

### 快速开始

```lin
import gltf

fun PrintAssetSummary(modelBytes: List[U8]) {
	let limits = gltf.Limits.Default()
	match gltf.Load(modelBytes, limits) {
		.Ok(asset) => {
			match asset.DefaultScene() {
				.Some(scene) => Println("scene: " + scene.name + " roots=" + scene.roots.Len().ToString())
				.None => Println("no scenes")
			}
			for mesh in asset.meshes {
				for prim in mesh.primitives {
					Println("mesh=" + mesh.name + " vertices=" + prim.vertexCount.ToString() + " indices=" + prim.indices.Len().ToString())
				}
			}
			if asset.skins.Len() > 0 && asset.animations.Len() > 0 {
				var jointMats: List[F32] = []
				match gltf.SampleSkinMatrices(asset, 0, 0, 0.25, var jointMats) {
					.Ok(_) => Println("skin matrices floats=" + jointMats.Len().ToString())
					.Err(e) => Println("skin sample error: " + e.ToString())
				}
			}
		}
		.Err(e) => Println("gltf error: " + e.ToString())
	}
}
```

### 公共 API

#### 入口函数

- `Load(data: List[U8], limits: Limits) -> GltfAsset ! GltfError`
- `LoadWithLoader(data: List[U8], loader: (String) -> ?List[U8], limits: Limits) -> GltfAsset ! GltfError`
- `LoadGlb(data: List[U8], limits: Limits) -> GltfAsset ! GltfError`
- `LoadGltf(data: List[U8], limits: Limits) -> GltfAsset ! GltfError`
- `LoadGltfWithLoader(data: List[U8], loader: (String) -> ?List[U8], limits: Limits) -> GltfAsset ! GltfError`
- `SampleSkinMatrices(asset: GltfAsset, skinIndex: I64, animIndex: I64, timeSec: F64, var outMatrices: List[F32]) -> Unit ! GltfError`（`animIndex < 0` 使用绑定姿态）
- `Version() -> String` — 返回 `"0.2.0"`。

#### 输出模型

- `GltfAsset`：`scenes`、`defaultScene`、`nodes`、`meshes`、`materials`、`textures`、`images`、`skins: List[GltfSkin]`、`animations: List[GltfAnimation]`、`cameras: List[GltfCamera]`；`DefaultScene() -> ?GltfScene`。
- `GltfNode`：`name`、`mesh`、`children`、`localMatrix`、`worldMatrix`（16 个列主序 `F32`）、`skin: ?I64`、`camera: ?I64`。
- `GltfSkin`：`name`、`skeleton: ?I64`、`joints: List[I64]`、`inverseBindMatrices: List[F32]`（`joints.Len() * 16`）。
- `GltfInterpolation`：`.Step` | `.Linear` | `.CubicSpline`。
- `GltfAnimSampler`：`inputs: List[F32]`、`outputs: List[F32]`、`interpolation: GltfInterpolation`。
- `GltfAnimChannel`：`sampler: I64`、`targetNode: I64`、`targetPath: String`（`"translation"` / `"rotation"` / `"scale"`）。
- `GltfAnimation`：`name: String`、`samplers: List[GltfAnimSampler]`、`channels: List[GltfAnimChannel]`。
- `GltfCamera`：`name`、`kind`（`"perspective"` / `"orthographic"`）、`yfov`、`aspectRatio`、`xmag`、`ymag`、`znear`、`zfar`。
- `GltfScene`、`GltfMesh`、`GltfPrimitive`、`GltfAttribute`、`GltfMaterial`、`GltfTexture`、`GltfImage` 与常量 `VERSION` / `COMPONENT_*` / `MODE_*` / `DEFAULT_MAX_*`。

#### 上限与错误

`Limits.Default()`：`maxBytes = 67_108_864`、`maxNodes = 4_096`、`maxDepth = 128`、`maxVertices = 1_000_000`、`maxIndices = 3_000_000`。所有字段必须严格大于 0。`GltfErrorKind` 包含 `Parse` / `InvalidFormat` / `OutOfBounds` / `Unsupported` / `LimitExceeded` / `Io`。

### 性能基准（Performance Baselines）

实测环境：`lin 0.21.3`（`aarch64-macos`），空闲单队列串行执行 `lin bench . --samples 5 --time 200ms`：

| 基准项 | 优化前中位数 | 优化后中位数 | 变化 | 吞吐量 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchLoadGrid50000` | 2.0 ms | **1.5 ms** | -25.0% (1.33x) | 740.3 MB/s（原 565.0） | 2.9 MB -> 2.9 MB | 170 -> 176 |
| `BenchDecodeFloatAligned150k` | - | **209.1 us** | 较非对齐 1.89x | 2.67 GB/s | 586.0 KB | 2 |
| `BenchDecodeFloatUnaligned150k` | - | 395.6 us | 新增基线 | 1.41 GB/s | 586.0 KB | 2 |
| `BenchSampleSkinMatrices64JointsLinear` | - | **60.0 us** | 新增基线 | - | 99 B | 2 |
| `BenchSampleSkinMatrices64JointsCubic` | - | **42.3 us** | 新增基线 | - | 99 B | 2 |

说明：
- `BenchSampleSkinMatrices64Joints*` 复用 `outMatrices`（无输出列表重复扩容），≤128 节点使用栈暂存缓冲（实测 `99 B / 2 allocs/op`）。
- `BenchDecodeFloatAligned150k` 走 4x 展开对齐小端 `U32` 读取 + `IsFiniteBitsF32` 位掩码有限数检查，始终保留完整 `Budget` 与 `NaN`/`Inf` 校验。

### 已知限制

- **暂不支持 Morph Targets**（`primitive.targets`、`"weights"` 动画通道返回 `.Unsupported`）。
- **暂不支持 sparse accessors、Draco、KTX2 / BasisU 与 meshopt 压缩扩展**。
- **有符号访问器组件类型**（`BYTE`、`SHORT`）与 `MAT2`/`MAT3` 返回 `.Unsupported`。
- **相机 `aspectRatio == 0`** 表示 glTF 规范中的“使用渲染视口实时宽高比”。
- **不支持 glTF 1.0、灯光提取、图像像素解码与文件 I/O**；外部 URI 须由调用方回调解析。
- **Primitive mode** 0..6 原样保留，triangle strip/fan 展开由渲染器负责。

### 开发检查

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

本包不包含 `std.ffi` / `core.ffi` / `@Extern` / `@Link`、无路径依赖，仅使用 `std`/`core`；所有 `std.json` 使用均限制在 `src/json_{anim,extract,fields,raw}.lin`。

### 许可证

Apache-2.0，详见 [LICENSE](./LICENSE)。

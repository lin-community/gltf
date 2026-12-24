# gltf

纯 Lin、零依赖的 glTF 2.0 / GLB 静态网格加载器，面向 [Lin](https://github.com/linlang-dev/lin) 3D 引擎、WebGPU 渲染器与工具链，输出与 GPU 无关的顶点、索引、节点变换、材质与纹理字节数据。

[English](./README.md) | [简体中文](#简体中文)

---

## 简体中文

### 定位

`gltf 0.1.4` 是 Lin 3D 引擎、WebGPU 渲染器与工具链的资产加载层。它 100% 纯 Lin（无 `std.ffi` / `@Extern` / `@Link`）、零第三方依赖、可编译到全部 Lin 目标平台，并输出确定性的 GPU 无关数据模型，可直接用于原生 WebGPU、浏览器 WebGPU 或无头测试后端。

### 特性

- **GLB 二进制容器**：校验魔数 `glTF`、版本 2、声明总长度精确匹配、JSON 必须位于首块、必须存在 JSON 块、可选 BIN 块、块长度 4 字节对齐/填充、重复 JSON/BIN 拒绝、未知块跳过、溢出安全边界检查。
- **glTF JSON 文档**：严格 RFC 8259 语法校验（拒绝重复对象键、128 层嵌套上限）、UTF-8 校验、允许 BOM，并要求 `asset.version == "2.0"`。
- **Buffer 与 Image**：支持 GLB BIN 块、`data:...;base64,` 内嵌 buffer/image，以及通过调用方回调 `(String) -> ?List[U8]` 解析外部 URI；核心不做文件 I/O。
- **Scene 与 Node**：解析 `scenes` / `nodes` / `children` / `mesh`，支持 TRS（`translation` / 四元数 `rotation` / `scale`）与列主序 4x4 `matrix`；计算局部/世界矩阵，检测环与多父节点，限制层级深度并校验场景根节点。
- **Mesh 与 Primitive**：支持多 mesh、多 primitive、任意属性语义、必需 `POSITION`、可选索引（缺省时生成顺序索引）、primitive mode 0..6、材质引用。
- **Accessor**：组件类型 `UNSIGNED_BYTE`(5121)、`UNSIGNED_SHORT`(5123)、`UNSIGNED_INT`(5125)、`FLOAT`(5126)；类型 `SCALAR`/`VEC2`/`VEC3`/`VEC4`/`MAT4`；支持归一化整数转换、交错 `byteStride`、溢出安全的边界/步长/对齐校验、无 `bufferView` 的零填充访问器。
- **材质、纹理与图像**：`pbrMetallicRoughness`（`baseColorFactor`、`metallicFactor`、`roughnessFactor`、`baseColorTexture`）、`normalTexture`、`doubleSided`；校验纹理 source/sampler 索引；图像字节可来自 `bufferView`、data URI 或外部回调。
- **安全上限**：`Limits` 默认启用并在解析前校验；所有偏移/长度/步长运算均防溢出；超限时返回结构化错误，不 panic、不无限分配。
- **结构化错误**：`GltfError { kind, message }`、`GltfErrorKind`（`Parse` / `InvalidFormat` / `OutOfBounds` / `Unsupported` / `LimitExceeded` / `Io`）与 `ToString()`。
- **值类型 JSON 依赖隔离**：所有 `std.json` 解析与 JSON 字段提取仅位于 `src/json_fields.lin` 与 `src/json_extract.lin`，使用值类型 `JsonValue.Obj(Map[String, JsonValue])` API，默认拒绝重复对象键并限制 128 层嵌套。

### 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/gltf" = "0.1.4"
```

然后拉取依赖并构建：

```bash
lin fetch
lin build
```

要求 Lin `>=0.20.0`（已用官方 Lin `0.20.2` 验证）。

### 快速开始

```lin
import gltf

fun PrintAssetSummary(modelBytes: List[U8]) {
	let limits = gltf.Limits.Default()
	match gltf.Load(modelBytes, limits) {
		.Ok(asset) => {
			match asset.DefaultScene() {
				.Some(scene) => Println("scene: " + scene.name + " roots=" + I64ToString(scene.roots.Len()))
				.None => Println("no scenes")
			}
			for mesh in asset.meshes {
				for prim in mesh.primitives {
					Println("mesh=" + mesh.name + " vertices=" + I64ToString(prim.vertexCount) + " indices=" + I64ToString(prim.indices.Len()) + " indexed=" + (if prim.indexed { "true" } else { "false" }))
					// prim.positions / prim.normals / prim.texCoords 为 List[F32]；
					// prim.indices 为 List[U32]；prim.Attribute("NORMAL") 可读取任意语义。
				}
			}
		}
		.Err(e) => Println("gltf error: " + e.ToString())
	}
}
```

外部资源通过回调解析，核心不访问文件系统：

```lin
import gltf

fun MyLoader(uri: String) -> ?List[U8] {
	// 从你的资产存储 / std.fs / zip 压缩包读取字节；缺失返回 .None。
	.None
}

fun LoadWithExternalResources(modelBytes: List[U8]) -> Unit {
	match gltf.LoadWithLoader(modelBytes, MyLoader, gltf.Limits.Default()) {
		.Ok(asset) => Println("loaded " + I64ToString(asset.nodes.Len()) + " nodes")
		.Err(e) => Println("gltf error: " + e.ToString())
	}
}
```

需要显式格式入口时使用 `LoadGlb`、`LoadGltf`、`LoadGltfWithLoader`；`Load` / `LoadWithLoader` 会按 `glTF` 魔数自动识别 GLB 与 JSON。

### 公共 API

#### 入口函数

- `Load(data: List[U8], limits: Limits) -> GltfAsset ! GltfError` — 自动识别 GLB/JSON；无外部加载器，外部 URI 返回 `.Io`。
- `LoadWithLoader(data: List[U8], loader: (String) -> ?List[U8], limits: Limits) -> GltfAsset ! GltfError` — 自动识别；通过 `loader` 解析外部 buffer/image URI。
- `LoadGlb(data: List[U8], limits: Limits) -> GltfAsset ! GltfError` — 仅加载 GLB。
- `LoadGltf(data: List[U8], limits: Limits) -> GltfAsset ! GltfError` — 仅加载 JSON `.gltf`，无外部加载器。
- `LoadGltfWithLoader(data: List[U8], loader: (String) -> ?List[U8], limits: Limits) -> GltfAsset ! GltfError` — 仅加载 JSON `.gltf`，带外部加载器。
- `Version() -> String` — 返回 `"0.1.4"`。

#### 输出模型

- `GltfAsset`：`scenes: List[GltfScene]`、`defaultScene: I64`（无场景时为 `-1`）、`nodes: List[GltfNode]`、`meshes: List[GltfMesh]`、`materials: List[GltfMaterial]`、`textures: List[GltfTexture]`、`images: List[GltfImage]`；`DefaultScene() -> ?GltfScene`。
- `GltfScene`：`name: String`、`roots: List[I64]`。
- `GltfNode`：`name: String`、`mesh: ?I64`、`children: List[I64]`、`localMatrix: List[F32]`、`worldMatrix: List[F32]`（各 16 个 F32，列主序，平移位于 12..14）。
- `GltfMesh`：`name: String`、`primitives: List[GltfPrimitive]`。
- `GltfPrimitive`：`attributes: List[GltfAttribute]`、`positions: List[F32]`（紧凑 XYZ）、`normals: List[F32]`（紧凑 XYZ 或空）、`texCoords: List[F32]`（`TEXCOORD_0` 紧凑 UV 或空）、`indices: List[U32]`、`vertexCount: I64`、`indexed: Bool`（`false` 表示索引为顺序生成）、`mode: I64`（glTF primitive mode，默认 `4` 三角形）、`material: ?I64`、`Attribute(semantic) -> ?GltfAttribute`。
- `GltfAttribute`：`semantic: String`、`componentCount: I64`、`values: List[F32]`（共 `count * componentCount` 个值，统一解包为 F32，归一化整数自动缩放）。
- `GltfMaterial`：`name: String`、`baseColorFactor: List[F32]`（4 个 RGBA 浮点，默认 `[1,1,1,1]`）、`metallicFactor: F32`（默认 `1`）、`roughnessFactor: F32`（默认 `1`）、`baseColorTexture: ?I64`、`normalTexture: ?I64`、`doubleSided: Bool`。
- `GltfTexture`：`name: String`、`source: ?I64`、`sampler: ?I64`。
- `GltfImage`：`name: String`、`mimeType: String`、`uri: String`（原始 URI；bufferView 图像为 `""`）、`bytes: List[U8]`（原始字节；像素解码交给 `png`/`image`）。
- 常量：`VERSION`、组件类型常量（`COMPONENT_UNSIGNED_BYTE` / `COMPONENT_UNSIGNED_SHORT` / `COMPONENT_UNSIGNED_INT` / `COMPONENT_FLOAT`）、primitive mode 常量（`MODE_POINTS` .. `MODE_TRIANGLE_FAN`）与默认上限常量。

#### 上限与校验

`Limits.Default()`：

| 字段 | 默认值 | 含义 |
| :--- | ---: | :--- |
| `maxBytes` | `67_108_864` (64 MiB) | 输入文档最大字节数，**以及**解码后的 buffer + image 累计字节上限。 |
| `maxNodes` | `4096` | `nodes` 数组最大条目数。 |
| `maxDepth` | `128` | 节点层级最大深度（根节点深度为 1）。 |
| `maxVertices` | `1_000_000` | 所有 primitive 解码顶点总数上限。 |
| `maxIndices` | `3_000_000` | 所有 primitive 索引总数上限（非索引 primitive 生成的顺序索引也计入）。 |

`Limits.Validate() -> Unit ! GltfError` 拒绝非正数字段；所有 `Load*` 入口都会先校验 limits。支持自定义：

```lin
let limits = gltf.Limits{ maxBytes: 16 * 1024 * 1024; maxNodes: 512; maxDepth: 32; maxVertices: 200_000; maxIndices: 600_000 }
```

#### 错误

`GltfErrorKind`：`Parse`（JSON/GLB 容器语法错误）、`InvalidFormat`（语义错误，如步长/类型/环/limits 配置非法）、`OutOfBounds`（索引/偏移/accessor/索引值越界）、`Unsupported`（合法但 v0.1 不支持的稀疏访问器、必需扩展、组件/访问器类型等）、`LimitExceeded`、`Io`（外部资源回调缺失或无法解析）。

### 输出约定

- **列主序矩阵**：16 个 `F32`，`m[col * 4 + row]`；平移位于 `m[12..14]`；`worldMatrix = parent.worldMatrix * localMatrix`。
- **四元数**：glTF 顺序 `(x, y, z, w)`，构建旋转矩阵前归一化；零长度四元数报错。
- **顶点属性**：统一解码为紧凑 `F32`；无符号 8/16 位整数属性在 `normalized: true` 时按组件类型缩放（255 / 65535；按 glTF 2.0 §3.6.2.2 拒收 `UNSIGNED_INT` 的 `normalized: true`）。
- **索引**：紧凑 `U32`，逐个校验 `< vertexCount`；无 `indices` 的 primitive 生成 `[0, 1, ..., vertexCount - 1]` 且 `indexed == false`。
- **图像**：返回 base64 解码或 bufferView 中的原始字节；`gltf` 不做 PNG/JPEG/WebP 像素解码（可组合纯 Lin 的 `png`/`image`）。
- **材质**：缺省字段采用 glTF 默认值（`baseColorFactor [1,1,1,1]`、`metallicFactor 1`、`roughnessFactor 1`、`doubleSided false`）。

### 已知限制（v0.1 明确不做）

- **不支持 Draco 压缩**（`KHR_draco_mesh_compression` 等必需 Draco 扩展会在 `extensionsRequired` 中被拒绝）。
- **不支持 KTX2 / BasisU 压缩纹理**（不做转码；必需扩展会被拒绝）。
- **不支持骨骼蒙皮与动画**：不提取/应用 `skins`、`inverseBindMatrices`、关节矩阵与 animations；仅解析静态节点/网格变换。
- **不支持 Morph Targets**：不应用/解码 `primitive.targets` 与 morph weights。
- **Sparse accessor** 返回 `.Unsupported`。
- **有符号访问器组件类型**（`BYTE`、`SHORT`）与 `MAT2`/`MAT3` 类型返回 `.Unsupported`；仅支持 U8/U16/U32/F32 与 `SCALAR`/`VEC2`/`VEC3`/`VEC4`/`MAT4`。
- **不支持 glTF 1.0、动画/蒙皮、相机/灯光提取、采样器元数据对象、图像解码、文件 I/O**；外部 URI 必须通过调用方回调解析。
- **Primitive mode** 0..6 仅原样保留并统一解码；triangle strip/fan 转换由渲染器负责。
- **扩展**：可选扩展忽略；未知 `extensionsRequired` 一律拒绝。

### 开发检查

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
```

本包不包含 `std.ffi` / `@Extern` / `@Link`、无路径依赖，仅使用 `std`/`core`；所有 `std.json` 使用均限制在 `src/json_fields.lin` 与 `src/json_extract.lin`。

### 许可证

Apache-2.0，详见 [LICENSE](./LICENSE)。

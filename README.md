# gltf

Pure-Lin, zero-dependency glTF 2.0 / GLB static-mesh loader for the [Lin](https://github.com/linlang-dev/lin) programming language.

纯 Lin、零依赖的 glTF 2.0 / GLB 静态网格加载器，输出与 GPU 无关的顶点、索引、节点变换、材质与纹理字节数据。

[English](#english) | [简体中文](./README.zh-CN.md)

---

## English

### Positioning

`gltf 0.1.4` is the asset-loader layer for Lin 3D engines, WebGPU renderers, and tools. It is pure Lin (no `std.ffi`, `@Extern`, or `@Link`), has zero package dependencies, compiles on all Lin targets, and returns a deterministic, GPU-agnostic data model that can be uploaded to native WebGPU, browser WebGPU, or a headless test backend.

### Features

- **GLB binary container**: validates magic `glTF`, version 2, exact declared total length, JSON-first chunk ordering, required JSON chunk, optional BIN chunk, 4-byte chunk alignment/padding, duplicate JSON/BIN rejection, unknown-chunk skipping, and overflow-safe bounds.
- **glTF JSON documents**: strict RFC 8259 syntax validation (duplicate-key rejection plus a 128-level nesting cap), UTF-8 validation, BOM tolerance, and `asset.version == "2.0"`.
- **Buffers and images**: GLB BIN chunk, `data:...;base64,` embedded buffers/images, and external URI resolution through a caller-supplied `(String) -> ?List[U8]` callback. Core has no file I/O.
- **Scenes and nodes**: `scenes`, `nodes`, `children`, `mesh`, TRS (`translation` / `rotation` quaternion / `scale`), and column-major 4x4 `matrix`; composes local and world matrices, detects cycles/multiple parents, enforces hierarchy depth, and validates scene roots.
- **Meshes and primitives**: multiple meshes, multiple primitives per mesh, arbitrary attribute semantics, required `POSITION`, optional indices (generated sequentially when absent), primitive topology mode 0..6, and material references.
- **Accessors**: component types `UNSIGNED_BYTE` (5121), `UNSIGNED_SHORT` (5123), `UNSIGNED_INT` (5125), `FLOAT` (5126); accessor types `SCALAR`, `VEC2`, `VEC3`, `VEC4`, `MAT4`; normalized integer conversion; interleaved `byteStride`; overflow-safe bounds/stride/alignment validation; zero-filled accessors without `bufferView`.
- **Materials, textures, images**: `pbrMetallicRoughness` (`baseColorFactor`, `metallicFactor`, `roughnessFactor`, `baseColorTexture`), `normalTexture`, `doubleSided`; texture source/sampler index validation; image bytes from `bufferView`, data URI, or external loader callback.
- **Security budgets**: `Limits` is enabled by default and validated before parsing; all offset/length/stride arithmetic is overflow-checked; large counts and bytes are rejected with structured errors instead of panicking or allocating unbounded data.
- **Structured errors**: `GltfError { kind, message }` with `GltfErrorKind` (`Parse`, `InvalidFormat`, `OutOfBounds`, `Unsupported`, `LimitExceeded`, `Io`) and `ToString()`.
- **Localized value-type JSON dependency**: all `std.json` parsing and JSON field extraction live only in `src/json_fields.lin` and `src/json_extract.lin` and use the value-type `JsonValue.Obj(Map[String, JsonValue])` API with strict duplicate-key rejection and a 128-level nesting cap.

### Installation

Add the package to `lin.toml`:

```toml
[dependencies]
"lin-community/gltf" = "0.1.4"
```

Then fetch and build:

```bash
lin fetch
lin build
```

Requires Lin `>=0.20.0` (validated with official Lin `0.20.2`).

### Quick Start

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
					// prim.positions / prim.normals / prim.texCoords are List[F32];
					// prim.indices is List[U32]; prim.Attribute("NORMAL") returns any semantic.
				}
			}
		}
		.Err(e) => Println("gltf error: " + e.ToString())
	}
}
```

External resources use a callback; the core never touches the filesystem:

```lin
import gltf

fun MyLoader(uri: String) -> ?List[U8] {
	// Read bytes from your asset store / std.fs / zip archive; return .None if missing.
	.None
}

fun LoadWithExternalResources(modelBytes: List[U8]) -> Unit {
	match gltf.LoadWithLoader(modelBytes, MyLoader, gltf.Limits.Default()) {
		.Ok(asset) => Println("loaded " + I64ToString(asset.nodes.Len()) + " nodes")
		.Err(e) => Println("gltf error: " + e.ToString())
	}
}
```

For format-specific entry points, use `LoadGlb`, `LoadGltf`, `LoadGltfWithLoader`, or `Load` / `LoadWithLoader` (auto-detected from the `glTF` magic).

### Public API

#### Entry points

- `Load(data: List[U8], limits: Limits) -> GltfAsset ! GltfError` — auto-detects GLB vs JSON; external URIs fail with `.Io`.
- `LoadWithLoader(data: List[U8], loader: (String) -> ?List[U8], limits: Limits) -> GltfAsset ! GltfError` — auto-detects; resolves external buffer/image URIs via `loader`.
- `LoadGlb(data: List[U8], limits: Limits) -> GltfAsset ! GltfError` — GLB only.
- `LoadGltf(data: List[U8], limits: Limits) -> GltfAsset ! GltfError` — JSON `.gltf` only, no external loader.
- `LoadGltfWithLoader(data: List[U8], loader: (String) -> ?List[U8], limits: Limits) -> GltfAsset ! GltfError` — JSON `.gltf` with external loader.
- `Version() -> String` — returns `"0.1.4"`.

#### Output model

- `GltfAsset`: `scenes: List[GltfScene]`, `defaultScene: I64` (`-1` when no scenes), `nodes: List[GltfNode]`, `meshes: List[GltfMesh]`, `materials: List[GltfMaterial]`, `textures: List[GltfTexture]`, `images: List[GltfImage]`; `DefaultScene() -> ?GltfScene`.
- `GltfScene`: `name: String`, `roots: List[I64]`.
- `GltfNode`: `name: String`, `mesh: ?I64`, `children: List[I64]`, `localMatrix: List[F32]`, `worldMatrix: List[F32]` (16 floats each, column-major, translation at indices 12..14).
- `GltfMesh`: `name: String`, `primitives: List[GltfPrimitive]`.
- `GltfPrimitive`: `attributes: List[GltfAttribute]`, `positions: List[F32]` (tightly packed XYZ), `normals: List[F32]` (tightly packed XYZ or empty), `texCoords: List[F32]` (tightly packed `TEXCOORD_0` UV or empty), `indices: List[U32]`, `vertexCount: I64`, `indexed: Bool` (`false` = sequential indices generated), `mode: I64` (glTF primitive mode, default `4` triangles), `material: ?I64`, `Attribute(semantic) -> ?GltfAttribute`.
- `GltfAttribute`: `semantic: String`, `componentCount: I64`, `values: List[F32]` (`count * componentCount` values; all supported attribute types unpack to F32, with normalized integer conversion).
- `GltfMaterial`: `name: String`, `baseColorFactor: List[F32]` (4 RGBA floats, default `[1,1,1,1]`), `metallicFactor: F32` (default `1`), `roughnessFactor: F32` (default `1`), `baseColorTexture: ?I64`, `normalTexture: ?I64`, `doubleSided: Bool`.
- `GltfTexture`: `name: String`, `source: ?I64`, `sampler: ?I64`.
- `GltfImage`: `name: String`, `mimeType: String`, `uri: String` (original URI, or `""` for bufferView images), `bytes: List[U8]` (raw decoded payload; image codec decoding is left to `png`/`image`).
- Constants: `VERSION`, component type constants (`COMPONENT_UNSIGNED_BYTE`, `COMPONENT_UNSIGNED_SHORT`, `COMPONENT_UNSIGNED_INT`, `COMPONENT_FLOAT`), primitive modes (`MODE_POINTS` .. `MODE_TRIANGLE_FAN`), and default limit constants.

#### Limits and validation

`Limits.Default()` returns:

| Field | Default | Meaning |
| :--- | ---: | :--- |
| `maxBytes` | `67_108_864` (64 MiB) | Maximum input document size **and** maximum cumulative decoded buffer + image bytes. |
| `maxNodes` | `4096` | Maximum entries in `nodes`. |
| `maxDepth` | `128` | Maximum node hierarchy depth (root nodes are depth 1). |
| `maxVertices` | `1_000_000` | Maximum total decoded vertices across all primitives. |
| `maxIndices` | `3_000_000` | Maximum total indices across all primitives (including generated indices for non-indexed primitives). |

`Limits.Validate() -> Unit ! GltfError` rejects non-positive fields; every `Load*` entry point validates limits first. Custom limits are supported:

```lin
let limits = gltf.Limits{ maxBytes: 16 * 1024 * 1024; maxNodes: 512; maxDepth: 32; maxVertices: 200_000; maxIndices: 600_000 }
```

#### Errors

`GltfErrorKind`: `Parse` (malformed JSON/GLB container), `InvalidFormat` (semantic glTF violation such as bad stride/type/cycle/limits config), `OutOfBounds` (index/offset/accessor/index-value bounds), `Unsupported` (valid but out-of-MVP feature such as sparse accessors, required extensions, unsupported component/accessor types), `LimitExceeded`, and `Io` (missing/invalid external resource callback).

### Output Conventions

- **Column-major matrices**: 16 `F32` values, `m[col * 4 + row]`; translation in `m[12..14]`; `worldMatrix = parent.worldMatrix * localMatrix`.
- **Quaternions**: glTF order `(x, y, z, w)`, normalized before building the rotation matrix; zero-length quaternions are rejected.
- **Vertex attributes**: all decoded to tightly packed `F32`; unsigned 8-bit/16-bit integer attributes with `normalized: true` are scaled by `255` or `65535` (`UNSIGNED_INT` with `normalized: true` is rejected per glTF 2.0 §3.6.2.2).
- **Indices**: tightly packed `U32`; every index is validated against the primitive's vertex count. A primitive without `indices` gets `[0, 1, ..., vertexCount - 1]` and `indexed == false`.
- **Images**: bytes are returned as stored/decoded from base64 or bufferView; `gltf` does not decode PNG/JPEG/WebP pixels (combine with the pure-Lin `png`/`image` packages).
- **Materials**: omitted fields use glTF defaults (`baseColorFactor [1,1,1,1]`, `metallicFactor 1`, `roughnessFactor 1`, `doubleSided false`).

### Known Limitations (v0.1 explicit non-goals)

- **Draco compression** (`KHR_draco_mesh_compression` / required Draco extensions) is unsupported and rejected if listed in `extensionsRequired`.
- **KTX2 / BasisU** compressed textures are unsupported (no transcoding; required extensions are rejected).
- **Skinning and skeletal animation** are not implemented: `skins`, `inverseBindMatrices`, joint matrices, and animations are not extracted or applied; only static node/mesh transforms are resolved.
- **Morph targets** (`primitive.targets`, morph weights) are not applied/decoded.
- **Sparse accessors** are rejected with `.Unsupported`.
- **Signed accessor component types** (`BYTE`, `SHORT`) and matrix types `MAT2`/`MAT3` are rejected with `.Unsupported`; only U8/U16/U32/F32 and `SCALAR`/`VEC2`/`VEC3`/`VEC4`/`MAT4` are supported.
- **No glTF 1.0, no animation/skinning, no camera/light extraction, no texture sampler metadata objects, no image codec decoding, no file I/O**; external URIs must be resolved by the caller callback.
- **Primitive modes**: modes 0..6 are preserved and decoded generically; triangle-strip/fan conversion is the renderer's responsibility.
- **Extensions**: optional extensions are ignored; unknown `extensionsRequired` entries are rejected.

### Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
```

The package contains no `std.ffi` / `@Extern` / `@Link`, no path dependencies, and only uses `std`/`core`. All `std.json` usage is confined to `src/json_fields.lin` and `src/json_extract.lin`.

### License

Apache-2.0. See [LICENSE](./LICENSE).

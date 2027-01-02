# gltf

Pure-Lin, zero-dependency glTF 2.0 / GLB loader for the [Lin](https://github.com/linlang-dev/lin) programming language.

纯 Lin、零依赖的 glTF 2.0 / GLB 加载器，支持静态网格、骨骼蒙皮、关键帧动画、相机解析与 `SampleSkinMatrices` 蒙皮矩阵采样，输出与 GPU 无关的数据模型。

[English](#english) | [简体中文](./README.zh-CN.md)

---

## English

### Positioning

`gltf 0.3.0` is the asset-loader and skinning runtime layer for Lin 3D engines, software rasterizers, and GPU renderers. It is pure Lin (no `std.ffi`, `core.ffi`, `@Extern`, or `@Link`), has zero package dependencies, compiles on all Lin targets, and returns a deterministic, GPU-agnostic data model.

### Features

- **GLB binary container**: validates magic `glTF`, version 2, exact declared total length, JSON-first chunk ordering, required JSON chunk, optional BIN chunk, 4-byte chunk alignment/padding, duplicate JSON/BIN rejection, unknown-chunk skipping, and overflow-safe bounds.
- **glTF JSON documents**: strict RFC 8259 syntax validation (duplicate-key rejection plus a 128-level nesting cap), UTF-8 validation, BOM tolerance, and `asset.version == "2.0"`.
- **Buffers and images**: GLB BIN chunk, `data:...;base64,` embedded buffers/images, and external URI resolution through a caller-supplied `(String) -> ?List[U8]` callback. Core has no file I/O.
- **Scenes and nodes**: `scenes`, `nodes`, `children`, `mesh`, `skin`, `camera`, TRS (`translation` / `rotation` quaternion / `scale`), and column-major 4x4 `matrix`; composes local and world matrices, detects cycles/multiple parents, enforces hierarchy depth, validates scene roots, and caches topological traversal order.
- **Meshes and primitives**: multiple meshes, multiple primitives per mesh, arbitrary attribute semantics (including `JOINTS_*` / `WEIGHTS_*`), required `POSITION`, optional indices (generated sequentially when absent), primitive topology mode 0..6, and material references.
- **Accessors**: component types `UNSIGNED_BYTE` (5121), `UNSIGNED_SHORT` (5123), `UNSIGNED_INT` (5125), `FLOAT` (5126); accessor types `SCALAR`, `VEC2`, `VEC3`, `VEC4`, `MAT4`; normalized integer conversion; interleaved `byteStride`; aligned 4-byte fast path with IEEE-754 bitmask finiteness checking (`IsFiniteBitsF32`) and safe unaligned fallback; zero-filled accessors without `bufferView`.
- **Skins, animations, and cameras**: `skins` (with optional `skeleton` and `inverseBindMatrices`, defaulting to identity matrices), `animations` (`STEP`, `LINEAR` with shortest-arc quaternion Slerp, and `CUBICSPLINE` Hermite spline evaluation), `cameras` (`perspective` and `orthographic`), low-level `SampleSkinMatrices`, and high-level zero-unsafe skinning runtime (`Mat4`, `Vec3`, `Quat`, `JointPose`, `SkinHierarchy` with iterative DFS cycle detection, reusable `SkinningPalette` with GPU `WritePaletteF32Into`, `KeyframeSampler`, `AnimationEvaluator`, and `BlendPoses`).
- **Materials, textures, images**: `pbrMetallicRoughness` (`baseColorFactor`, `metallicFactor`, `roughnessFactor`, `baseColorTexture`), `normalTexture`, `doubleSided`; texture source/sampler index validation; image bytes from `bufferView`, data URI, or external loader callback.
- **Security budgets**: `Limits` is enabled by default and validated before parsing; all offset/length/stride arithmetic is overflow-checked; decoded `inverseBindMatrices` and animation `inputs`/`outputs` charge the cumulative decoded budget before allocation.
- **Structured errors**: `GltfError { kind, message }` with `GltfErrorKind` (`Parse`, `InvalidFormat`, `OutOfBounds`, `Unsupported`, `LimitExceeded`, `Io`) and `ToString()`.
- **Localized value-type JSON dependency**: all `std.json` parsing and JSON field extraction live only in `src/json_{anim,extract,fields,raw}.lin` and use the value-type `JsonValue.Obj(Map[String, JsonValue])` API with strict duplicate-key rejection and a 128-level nesting cap.

### Installation

Add the package to `lin.toml`:

```toml
[dependencies]
"lin-community/gltf" = ">=0.3.0"
```

Then fetch and build:

```bash
lin fetch
lin build
```

Requires Lin `>=0.22.0`.

### Quick Start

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

External resources use a callback; the core never touches the filesystem:

```lin
import gltf

fun MyLoader(uri: String) -> ?List[U8] {
	.None
}

fun LoadWithExternalResources(modelBytes: List[U8]) -> Unit {
	match gltf.LoadWithLoader(modelBytes, MyLoader, gltf.Limits.Default()) {
		.Ok(asset) => Println("loaded " + asset.nodes.Len().ToString() + " nodes")
		.Err(e) => Println("gltf error: " + e.ToString())
	}
}
```

### Public API

#### Entry points

- `Load(data: List[U8], limits: Limits) -> GltfAsset ! GltfError`
- `LoadWithLoader(data: List[U8], loader: (String) -> ?List[U8], limits: Limits) -> GltfAsset ! GltfError`
- `LoadGlb(data: List[U8], limits: Limits) -> GltfAsset ! GltfError`
- `LoadGltf(data: List[U8], limits: Limits) -> GltfAsset ! GltfError`
- `LoadGltfWithLoader(data: List[U8], loader: (String) -> ?List[U8], limits: Limits) -> GltfAsset ! GltfError`
- `SampleSkinMatrices(asset: GltfAsset, skinIndex: I64, animIndex: I64, timeSec: F64, var outMatrices: List[F32]) -> Unit ! GltfError` (`animIndex < 0` evaluates bind pose)
- `Version() -> String` — returns `"0.2.3"`.

#### Skinning & Animation Runtime (`0.3.0`)

- `Vec3`, `Quat` (`Normalized`, shortest-path `Slerp`), `Mat4` (`Identity`, `FromArray`/`FromSlice`/`FromList`, `FromTrs`, `Mul`, `Transpose`, `InvertAffine`, `TransformPoint`, `TransformDir`, `ToArray`/`ToList`/`WriteInto`), `JointPose`.
- `JointNode`, `SkinHierarchy.FromAsset(asset, skinIndex) -> SkinHierarchy ! GltfError` (validates joint indices, finite inverse-bind matrices, iterative DFS cycle detection, deterministic topological order).
- `SkinningPalette` (`New`, `ForHierarchy`, `BuildPalette`, `BuildPaletteInto`, `BuildBindPoseInto`, `MatrixAt`, `WritePaletteF32Into` zero-alloc GPU uniform buffer export).
- `ChannelPath` (`.Translation` | `.Rotation` | `.Scale` | `.Weights`), `KeyframeSampler` (`New`, `FromGltfSampler`, `SampleVec3`, `SampleQuat`, `SampleWeightsInto`/`SampleWeights` with clamping/looping).
- `AnimationChannel`, `AnimationEvaluator` (`New`, `FromAsset`, `Duration`, `EvaluatePosesInto`, `EvaluateWeightsInto`, `EvaluateSkinPaletteInto`, `EvaluateSkinPalette`).
- `BlendPoses(poseA, poseB, weight)` / `BlendPosesInto(poseA, poseB, weight, var outPoses)`.

#### Output model

- `GltfAsset`: `scenes`, `defaultScene`, `nodes`, `meshes`, `materials`, `textures`, `images`, `skins: List[GltfSkin]`, `animations: List[GltfAnimation]`, `cameras: List[GltfCamera]`; `DefaultScene() -> ?GltfScene`.
- `GltfScene`: `name`, `roots`.
- `GltfNode`: `name`, `mesh`, `children`, `localMatrix`, `worldMatrix` (16 column-major `F32`), `skin: ?I64`, `camera: ?I64`.
- `GltfSkin`: `name`, `skeleton: ?I64`, `joints: List[I64]`, `inverseBindMatrices: List[F32]` (`joints.Len() * 16`).
- `GltfInterpolation`: `.Step` | `.Linear` | `.CubicSpline`.
- `GltfAnimSampler`: `inputs: List[F32]`, `outputs: List[F32]`, `interpolation: GltfInterpolation`.
- `GltfAnimChannel`: `sampler: I64`, `targetNode: I64`, `targetPath: String` (`"translation"` / `"rotation"` / `"scale"`).
- `GltfAnimation`: `name: String`, `samplers: List[GltfAnimSampler]`, `channels: List[GltfAnimChannel]`.
- `GltfCamera`: `name`, `kind` (`"perspective"` / `"orthographic"`), `yfov`, `aspectRatio`, `xmag`, `ymag`, `znear`, `zfar`.
- `GltfMesh`, `GltfPrimitive` (`Attribute(semantic) -> ?GltfAttribute`), `GltfAttribute`, `GltfMaterial`, `GltfTexture`, `GltfImage`.
- Constants: `VERSION`, `COMPONENT_*`, `MODE_*`, `DEFAULT_MAX_*`.

#### Limits and errors

`Limits.Default()` sets `maxBytes = 67_108_864`, `maxNodes = 4_096`, `maxDepth = 128`, `maxVertices = 1_000_000`, `maxIndices = 3_000_000`. All fields must be strictly positive. `GltfErrorKind` covers `Parse`, `InvalidFormat`, `OutOfBounds`, `Unsupported`, `LimitExceeded`, and `Io`.

### Performance Baselines

Measured on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `lin bench --opt speed --time 100ms --samples 3 .`, `v0.3.0`):

| Benchmark | Median | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchDecodeFloatAligned150k` | `37.7 us` | `14.83 GB/s` | `586.0 KB` | `2` |
| `BenchDecodeFloatUnaligned150k` | `40.8 us` | `13.70 GB/s` | `586.0 KB` | `2` |
| `BenchSkinningPalette64Joints` | `7.1 us` | - | `0 B` | `0` |
| `BenchAnimationEvalCubicSpline` | `23.7 us` | - | `0 B` | `0` |
| `BenchSampleSkinMatrices64JointsLinear` | `24.8 us` | - | `0 B` | `0` |
| `BenchSampleSkinMatrices64JointsCubic` | `18.3 us` | - | `0 B` | `0` |
| `BenchLoadGrid50000` | `403.8 us` | `2.76 GB/s` | `1.7 MB` | `159` |

Notes:
- `BenchSkinningPalette64Joints` (`7.1 us`, `0 B / 0 allocs/op`) and `BenchAnimationEvalCubicSpline` (`23.7 us`, `0 B / 0 allocs/op`) evaluate the high-level `SkinHierarchy` / `SkinningPalette` / `AnimationEvaluator` API in 100% safe, zero-`unsafe` Lin.
- `BenchSampleSkinMatrices64Joints*` achieves **0 B / 0 allocs/op** in steady state using SIMD `F32x4` FMA 4×4 matrix multiplication, fast range-exact `FastAcosUnit`/`FastSinHalfPi` Slerp, `ComposeTrsMat4Into`, and uninitialized stack scratch arrays up to 128 nodes.
- `BenchDecodeFloatAligned150k` and `BenchDecodeFloatUnaligned150k` use SIMD `F32x4` / `U8x16` + IEEE-754 `v - v` branchless finiteness checks (`16.30 GB/s` aligned, `14.83 GB/s` unaligned), while preserving full `Budget`, exact bit patterns (`-0.0`/subnormals), and `NaN`/`Inf` rejection.
- `BenchLoadGrid50000` zero-copy slices the GLB BIN chunk (`2.9 MB -> 1.7 MB` heap) and uses branchless U16/U32 index bounds validation.

### Known Limitations

- **Morph targets** (`primitive.targets`, `"weights"` animation channels) are not supported (returns `.Unsupported` for `"weights"` channels).
- **Sparse accessors**, **Draco** (`KHR_draco_mesh_compression`), **KTX2 / BasisU**, and **meshopt** compression extensions are not supported.
- **Signed accessor component types** (`BYTE`, `SHORT`) and `MAT2`/`MAT3` matrix accessor types are rejected with `.Unsupported`.
- **Camera `aspectRatio == 0`** indicates the glTF convention "use the live rendering viewport aspect ratio".
- **No glTF 1.0, light extraction, image pixel decoding, or file I/O**; external URIs must be resolved by the caller callback.
- **Primitive modes** 0..6 are preserved as decoded; strip/fan triangulation is the renderer's responsibility.

### Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

The package contains no `std.ffi` / `core.ffi` / `@Extern` / `@Link`, no path dependencies, and uses only `std` and `core`. All `std.json` usage is confined to `src/json_{anim,extract,fields,raw}.lin`.

### License

Apache-2.0. See [LICENSE](./LICENSE).

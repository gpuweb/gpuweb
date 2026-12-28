# Formatless Storage Textures

* Status: [Draft](README.md#status-draft)
* Created: 2026-12-18
* Issue: [#4298](https://github.com/gpuweb/gpuweb/issues/4298)
* Spec PR: [#11113](https://github.com/gpuweb/gpuweb/pull/11113)

Previous discussions:

* [Issue #4298 — Native support investigation and initial proposal](https://github.com/gpuweb/gpuweb/issues/4298#issuecomment-6187843562)
* [2026 F2F Presentation Slides](https://docs.google.com/presentation/d/1lgrH5pl-jHu4SNfnRkHdQBprcPkDDUxRor_ovyy8QGs)
* [GPU Web WG 2026-12-09 Meeting Minutes (WebIDL design consensus)](https://github.com/gpuweb/gpuweb/wiki/GPU-Web-2026%E2%80%9012%E2%80%9009#webgpu--wgsl-support-formatless-storage-texture-pr-11113)

## Motivation

Currently, WebGPU and WGSL require an exact `GPUTextureFormat` (such as `rgba8unorm`) to be hard-coded in both WGSL storage texture declarations (`texture_storage_2d<rgba8unorm, write>`) and `GPUStorageTextureBindingLayout`. Even when a shader only reads or writes `vec4<f32>`, `vec4<i32>`, or `vec4<u32>` values and does not depend on the underlying texel encoding, applications that operate on multiple storage texture formats must:

* Generate and compile separate shader modules per texture format.
* Create separate bind group layouts and compute/render pipelines per format combination.
* Incur additional shader translation, pipeline compilation, and cold-start overhead, as well as porting friction from HLSL, Metal, and modern Vulkan.

This proposal addresses both the shader authoring ergonomics and pipeline-sharing needs through two orthogonal pieces:

1. A **WGSL language extension** (`formatless_storage_texture`) allowing storage texture types to be parameterized by a scalar component type (`f32`, `i32`, or `u32`, including type aliases) instead of an explicit texel format. Such shaders work with compatible **exact-format** `storageTexture` binding layouts without requiring any optional WebGPU device feature.
2. An **optional WebGPU feature** (`"formatless-storage-textures"`) allowing **formatless** `storageTexture` binding layouts parameterized by `componentType` (`"float"`, `"sint"`, or `"uint"`) instead of `format`, enabling a single pipeline and bind group layout to be bound to texture views of different compatible formats without format-dependent pipeline compilation.

## Investigation of Native Support

### Graphics API Formatless Support

Modern native graphics APIs provide native support for formatless storage texture access, while OpenGL ES does not support full formatless read/write access:

| Graphics API | Formatless shader syntax | Pipeline/program creation without exact format | Notes |
| --- | --- | --- | --- |
| D3D12 | `Texture*<T>` / `RWTexture*<T>`<br>For the proposed component types, `T` = `float4`, `int4`, or `uint4` | Yes; PSO compiled before binding | Ordinary typed-view/load/store capabilities apply; no separate formatless flag |
| D3D11 | Same HLSL forms and `T` as D3D12 | Yes; shaders compiled before binding | Older devices have narrower typed UAV-load support |
| Metal | `texture*<T, access>`<br>For the proposed component types, `T` = `float`, `int`, or `uint` | Yes; pipeline state created before binding | Ordinary pixel-format capabilities and read-write tiers apply |
| Vulkan | SPIR-V `Image Format = Unknown`, declaring `StorageImageReadWithoutFormat` and/or `StorageImageWriteWithoutFormat` capabilities | Yes, with without-format support | Vulkan 1.3 / `VK_KHR_format_feature_flags2` per-format read/write-without-format bits, or enabled legacy `shaderStorageImageReadWithoutFormat` / `shaderStorageImageWriteWithoutFormat` for applicable formats |
| OpenGL | Image types without `layout(format)`<br>Requires `GL_EXT_shader_image_load_formatted` for read/read-write | Yes, for supported access modes | |
| OpenGL ES | Unavailable for loads; ESSL 3.10–3.20 requires `layout(format)` for image loads (write-only formatless image stores are permitted in ESSL 3.10+) | No for general read/write; exact-format shader required for loads | WGSL formatless shaders with exact-format binding layouts can still be specialized at pipeline creation time |

#### D3D12, D3D11, and Metal

For D3D and Metal devices, every supported **(storage texture format, access mode)** pair can be used without specifying an exact texture format in the shader:

* HLSL and MSL texture declarations **have no parameter for an exact texture format** (`DXGI_FORMAT` or `MTLPixelFormat`). They specify the shader-visible numeric component type (floating-point, signed integer, or unsigned integer); the exact format is provided only at binding time through the native resource/view APIs.
* The HLSL [typed UAV loads documentation](https://learn.microsoft.com/en-us/windows/win32/direct3d12/typed-unordered-access-view-loads#using-unorm-and-snorm-typed-uav-loads-from-hlsl) states that *"When using typed UAV loads to read from a UNORM or SNORM resource, you must properly declare the element type of the HLSL object to be unorm or snorm."* Confirmation from the HLSL team and testing on Intel/NVIDIA GPUs and WARP with CPU/GPU validation layers enabled showed that the `unorm` and `snorm` qualifiers **can be safely omitted** when loading UNORM/SNORM texture formats.

#### Vulkan

For Vulkan, SPIR-V capabilities and device features/extensions must be considered separately:

* **SPIR-V capabilities**: Using a formatless storage image in SPIR-V sets `Image Format = Unknown` in `OpTypeImage` and requires declaring `StorageImageReadWithoutFormat` for reads, `StorageImageWriteWithoutFormat` for writes, and both for read-write access.
  * `StorageImageReadWithoutFormat` requires either the `shaderStorageImageReadWithoutFormat` device feature or `VK_KHR_format_feature_flags2` (core in Vulkan 1.3).
  * `StorageImageWriteWithoutFormat` requires either the `shaderStorageImageWriteWithoutFormat` device feature or `VK_KHR_format_feature_flags2` (core in Vulkan 1.3).
* **Legacy path (`shaderStorageImageReadWithoutFormat` / `shaderStorageImageWriteWithoutFormat`)**:
  * Must be enabled at Vulkan device creation.
  * Applies to Vulkan's fixed [storage without format list](https://docs.vulkan.org/spec/latest/chapters/formats.html#formats-without-shader-storage-format), which covers all WebGPU storage texture formats **except `bgra8unorm`**.
  * Many devices do not advertise `shaderStorageImageReadWithoutFormat` globally, yet provide sufficient formatless read support via the modern per-format path.
* **Modern path (`VK_KHR_format_feature_flags2`, core in Vulkan 1.3)**:
  * Queried and enabled on Vulkan 1.2 or older without needing to enable `shaderStorageImageReadWithoutFormat` or `shaderStorageImageWriteWithoutFormat`.
  * Per-format support is queried with [`vkGetPhysicalDeviceFormatProperties2`](https://docs.vulkan.org/refpages/latest/refpages/source/vkGetPhysicalDeviceFormatProperties2.html) chaining [`VkFormatProperties3`](https://docs.vulkan.org/refpages/latest/refpages/source/VkFormatProperties3.html) (`VK_FORMAT_FEATURE_2_STORAGE_READ_WITHOUT_FORMAT_BIT` and `VK_FORMAT_FEATURE_2_STORAGE_WRITE_WITHOUT_FORMAT_BIT`). Enabling the extension alone does not guarantee support for any particular format.
  * Per the Vulkan specification, any device supporting `shaderStorageImageReadWithoutFormat` / `shaderStorageImageWriteWithoutFormat` must also report the corresponding `VK_FORMAT_FEATURE_2_STORAGE_*_WITHOUT_FORMAT_BIT` for every storage-capable format in the fixed storage-without-format list.

### Device Coverage

#### Metal and D3D Devices

All Metal and D3D devices already support formatless read/write access for all texture formats that support storage texture usage.

#### Vulkan Devices

Both the legacy and modern Vulkan paths can provide formatless support for WebGPU storage textures. Many Vulkan devices — notably Intel GPUs up to Gfx12.0 on Linux — do not support the legacy `shaderStorageImageReadWithoutFormat` feature, but do support formatless read and read-write access for most or all WebGPU storage texture formats via the modern per-format path. Write-only access has even wider coverage.

* **Legacy path coverage**:
  * `shaderStorageImageWriteWithoutFormat` is widely supported on Vulkan devices meeting base WebGPU requirements: `gpuinfo-vulkan-query` reports that requiring it loses only 13 (and partially 6) out of 1,601 device names, including Mali-G610 and V3D/VeriSilicon devices.
  * `shaderStorageImageReadWithoutFormat` is supported on most AMD GPUs, modern NVIDIA GPUs (since GeForce GTX 1050 and GTX 830M), most Adreno GPUs since Adreno 610, and Mali GPUs, but `gpuinfo-vulkan-query` reports that requiring it **loses 270 further device names (and partially 12)** beyond write-only — including **all Intel GPU models up to Gfx12.0** (such as UHD Graphics 770 and Iris(R) Xe Graphics (TGL GT2)) on Linux, Adreno 504–540, and older NVIDIA devices up to GTX TITAN.
* **Modern path coverage (`VK_KHR_format_feature_flags2` / Vulkan 1.3+)**:
  * Support rate among devices reported over a 1-year window in the Vulkan gpuinfo database:

    | Platform | Vulkan 1.1 | Vulkan 1.2 | Vulkan 1.3+ |
    | --- | ---: | ---: | ---: |
    | Windows | 0 of 36 (0%) | 4 of 73 (5.5%) | all 380 |
    | Linux | 0 of 2 (0%) | 23 of 28 (82.1%) | all 278 |
    | Android | 10 of 76 (13.2%) | 0 of 1 (0%) | all 125 |

  * In Mesa's Intel Linux driver ([`isl_format.c`](https://gitlab.freedesktop.org/mesa/mesa/-/blob/3281a69a8bfd9f997e91c15ed0e6290cae12dd32/src/intel/isl/isl_format.c#L91)):
    * Formatless **write access** is supported for all WebGPU storage texture formats since Gfx7.0.
    * Formatless **read/read-write access** on Intel Gfx11/12.0 covers all WebGPU read-only and read-write storage texture formats **except `rgb10a2uint`, `rgb10a2unorm`, and `rg11b10ufloat`**.
    * Intel Gfx12.5+ supports formatless read/read-write access for all WebGPU storage texture formats.
* **Consideration of `bgra8unorm`**:
  * Vulkan provides native formatless access for `bgra8unorm` **only via the modern path**, because `bgra8unorm` is not in Vulkan's legacy [storage without format list](https://docs.vulkan.org/spec/latest/chapters/formats.html#formats-without-shader-storage-format).
  * However, native `bgra8unorm` write-only formatless access is widely supported when the modern path is available:
    * Mesa supports `bgra8unorm` formatless writes on Intel Linux since Gfx7 (formatless reads since Gfx12.5).
    * In the Vulkan gpuinfo database, **all** reports that are WebGPU-capable, `bgra8unorm-storage`-capable, and report per-format formatless support advertise `bgra8unorm` formatless write support — including:
      * Linux: Intel HD Graphics 520/630, Intel Arc A770, AMD Radeon 660M, AMD Radeon RX 480, NVIDIA GeForce 840M, NVIDIA GeForce GTX 980, Qualcomm Adreno 690, ARM Mali-G610.
      * Windows: Intel HD Graphics 520, Intel UHD Graphics 770, AMD Radeon 780M, AMD Radeon RX 9070 XT, NVIDIA GeForce GTX 960M, NVIDIA GeForce GT 1030.
      * Android: Qualcomm Adreno 660, ARM Mali-G52, Samsung Xclipse 940.
  * When native formatless support is available on Vulkan, binding a `VK_FORMAT_B8G8R8A8_UNORM` image view directly with a formatless SPIR-V shader avoids needing an `RGBA8Unorm` image view / R-B channel swizzle workaround.

### Storage Texture Format and Access Summary

WebGPU defines 40 storage-capable texture formats across base WebGPU, Core, texture format tiers, and `bgra8unorm-storage`:

| Formats | Count | Write-only | Read-only | Read-write | Formatless support (`"formatless-storage-textures"`) |
| --- | ---: | --- | --- | --- | --- |
| `r32{uint,sint,float}` | 3 | Base | Base | Base | All enabled accesses |
| `rgba8{unorm,uint,sint}`, `rgba16{uint,sint,float}`, `rgba32{uint,sint,float}` | 9 | Base | Base | Tier 2 | All enabled accesses |
| `rgba8snorm` | 1 | Base | Base | — | All enabled accesses |
| `rg32{uint,sint,float}` | 3 | Core | Core | — | All enabled accesses |
| `r8{unorm,uint,sint}`, `r16{uint,sint,float}` | 6 | Tier 1 | Tier 1 | Tier 2 | All enabled accesses |
| `r8snorm`, `rg8{unorm,snorm,uint,sint}`, `rg16{uint,sint,float}`, `{r,rg,rgba}16{unorm,snorm}` | 14 | Tier 1 | Tier 1 | — | All enabled accesses |
| `rgb10a2uint`, `rgb10a2unorm`, `rg11b10ufloat` | 3 | Tier 1 | Tier 1 | — | Write-only (with Tier 1); **read-only unsupported for formatless** |
| `bgra8unorm` | 1 | `bgra8unorm-storage` | — | — | Write-only (with `bgra8unorm-storage`) |

Excluding formatless `read-only` access for `rgb10a2uint`, `rgb10a2unorm`, and `rg11b10ufloat` allows Intel Gfx11/12.0 and comparable GPUs to expose `"formatless-storage-textures"` alongside `"texture-formats-tier1"` while keeping exact-format `read-only` access for those three packed formats unchanged.

## WGSL Specification Changes

### Language Extension

Add a new WGSL **language extension** (exposed in `navigator.gpu.wgslLanguageFeatures`, usable with an optional `requires` directive — not an `enable` extension):

| WGSL language extension | Description |
| --- | --- |
| `formatless_storage_texture` | Supports formatless storage texture types, where a storage texture is parameterized by a type expression denoting `f32`, `i32`, or `u32` instead of an explicit texel format. |

* `formatless_storage_texture` is independent of the optional WebGPU `"formatless-storage-textures"` device feature. When supported by the implementation, formatless storage texture types are available in WGSL without requiring an `enable` directive or `"formatless-storage-textures"`, and `requires formatless_storage_texture;` may be used to assert support.
* `read` and `read_write` storage texture access modes remain independently governed by the `readonly_and_readwrite_storage_textures` language extension.

### Storage Texture Types

Extend the four storage texture type constructors to accept either a texel format enumerant or a scalar component type:

| Type | Dimensionality | Arrayed |
| --- | --- | --- |
| `texture_storage_1d<FormatOrComponentType, Access>` | 1D | No |
| `texture_storage_2d<FormatOrComponentType, Access>` | 2D | No |
| `texture_storage_2d_array<FormatOrComponentType, Access>` | 2D | Yes |
| `texture_storage_3d<FormatOrComponentType, Access>` | 3D | No |

* *FormatOrComponentType* must be either:
  * An enumerant for one of the texel formats for storage textures — defining an **exact-format storage texture**, whose format determines the conversion function; or
  * If the `formatless_storage_texture` language extension is supported, a type expression denoting `f32`, `i32`, or `u32` (type aliases for these scalar types are allowed) — defining a **formatless storage texture**, where the scalar type specifies the shader component type and the bound texture view determines the texel format and its conversion function.
* *Access* must still be an enumerant for one of the access modes (`read`, `write`, or `read_write`).
* Define the **storage texture component type** as:
  * The scalar type of the corresponding shader value in the Texel Formats for Storage Textures table for an exact-format storage texture; or
  * Its scalar type parameter for a formatless storage texture.

### Resource Layout Compatibility

Update the WGSL resource-to-WebGPU-binding compatibility table to distinguish exact-format and formatless storage texture types, allowing formatless or exact-format `storageTexture` binding layouts to bind to formatless WGSL storage texture types, while only exact-format `storageTexture` binding layouts can bind to exact-format storage texture types.

### Texture Built-in Function Overloads

Extend the storage texture overloads of `textureDimensions`, `textureLoad`, `textureNumLayers`, and `textureStore` so that `F` may be a texel format, `f32`, `i32`, or `u32`, and `CF` is the **storage texture component type** for `F`:

| Parameterization | Overload |
| --- | --- |
| `F` is a texel format, `f32`, `i32`, or `u32`; `A` is an access mode | `@must_use fn textureDimensions(t: texture_storage_1d<F, A>) -> u32`<br>`@must_use fn textureDimensions(t: texture_storage_2d<F, A>) -> vec2<u32>`<br>`@must_use fn textureDimensions(t: texture_storage_2d_array<F, A>) -> vec2<u32>`<br>`@must_use fn textureDimensions(t: texture_storage_3d<F, A>) -> vec3<u32>` |
| `F` is a texel format, `f32`, `i32`, or `u32`; `A` is an access mode | `@must_use fn textureNumLayers(t: texture_storage_2d_array<F, A>) -> u32` |
| `C` is `i32` or `u32`; `A` is `i32` or `u32`; `AM` is `read` or `read_write`; `F` is a texel format, `f32`, `i32`, or `u32`; `CF` is the storage texture component type for `F` | `@must_use fn textureLoad(t: texture_storage_1d<F, AM>, coords: C) -> vec4<CF>`<br>`@must_use fn textureLoad(t: texture_storage_2d<F, AM>, coords: vec2<C>) -> vec4<CF>`<br>`@must_use fn textureLoad(t: texture_storage_2d_array<F, AM>, coords: vec2<C>, array_index: A) -> vec4<CF>`<br>`@must_use fn textureLoad(t: texture_storage_3d<F, AM>, coords: vec3<C>) -> vec4<CF>` |
| `F` is a texel format, `f32`, `i32`, or `u32`; `C` is `i32` or `u32`; `A` is `i32` or `u32`; `AM` is `write` or `read_write`; `CF` is the storage texture component type for `F` | `fn textureStore(t: texture_storage_1d<F, AM>, coords: C, value: vec4<CF>)`<br>`fn textureStore(t: texture_storage_2d<F, AM>, coords: vec2<C>, value: vec4<CF>)`<br>`fn textureStore(t: texture_storage_2d_array<F, AM>, coords: vec2<C>, array_index: A, value: vec4<CF>)`<br>`fn textureStore(t: texture_storage_3d<F, AM>, coords: vec3<C>, value: vec4<CF>)` |

## WebGPU API Changes

### Feature

Add `"formatless-storage-textures"` to `GPUFeatureName`:

```webidl
partial enum GPUFeatureName {
    "formatless-storage-textures",
};
```

When `"formatless-storage-textures"` is enabled on a device:

* Allows using formatless `storageTexture` binding members in `GPUDevice.createBindGroupLayout()`.
* Allows binding compatible `GPUTextureView`s to those entries in `GPUDevice.createBindGroup()`, according to the `STORAGE_BINDING` columns of the Plain Color Formats table.

Note that support for the WGSL `formatless_storage_texture` language extension is independent of the `"formatless-storage-textures"` WebGPU feature. When an implementation supports `formatless_storage_texture`, formatless storage texture variables work with compatible exact-format `storageTexture` binding layouts — including via default pipeline layout merging across stages — regardless of whether `"formatless-storage-textures"` is supported or enabled.

### `GPUTextureComponentType` and `GPUStorageTextureBindingLayout`

Add the `GPUTextureComponentType` enum, make `GPUStorageTextureBindingLayout.format` optional, and add an optional `componentType` member:

```webidl
enum GPUTextureComponentType {
    "float",
    "sint",
    "uint",
};

dictionary GPUStorageTextureBindingLayout {
    GPUStorageTextureAccess access = "write-only";
    GPUTextureFormat format;
    GPUTextureComponentType componentType;
    GPUTextureViewDimension viewDimension = "2d";
};
```

* Exactly one of `format` and `componentType` must be provided; otherwise `createBindGroupLayout()` throws a `TypeError`.
  * An **exact-format storage texture binding layout** has `format` provided and `componentType` not provided.
  * A **formatless storage texture binding layout** has `componentType` provided and `format` not provided.
* The **texture component type** of a storage-capable `GPUTextureFormat` is the `GPUTextureComponentType` corresponding to the scalar type of its corresponding shader value in WGSL's Texel Formats for Storage Textures table:

  | `GPUTextureComponentType` | WGSL shader component type |
  | --- | --- |
  | `"float"` | `f32` |
  | `"sint"` | `i32` |
  | `"uint"` | `u32` |

#### Note on Choosing the WebIDL Representation

The working group considered three WebIDL shapes ([2026-12-09 meeting](https://github.com/gpuweb/gpuweb/wiki/GPU-Web-2026%E2%80%9012%E2%80%9009#webgpu--wgsl-support-formatless-storage-texture-pr-11113)):

1. Adding a separate `formatlessStorageTexture` binding member on `GPUBindGroupLayoutEntry`.
2. Overloading `storageTexture.format` via a union `(GPUTextureFormat or GPUTextureComponentType)` or adding component types directly to `GPUTextureFormat`.
3. Making `storageTexture.format` optional and adding an optional `storageTexture.componentType` member on `GPUStorageTextureBindingLayout`, requiring exactly one of the two.

Option (3) was selected: it avoids introducing a parallel binding kind, avoids polluting `GPUTextureFormat` everywhere else in the API, reads clearly (`componentType: "float"` rather than `format: "float"`), and maps cleanly to C APIs (`webgpu.h`).

### `GPUDevice.createBindGroupLayout()` Validation

`createBindGroupLayout()` validates the `storageTexture` entries of the provided bind group layout descriptor, rejecting malformed `GPUStorageTextureBindingLayout`s or formatless storage texture binding layouts when `"formatless-storage-textures"` is not enabled.

* **Content timeline**: For each `entry` in `descriptor.entries`, if `entry.storageTexture` is provided:
  1. If `entry.storageTexture` is an exact-format storage texture binding layout (`format` provided, `componentType` omitted):
     * Validate texture format required features for `entry.storageTexture.format` on `this` (existing behavior).
  2. Otherwise, if `entry.storageTexture` is a formatless storage texture binding layout (`componentType` provided, `format` omitted):
     * If `"formatless-storage-textures"` is not enabled for `this`, throw a `TypeError`.
  3. Otherwise (neither `format` nor `componentType` is provided, or both are provided):
     * Throw a `TypeError`. (Throwing `TypeError` on missing `format` also preserves backwards-compatible synchronous error behavior with existing WebGPU implementations where `format` was `required` in WebIDL.)
* **Device timeline**:
  * The format storage-usage check applies only when `entry.storageTexture` is an exact-format storage texture binding layout (since only then is a texture format specified to validate).
  * All other existing storage texture layout rules (`viewDimension` must not be `"cube"` or `"cube-array"`, binding-member exclusivity, vertex-stage `read-only` visibility restriction, per-stage storage texture limits, binding index uniqueness/bounds, and layout equivalence) apply unchanged. In particular, an exact-format layout and a formatless layout are not equivalent.

### `GPUDevice.createBindGroup()` Validation

For a formatless storage texture binding layout, the format storage-usage check is deferred until `createBindGroup()`, when the format of the texture view being bound is known.

For a `storageTexture` layout entry, let `format` be `storageTextureView.[[descriptor]].format`:

* If `storageLayout` is a **formatless storage texture binding layout**:
  * `format` must support `GPUTextureUsage.STORAGE_BINDING` with `storageLayout.access` through a formatless storage texture binding layout, under the device's enabled features, according to the Plain Color Formats table.
  * The texture component type of `format` must equal `storageLayout.componentType`.
* If `storageLayout` is an **exact-format storage texture binding layout**:
  * `storageLayout.format` must equal `format` (unchanged).
* All existing view validation checks (`viewDimension` matching, `STORAGE_BINDING` usage, `mipLevelCount == 1`, default swizzle `"rgba"`, resource validity/device ownership, Compatibility Mode texture binding dimension, and pass-level writable resource aliasing) remain unchanged.

### Plain Color Formats Table Updates

Reuse the existing `STORAGE_BINDING` columns to also indicate support for formatless storage texture bindings, and explicitly exclude formatless read-only access for the three packed formats.

* When `"formatless-storage-textures"` is enabled, the `STORAGE_BINDING` columns of the Plain Color Formats table also specify support for binding a texture view with `STORAGE_BINDING` usage to a formatless storage texture binding layout, unless otherwise indicated.
* For `rgb10a2uint`, `rgb10a2unorm`, and `rg11b10ufloat`:
  * `write-only`: supported if `"texture-formats-tier1"` is enabled (for both exact-format and formatless layouts).
  * `read-only`: supported if `"texture-formats-tier1"` is enabled; **unsupported for formatless storage texture binding layouts**.
* For `bgra8unorm`:
  * `write-only`: supported if `"bgra8unorm-storage"` is enabled (for both exact-format and formatless layouts when `"formatless-storage-textures"` is enabled).

### Validating Shader Binding (Pipeline Creation)

Allow binding both exact-format and formatless `storageTexture` binding layout entries to a formatless storage texture WGSL variable, while only allowing exact-format `storageTexture` entries to bind to an exact-format WGSL variable.

For a `storageTexture` binding layout entry (`storageLayout`) matched against a statically used WGSL variable `variable` of type `texture_storage_*<T, A>`:

* View dimension (`1d`, `2d`, `2d-array`, `3d`) and access compatibility (`"write-only"` ↔ `write`, `"read-only"` ↔ `read`, `"read-write"` ↔ `read_write` or `write`) are validated as before.
* Format / component type matching:
  * If `storageLayout` is a **formatless storage texture binding layout**:
    * `variable` must have a formatless storage texture type.
    * `T` must be the WGSL scalar type corresponding to `storageLayout.componentType`.
  * If `storageLayout` is an **exact-format storage texture binding layout**:
    * If `variable` has a formatless storage texture type, `T` must be the WGSL scalar type corresponding to the texture component type of `storageLayout.format`.
    * Otherwise (exact-format WGSL variable), the texel format `T` must equal `storageLayout.format`.

Because a formatless WGSL storage texture variable matches a compatible exact-format `storageTexture` binding layout, a device can create a pipeline using such shaders without enabling `"formatless-storage-textures"`, provided every statically used formatless storage texture variable matches an exact-format `storageTexture` layout entry.

### Default Pipeline Layout (`layout: "auto"`)

Allow creating a default pipeline layout from WGSL shaders using formatless storage texture variables, and narrow formatless `storageTexture` entries to exact-format when an exact format can be inferred from another stage.

In the device-timeline default pipeline layout creation algorithm:

1. **Entry inference**: For a statically used storage texture resource, set `access` and `viewDimension` from the WGSL type. If the resource has a formatless storage texture type, set `storageTextureLayout.componentType` to the `GPUTextureComponentType` corresponding to the scalar type; otherwise set `storageTextureLayout.format` to the resource's texel format.
2. **Cross-stage merging** for two `storageTexture` entries at the same `(group, binding)`:
   * `viewDimension` must match, and `access` merges per existing rules.
   * **Both exact-format**: if `format` differs, return `null`.
   * **Both formatless**: if `componentType` differs, return `null`.
   * **One exact-format and one formatless**:
     * If the texture component type of the exact-format entry's `format` differs from the formatless entry's `componentType`, return `null`.
     * Narrow the merged entry to the exact-format entry (if `previousLayout` was formatless, set its `format` to the exact-format entry's `format` and remove its `componentType`).
     * For example, a vertex shader using `texture_storage_2d<r32float, read>` and a fragment shader using `texture_storage_2d<f32, read>` at the same binding infer `storageTexture: { format: "r32float", access: "read-only" }`.
3. **Feature check before creating bind group layouts**: For each inferred `groupDesc`, if any entry still has a formatless `storageTexture` binding layout and `"formatless-storage-textures"` is not enabled for `device`, return `null` (causing pipeline creation to fail on the device timeline with a validation error / `GPUPipelineError`, rather than calling `createBindGroupLayout()` and throwing a Content-timeline `TypeError`).

### Implementation and Compilation Model

* **Formatless layout path (`"formatless-storage-textures"` enabled)**: Pipeline creation compiles a single format-independent native pipeline using the backend's native formatless storage support. Bind group creation, pass encoding, and draw/dispatch do not require deferred shader compilation or format-specialized pipeline variants.
* **Exact-format layout path (no optional WebGPU feature required)**: When a formatless WGSL shader is paired with an exact-format `storageTexture` binding layout, the exact format is known at pipeline creation time, allowing backends without native formatless support (such as OpenGL ES / Compatibility Mode or older Vulkan drivers) to specialize the shader during pipeline creation.

## Example Usage

### WGSL Shader

```wgsl
requires formatless_storage_texture;
requires readonly_and_readwrite_storage_textures;

alias Component = f32;
@group(0) @binding(0) var source: texture_storage_2d<Component, read>;
@group(0) @binding(1) var destination: texture_storage_2d<f32, write>;

@compute @workgroup_size(8, 8)
fn copy_texel(@builtin(global_invocation_id) gid: vec3u) {
  let dims = textureDimensions(destination);
  if (gid.x < dims.x && gid.y < dims.y) {
    textureStore(destination, gid.xy, textureLoad(source, gid.xy));
  }
}
```

### JavaScript: Formatless Layout and Exact-Format Fallback

```js
if (!navigator.gpu.wgslLanguageFeatures.has("formatless_storage_texture")) {
  throw new Error("WGSL formatless_storage_texture is not supported");
}

const adapter = await navigator.gpu.requestAdapter();
if (!adapter) {
  throw new Error("WebGPU adapter is not available");
}

const hasFormatless = adapter.features.has("formatless-storage-textures");
const device = await adapter.requestDevice({
  requiredFeatures: hasFormatless ? ["formatless-storage-textures"] : [],
});

const module = device.createShaderModule({ code: wgslSource });

if (hasFormatless) {
  const bgl = device.createBindGroupLayout({
    entries: [
      {
        binding: 0,
        visibility: GPUShaderStage.COMPUTE,
        storageTexture: { access: "read-only", componentType: "float" },
      },
      {
        binding: 1,
        visibility: GPUShaderStage.COMPUTE,
        storageTexture: { access: "write-only", componentType: "float" },
      },
    ],
  });

  const pipeline = device.createComputePipeline({
    layout: device.createPipelineLayout({ bindGroupLayouts: [bgl] }),
    compute: { module },
  });

  // Reuse the same pipeline and bind group layout across different float-component formats:
  const bgRgba8 = device.createBindGroup({
    layout: bgl,
    entries: [
      { binding: 0, resource: rgba8SrcTexture.createView() },
      { binding: 1, resource: rgba8DstTexture.createView() },
    ],
  });
  const bgRgba16f = device.createBindGroup({
    layout: bgl,
    entries: [
      { binding: 0, resource: rgba16fSrcTexture.createView() },
      { binding: 1, resource: rgba16fDstTexture.createView() },
    ],
  });
} else {
  // Exact-format layout fallback: reuses the same WGSL shader without the device feature.
  const bgl = device.createBindGroupLayout({
    entries: [
      {
        binding: 0,
        visibility: GPUShaderStage.COMPUTE,
        storageTexture: { access: "read-only", format: "rgba8unorm" },
      },
      {
        binding: 1,
        visibility: GPUShaderStage.COMPUTE,
        storageTexture: { access: "write-only", format: "rgba8unorm" },
      },
    ],
  });

  const pipeline = device.createComputePipeline({
    layout: device.createPipelineLayout({ bindGroupLayouts: [bgl] }),
    compute: { module },
  });
}
```

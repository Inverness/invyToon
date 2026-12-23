# invyToon Agent Guidelines

This document describes the repository layout, the `.lilblock` / `.lilinternal` / `.shader` pipeline, and the complete checklist for adding material properties in `invyToon`.

## Overview & Fork Conventions

- `invyToon` is a fork of `lilToon` whose Unity package root is `Assets/lilToon/`.
- Fork version constant: `lilConstants.currentInvyVersion` in `Assets/lilToon/Editor/lilConstants.cs` (displayed in the Inspector header by `Assets/lilToon/Editor/lilInspector/lilGUIUtility.cs`).
- Mark fork-specific shader additions with short `// Invy - <description>` comments.
- All `.shader`, `.lilblock`, `.hlsl`, and `.cs` files use **CRLF (`\r\n`)** line endings. Preserve CRLF on all edits, especially bulk scripted updates.
- Keep agent and project instruction files at the repository root (outside `Assets/`), never inside `Assets/lilToon/`, so Unity does not generate `.meta` files or bundle them into UPM / unitypackage distributions.

## Shader Generation & `.lilblock` Architecture

Built-in shaders are generated from three layers:

1. **`Assets/lilToon/BaseShaderResources/*.lilinternal`**
   Templates for every built-in shader. Each `<name>.lilinternal` maps to `Assets/lilToon/Shader/<name>.shader`.
2. **`Assets/lilToon/CustomShaderResources/Properties/*.lilblock`**
   Shared `Properties { ... }` blocks referenced by `lilProperties "<Name>"` directives inside `.lilinternal` files.
3. **`Assets/lilToon/CustomShaderResources/{BRP,LWRP,URP,HDRP}/*.lilblock`**
   Shared SubShader/Pass blocks referenced by `lilSubShader<RP> "<Name>"` directives.
4. **`Assets/lilToon/Shader/*.shader`**
   Unpacked shaders written by `lilShaderContainer.UnpackContainer()` (`Assets/lilToon/Editor/lilShaderContainerImporter.cs`) whenever `lilToonSetting.ApplyShaderSetting()` runs in Unity (applying Shader Settings, switching render pipeline, or build optimization).

> **Critical Rule:**
> - Editing only `.shader` files will be **overwritten** the next time Shader Settings are applied or built in Unity.
> - Editing only `.lilblock` files without updating the checked-in `.shader` files leaves repo imports stale until regenerated in Unity.
> - When working outside Unity Editor, **update BOTH the relevant `.lilblock` file(s) AND every matching `.shader` file**.

### Property `.lilblock` File Map

Mapped from `lilProperties "<Name>"` directives in `Assets/lilToon/BaseShaderResources/*.lilinternal`:

| Block File (`Assets/lilToon/CustomShaderResources/Properties/`) | Included By | Notes |
| --- | --- | --- |
| `Default.lilblock` | 45 Full shaders (`lts*.shader`, `ltsmulti*.shader`, `ltspass_*.shader` excluding lite/baker/dummy/proponly) | Main property block for all Full shaders |
| `DefaultAll.lilblock` | 1 shader (`ltspass_proponly.shader`, `Hidden/ltspass_proponly`) | Contains all properties across all modes; also queried by `lilOptimizer.ShouldLinear()` for property flags/types |
| `DefaultLite.lilblock` | 15 Lite shaders (`ltsl*.shader`, `ltspass_lite_*.shader`) | Main property block for Lite shaders |
| `DefaultFakeShadow.lilblock` | 1 shader (`lts_fakeshadow.shader`) | Fake shadow shader only |
| `DefaultOpaque.lilblock` | 12 shaders | Mode suffix block (included after `Default` / `DefaultLite`) |
| `DefaultCutout.lilblock` | 10 shaders | Mode suffix block (included after `Default` / `DefaultLite`) |
| `DefaultTransparent.lilblock` | 26 shaders | Mode suffix block (included after `Default` / `DefaultLite`) |
| `DefaultFurCutout.lilblock` | 2 shaders | Feature suffix block (included after `Default`) |
| `DefaultFurTransparent.lilblock` | 5 shaders | Feature suffix block (included after `Default`) |
| `DefaultGem.lilblock` | 2 shaders | Feature suffix block (included after `Default`) |
| `DefaultRefraction.lilblock` | 3 shaders | Feature suffix block (included after `Default`) |

## HLSL Include & CBUFFER Architecture

### `Assets/lilToon/Shader/Includes/lil_common_input.hlsl`
- Contains inline `CBUFFER_START(UnityPerMaterial)` sections for:
  - `#if defined(LIL_LITE)`
  - `#elif defined(LIL_FAKESHADOW)`
  - `#elif defined(LIL_BAKER)`
  - `#elif defined(LIL_MULTI)` (guarded per feature by `LIL_MULTI_INPUTS_<FEATURE>`)
- The `#else` branch (standard non-multi Full shaders) includes `lil_common_input_base.hlsl`.
- Texture and sampler declarations live **below `CBUFFER_END`**.

### `lil_common_input_base.hlsl` & `lil_common_input_opt.hlsl`
- **Keep both files byte-for-byte identical in git.**
- During build optimization (`Assets/lilToon/Editor/lilOptimizer.cs`), `lil_common_input_base.hlsl` (GUID `8ff7f7d9c86e1154fb3aac5a8a8681bb`) is parsed and written into `lil_common_input_opt.hlsl` (GUID `571051a232e4af44a98389bda858df27`), which `lilShaderContainerImporter.cs` injects for optimized builds.
- **Exact 8-character type-prefix requirement (`TYPE_OFFSET = 8` in `lilOptimizer.cs`):** Every CBUFFER declaration in `lil_common_input_base.hlsl` (and `_opt`) must use the exact 8-character prefix so the optimizer parses the variable name correctly:
  - `float4  ` (2 spaces)
  - `float   ` (3 spaces)
  - `uint    ` (4 spaces)
  - `lilBool ` (1 space)
  Declarations with different spacing (e.g., `float _Foo;`) are silently skipped by `lilOptimizer`.

### Fragment & Pass Headers
- `Assets/lilToon/Shader/Includes/lil_common_frag.hlsl`: Core shading helpers. Many functions have multiple compile-time branches (feature-enabled, `#else` simplified, and `#elif defined(LIL_LITE)`).
- `Assets/lilToon/Shader/Includes/lil_common.hlsl` (`lilFragData` struct) and `Assets/lilToon/Shader/Includes/lil_pass_forward_*.hlsl`: Avoid mutating shared `lilFragData` fields (such as `fd.nvabs` or `fd.uvRim`) inside a single feature helper, since other features (Refraction, Emission `UVMode=Rim`, etc.) read them.
- When calling `LIL_GET_ENVIRONMENT_REFLECTION(...)` outside `lilReflection`, guard it with `#if !defined(LIL_PASS_FORWARDADD)`, pass `LIL_HDRP_POSITION_INPUT_ARGS` / `LIL_HDRP_POSITION_INPUT_VAR` through the helper and its `OVERRIDE_*` macro (HDRP requires `posInput` in scope), and ensure `_ReflectionCube*` uniforms in the input headers are also guarded for the calling feature so stripping Reflection does not break compilation.

## Editor & Inspector Architecture (`Assets/lilToon/Editor/`)

- `lilInspector/lilMaterialProperties.cs`: Declares every `lilMaterialProperty` field with its `PropertyBlock` (used for Copy/Paste/Reset and search filtering) **and** registers it in `AllProperties()`.
- UI drawers:
  - `lilInspector/lilPropertyGroupDrawerBaseSetting.cs`: Rendering Mode, Base, Lighting
  - `lilInspector/lilPropertyGroupDrawerColorSetting.cs`: Main Adjust, Alpha Mask, Shadow
  - `lilInspector/lilPropertyGroupDrawerNormalMapAndReflectionSetting.cs`: MatCap, Rim, Glitter
  - `lilInspector/lilPropertyGroupDrawerAdvancedSetting.cs`: Outline, Specular Mode, Stencil
  - `lilInspector/lilMainInspectorGUI.cs`: Overall layout and remaining sections (Normal, Reflection, Emission, AudioLink, Distance Fade, Fur, etc.)
- `lilInspector/lilMaterialConvertUtility.cs`: Copies properties during Full → Lite and Full → MToon conversions.
- `lilPropertyNameChecker.cs`: Prefix/substring checks used by `lilToonPreset.cs` to save/load presets per section (e.g., `IsRimProperty` checks `name.Contains("_Rim")`). Update it if a new property does not match its section's naming pattern.
- `lilToonSetting.cs` & `lilMaterialUtils.cs`: Only needed when adding a new texture property (for `LIL_FEATURE_<TexName>` stripping and `RemoveUnusedTexture`) or a new global shader feature toggle.

### Localization & Drawer Conventions
- `LocalizedProperty(...)` calls `lilLanguageManager.GetDisplayName(prop)`, which splits on `|` and `+` and falls back to the literal string if no key exists in `Assets/lilToon/Editor/Localization/*.po`. Raw English labels (e.g., `"Edge Offset"`) and inline enums (e.g., `"Fresnel Mode|Default|Silhouette"`) work without editing `.po` files.
- `[lilEnum]`, `[lilToggle]`, and `[lilToggleLeft]` require ShaderLab type **`Int`** (not `Integer`) so Unity exposes them via `prop.floatValue` and Copy/Paste/Reset work consistently.
- `lilMaterialProperty.floatValue` dereferences `p` without a null check. Always guard `if (myProp.p != null && ...)` before reading values in drawers or conversion utilities so custom/older shaders stay safe.

## Checklist: Adding a New Material Property

1. **Choose scope & naming**
   - Decide whether the property applies to Full only, Full + Lite, or a specific render/feature suffix block.
   - Match the section's prefix convention in `lilPropertyNameChecker.cs`.
   - Use `Int` for `[lilEnum]`/`[lilToggle]`/`[lilToggleLeft]`; `Range`/`Float`/`Color`/`Vector`/`2D` as appropriate.
2. **Add ShaderLab property declarations**
   - Update the matching `Assets/lilToon/CustomShaderResources/Properties/*.lilblock` files (`Default.lilblock`, `DefaultAll.lilblock`, and `DefaultLite.lilblock` / mode-specific blocks as applicable).
   - Update every corresponding `Assets/lilToon/Shader/*.shader` file (preserving CRLF).
3. **Add HLSL input declarations**
   - `Assets/lilToon/Shader/Includes/lil_common_input.hlsl`: add to the relevant `LIL_MULTI_INPUTS_<FEATURE>` block (and `LIL_LITE` if Lite-supported).
   - `Assets/lilToon/Shader/Includes/lil_common_input_base.hlsl` and `Assets/lilToon/Shader/Includes/lil_common_input_opt.hlsl`: add identical declarations using exact 8-character type prefixes (`float4  `, `float   `, `uint    `, `lilBool `).
   - Place textures/samplers below `CBUFFER_END`.
4. **Implement shader logic**
   - Update `Assets/lilToon/Shader/Includes/lil_common_frag.hlsl` (or the relevant pass include), covering all `#if` / `#else` / `#elif defined(LIL_LITE)` branches.
   - Mark fork-specific logic with `// Invy - <description>` and avoid mutating shared `lilFragData` fields.
5. **Update Editor C# scripts**
   - `lilInspector/lilMaterialProperties.cs`: declare field and add it to `AllProperties()`.
   - Relevant `lilPropertyGroupDrawer*.cs` or `lilMainInspectorGUI.cs`: draw in both Full and Lite branches if applicable, guarding conditional value reads with `.p != null`.
   - `lilInspector/lilMaterialConvertUtility.cs`: copy in Full → Lite (and MToon if relevant), guarded with `.p != null`.
   - `lilPropertyNameChecker.cs`: update only if the property name doesn't match an existing section check.
   - `lilToonSetting.cs` / `lilMaterialUtils.cs`: update only for new textures or global shader feature flags.
6. **Verify before finishing**
   - **1:1 file coverage:** Compare `git grep -l` of the new property against a sibling property in the same block across `Assets/lilToon/Shader/` and `Assets/lilToon/CustomShaderResources/`.
   - **Base/Opt parity:** Confirm `git diff --no-index Assets/lilToon/Shader/Includes/lil_common_input_base.hlsl Assets/lilToon/Shader/Includes/lil_common_input_opt.hlsl` exits `0` with no output.
   - **Optimizer prefixes:** Confirm all new CBUFFER lines in `lil_common_input_base.hlsl` use exact 8-character type prefixes.
   - **Whitespace & CRLF:** Run `git diff --check` and verify `git diff --stat` shows only the expected added lines per `.shader`/`.lilblock` file (no whole-file line-ending rewrites).

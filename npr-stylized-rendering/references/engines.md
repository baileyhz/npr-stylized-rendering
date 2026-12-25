# 各引擎的風格化渲染現況（整理於 2026-11-03）

版本狀態會過期：動手前先查專案實際用的引擎版本與官方 release notes，與這裡不同時以官方為準。

## Unity 6（URP＋Render Graph）

- **Render Graph 是唯一路徑** [V]：Unity 6.4 完全移除 URP Compatibility Mode 與 `URP_COMPATIBILITY_MODE` define（[6.4 upgrade guide](https://docs.unity.com/en-us/engine/current/manual/upgrade-guides/upgrade-guide-unity64)）。自寫的 outline／後製 feature 必須實作 `RecordRenderGraph`。
- 寫法 [V：[Write a render pass](https://docs.unity.com/en-us/engine/6000.0/manual/render-pipelines/universal-render-pipeline/customizing-urp/render-graph/write-render-pass)]：
  ```csharp
  class OutlinePass : ScriptableRenderPass {
    class PassData { public TextureHandle src; }
    public override void RecordRenderGraph(RenderGraph rg, ContextContainer frameContext) {
      using (var builder = rg.AddRasterRenderPass<PassData>("Outline", out var passData)) {
        var res = frameContext.Get<UniversalResourceData>();
        passData.src = res.activeColorTexture;          // 也可取 cameraDepthTexture / cameraNormalsTexture
        builder.UseTexture(passData.src);
        builder.SetRenderAttachment(dest, 0);
        builder.SetRenderFunc(static (PassData d, RasterGraphContext ctx) =>
            Blitter.BlitTexture(ctx.cmd, d.src, new Vector4(1, 1, 0, 0), 0, false));
      }
    }
  }
  // ScriptableRendererFeature.AddRenderPasses 內：renderer.EnqueuePass(m_Pass);
  ```
  - `RecordRenderGraph` 只宣告輸入輸出、不下指令；lambda 用 `static` 避免配置 [V]。
  - 要 depth＋normals：`ConfigureInput(ScriptableRenderPassInput.Normal | ScriptableRenderPassInput.Depth)` **一次呼叫合併旗標**，第二次呼叫會覆蓋第一次 [S：[論壇 6000.0.23f1](https://discussions.unity.com/t/order-matters-when-using-configureinput-for-scriptablerenderpass-either-a-bug-or-missing-documentation/1552036)]。
- **官方資源**：
  - Unity Toon Shader（`com.unity.toonshader`）仍是 preview，最新 0.11.1-preview（2025-06-12）[V：[changelog](https://docs.unity3d.com/Packages/com.unity.toonshader@0.11/changelog/CHANGELOG.html)]；可用但維護慢。
  - [Per-Object Outline RenderGraph RendererFeature Example](https://github.com/Unity-Technologies/Per-Object_Outline_RenderGraph_RendererFeature_Example) [V]：指定個別 Renderer 的柔和外框。
  - e-book《Create popular shaders and visual effects with URP (Unity 6 edition)》含 Shader Graph toon＋outline 範例 [S：[連結](https://unity.com/resources/create-shaders-visual-effects-urp-unity-6)]。
- **社群**：
  - [ColinLeung-NiloCat/UnityURPToonLitShaderExample](https://github.com/ColinLeung-NiloCat/UnityURPToonLitShaderExample)（MIT）[V]：自寫 URP toon shader 最好讀的骨架，5 個 pass、光照方程式獨立成一檔、描邊距離／FOV 補償、ZOffset 藏線。完整解析見 [nilo-urp-toon-example.md](nilo-urp-toon-example.md)。
  - [unitycoder/unity-urp-outline](https://github.com/unitycoder/unity-urp-outline) [V]：Unity 6 Render Graph，rendering layer 控制；限制：單一寬度、只支援 FXAA、不支援 alpha clip、寬度隨解析度變。
  - Toon Shaders Pro（Daniel Ilett）[S]：支援 Unity 6 Render Graph，四種 outline 可切換（付費）。
  - lilToon 2.4.1 [V]：Unity 6／URP 17 支援未確認，偏 VRChat avatar。
  - Jump Flood：沒有現成 Unity 6 Render Graph 版，需自行把 [Nesh108 gist](https://gist.github.com/Nesh108/f9bf43d2df62ca9cc2a9f52a7cdf4fef) 等舊碼移植到上面的 pattern [S]。
- **效能** [推論，需實測]：hull 多一個 pass；材質沒放進 CBUFFER 會破壞 SRP Batcher 相容；DepthNormals prepass 在手機多 draw call；JFA 約 log2(寬度) 個全螢幕 pass。SRP Batcher 只優化 CPU，skinned mesh 不走 SRP Batcher [S：[Unity blog](https://unity.com/blog/engine-platform/srp-batcher-speed-up-your-rendering)]。

## Unreal Engine

- **UE 5.8：Substrate Toon Shading（Experimental）** [V：[5.8 release notes](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-8-release-notes)]：建在 Substrate Blendable GBuffer 上；支援所有光源型別、sky light、Lumen GI；用 **Substrate Toon BSDF＋Toon Profile asset** 控制；ramp 化 diffuse／specular（含 dithering）、self-shadowing extinction（hatching 圖樣）、anisotropic 高光、GI scale。這是第一條官方支援的 toon 路徑。
  - 已知問題 [S]：Material Instance 的 Toon Profile override 重開編輯器後失效（[論壇](https://forums.unrealengine.com/t/ue-5-8-substrate-toon-profile-override-in-material-instance-fails-to-apply-after-restarting-the-editor/2738757)）。
- **5.7 以前的做法**（取捨）：
  - Post-process material 讀 GBuffer 做 cel：只限 deferred，與 Lumen、tonemapping 互相干擾 [推論]。
  - Surface material 關掉引擎光照自算：失去陰影與 GI [推論]；Blue Protocol（CEDEC 2021）比較過這兩種 [S]。
  - 改引擎原始碼：例如 SIGGRAPH Asia 2025 poster〈Engine-Integrated Cel-Shading for UE5〉把 ClearCoat shading model 改成 cel 函數，支援 ray tracing 與多光源 [S：[ACM](https://dl.acm.org/doi/full/10.1145/3757374.3771456)]；代價是要維護 fork。
  - Substrate 在 5.7 新專案預設開啟 [S]。
- Lumen 難做純 emissive 的風格光；TSR 對捲動貼圖有 ghosting [S：Epic Japan 2023]。

## Blender

- **NPR 原型（#120403）沒有照原樣上線** [V：[code.blender.org 2025-05-23](https://code.blender.org/2025/05/npr-project/)]：改為「NPR Project」，以 per-object／material 的多階段合成（stage 吃 color＋AOV，重用部分 compositor 節點）為方向，規劃 Ray Queries、Portal BSDF、Custom Shading、Depth Offset。
- 已上線的積木：
  - 5.1：**Raycast shader node**（Cycles＋EEVEE，EEVEE 為 screen-space），release notes 明寫可做 NPR；Shader To RGB 支援透明；Light Path Intensity（非物理）[V：[5.1 notes](https://developer.blender.org/docs/release_notes/5.1/eevee/)]。
  - 5.2 LTS：Raycast 精度修正與 visibility 開關；Light Probe Plane 可配 Shader to RGB [V：[5.2 notes](https://developer.blender.org/docs/release_notes/5.2/eevee/)]。
  - 截至 5.2，多階段合成與 custom shading **尚未上線**；5.3 未查。
- 經典寫法 [推論]：Diffuse BSDF → Shader to RGB → ColorRamp（Constant）→ Emission（EEVEE only）。
- 線條：Grease Pencil 的 Line Art modifier 仍在 5.2 手冊 [V]。
- Goo Engine：官方版 Patreon 發佈、基於 4.4 legacy EEVEE；有非官方 5.2 移植 [S：[NaMgAl-Studio](https://github.com/NaMgAl-Studio/goo-engine-5.2.0/releases)]。

## Godot 4.x（文件 4.7）

- `light()` [V：[spatial shader](https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/spatial_shader.html)]：可用 `LIGHT`、`NORMAL`（view space）、`LIGHT_COLOR`（含 PI）、`ATTENUATION`；輸出用 `+=` 累加到 `DIFFUSE_LIGHT`／`SPECULAR_LIGHT`；另有 `diffuse_toon`、`specular_toon` render mode。
  ```glsl
  void light() {
    float ndl = dot(NORMAL, LIGHT);
    float band = step(0.0, ndl);   // 或 texture(ramp, vec2(ndl * 0.5 + 0.5, 0.0)).r
    DIFFUSE_LIGHT += band * ATTENUATION * LIGHT_COLOR / PI * ALBEDO;
  }
  ```
  陷阱：`vertex_lighting` 或 Force Vertex Shading（mobile 預設開）時 `light()` 不執行 [V]。
- Outline：4.5 起 `stencil_mode = STENCIL_MODE_OUTLINE`（experimental，自動建 next pass 用 grow；距離遠會變細）[S]；或 `next_pass`＋`cull_front` 的 hull。
- 後製：繼承 `CompositorEffect`，`effect_callback_type = EFFECT_CALLBACK_TYPE_POST_TRANSPARENT`，實作 `_render_callback`；在 render thread 執行，共享資料加 Mutex；只支援 Forward+／Mobile [V：[compositor](https://docs.godotengine.org/en/stable/tutorials/rendering/compositor.html)]。

## Web（three.js r187）與 Cocos

- `MeshToonMaterial` [V]：`gradientMap` 必須 `minFilter = magFilter = NearestFilter`，色彩空間 `NoColorSpace`。
  ```js
  const g = new THREE.TextureLoader().load('gradient.png');
  g.minFilter = g.magFilter = THREE.NearestFilter;
  new THREE.MeshToonMaterial({ color: 0x44aaff, gradientMap: g });
  ```
- WebGPU／TSL [V]：`MeshToonNodeMaterial`；`toonOutlinePass(scene, camera)`（hull 式，只作用於 toon 材質；預設黑色、thickness 0.003 [S]）。
  ```js
  import { RenderPipeline } from 'three/webgpu'; import { toonOutlinePass } from 'three/tsl';
  const pp = new RenderPipeline(renderer); pp.outputNode = toonOutlinePass(scene, camera);
  ```
  WebGL 版用 `OutlineEffect` addon。pmndrs `postprocessing` 的 `OutlineEffect` 是選取外框，不是墨線 [S]。
- Cocos Creator 3.8：內建 `builtin-toon.effect`，pass 0 outline（`USE_OUTLINE_PASS`、`DepthBias`）、pass 1 cel shading [S：[docs](https://docs.cocos.com/creator/3.8/manual/en/shader/effect-builtin-toon.html)]。

## AI 輔助（只當工具，不當渲染器）

- ControlNet lineart anime（`lllyasviel/control_v11p_sd15s2_lineart_anime`，SD1.5）[S]：greybox 截圖 → toon 概念圖，做 look-dev。
- MangaNinja（CVPR 2025）[S]：依參考圖為線稿上色，維持角色配色一致。
- Ramp 不用 AI 生：3–5 texel 的 ramp 手畫或從概念圖色票取更快 [推論]。
- AI 線稿逐幀生成有時間不穩定問題，不能取代即時 outline [推論]。

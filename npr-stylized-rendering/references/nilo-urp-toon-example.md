# NiloCat UnityURPToonLitShaderExample 解析（2026-11-03 讀原始碼）

在 Unity URP 從零寫 toon shader、或要一個能讀懂的起點時讀。

- Repo：[ColinLeung-NiloCat/UnityURPToonLitShaderExample](https://github.com/ColinLeung-NiloCat/UnityURPToonLitShaderExample)，MIT，約 7.8k stars，最後 push 2026-07-02 [V]
- 定位：作者商用閉源套件 **NiloToonURP**（原神 MV、hololive 等 VTuber 使用）的**教學簡化版**，README 註明「可能日後移除，要保留請 fork」[V]
- 目標版本：註解寫 URP14（Unity 2022.3）以上；檔案已含 `_FORWARD_PLUS`、`_LIGHT_LAYERS` 等 URP 14+ keyword [V]。它不含 ScriptableRendererFeature，所以 Unity 6.4 移除 Compatibility Mode 不影響它；**實際在 Unity 6 跑起來沒驗證** [推論]
- 以下所有內容都是讀原始碼確認的 [V]，除非另外標示

## 檔案結構

| 檔案 | 作用 |
|---|---|
| `SimpleURPToonLitOutlineExample.shader` | Properties、5 個 Pass 的設定與 keyword |
| `..._Shared.hlsl` | 所有 pass 共用的 vertex／fragment；靠 `#define` 切換行為 |
| `..._LightingEquation.hlsl` | **只改這一個檔就能改大部分外觀**：GI、單燈光照、自發光、合成 |
| `NiloOutlineUtil.hlsl` | 描邊寬度的距離／FOV 補償 |
| `NiloZOffset.hlsl` | 只改 clip-space z 的深度偏移 |
| `NiloInvLerpRemap.hlsl` | `invLerp`／`invLerpClamp`／`remap` 小工具 |

**5 個 Pass**：`UniversalForwardOnly`（本體，`Cull Off`）、`Outline`（`Cull Front`）、`ShadowCaster`（`ColorMask 0`）、`DepthOnly`（`ColorMask R`）、`DepthNormalsOnly`。
同一份 Shared.hlsl 用 `#define ToonShaderIsOutline`、`#define ToonShaderApplyShadowBiasFix` 注入描邊或陰影偏移程式碼——**一份程式碼、多個 pass**，避免各 pass 邏輯分歧。描邊 pass 也定義 `ToonShaderIsOutline` 寫進 DepthOnly，讓描邊區域也進深度貼圖（螢幕空間效果才不會漏掉描邊）。

## 光照方程式（LightingEquation.hlsl 全文要點）

```hlsl
// 間接光：只取 SH 的常數項，刻意丟掉方向性細節來「隱藏 3D 感」
half3 averageSH = max(_IndirectLightMinColor, SampleSH(0));   // 沒烘 light probe 也不會全黑
half  indirectOcclusion = lerp(1, occlusion, 0.5);           // AO 最多只壓暗 50%

// 單燈（主光與所有 additional light 共用）
half litOrShadow = smoothstep(_CelShadeMidPoint - _CelShadeSoftness,
                              _CelShadeMidPoint + _CelShadeSoftness, dot(N, L));   // 預設 MidPoint -0.5、Softness 0.05
litOrShadow *= occlusion;
litOrShadow  = _IsFace ? lerp(0.5, 1, litOrShadow) : litOrShadow;   // 臉不做 NdotL 明暗（「通常很醜」）
litOrShadow *= lerp(1, shadowAttenuation, _ReceiveShadowMappingAmount);   // 預設 0.65
half3 c = lerp(_ShadowMapColor, 1, litOrShadow);              // 陰影色預設 (1, 0.825, 0.78) 暖膚色
return saturate(light.color) * c * min(4, distanceAttenuation) * (isAdditional ? 0.25 : 1);

// 合成：取間接與直接的最大值，不相加
half3 rawLightSum = max(indirect, mainLight + additionalLights);
return albedo * rawLightSum + emission;
```

值得學的設計：
- **`max(間接, 直接)` 而不是相加**：防止過曝，同時保留燈光色相。toon 角色常被多盞燈打爆，這是最便宜的解法。
- **燈光色 `saturate`、點光距離衰減 `min(4, …)`、額外燈 ×0.25**：全部都是「不准過亮」的保險。
- **MidPoint 預設 -0.5**：明暗交界刻意往背光側推，角色大部分在亮面——動漫插畫的典型比例。
- **臉的處理只是把明暗壓到 0.5–1**：教學版刻意保守；正式做法見 SDF 臉影（recipes.md R2）或法線轉寫（toon-modeling.md）。

## 描邊（Outline pass）

```hlsl
// 世界空間沿「網格原始法線」外擴
float mul = abs(positionVS.z);            // 透視：乘距離 ⇒ 螢幕上等寬
mul = saturate(mul);                      // 但被鎖在 ≤1：距離 1 單位內螢幕等寬，超過 1 單位後變成世界等寬 ⇒ 越遠越細（刻意的淡出）
mul *= GetCameraFOV();                    // 乘 FOV（度）⇒ 改 FOV 不會變粗細
// 正交相機：orthoSize * 50（魔術數字對齊透視版）
positionWS += normalWS * _OutlineWidth * mul * 0.00005;

// 只改 clip z，往遠離相機推，不動螢幕位置
positionCS = NiloGetNewClipPosWithZOffset(positionCS, _OutlineZOffset * mask + 0.03 * _IsFace);
color      = shadedSurfaceColor * _OutlineColor;   // 描邊色＝打過光的表面色 × 描邊色，不是純黑
```

- **外擴方向用的是網格原始法線**，所以硬邊照樣會斷線——要自己把平滑法線烘進去（dcc-workflow.md §3）。這是教學版刻意省略的部分。
- 寬度補償是「乘 view-space 距離 × FOV」，和原神還原版的 `2.414 / P[1][1] × -viewZ` 是同一個想法；差別是 Nilo 用 `saturate` 把距離項鎖在 1，**超過 1 單位就不再補償**，遠處角色描邊自然變細。要全程等寬就把 `ApplyOutlineDistanceFadeOut` 換成較大的上限或平滑曲線（註解裡作者也建議可換成 tonemap 式函數）。
- **描邊色跟著光照走**（表面色 × 描邊色），陰影裡的線自然變暗、受光處偏表面色調，比純黑線柔和。
- `_OutlineZOffsetMaskTex` 黑色處套 ZOffset；臉固定再加 0.03——**用深度偏移把臉上不想要的描邊藏到臉後面**，而不是修改網格。

## ZOffset 技巧（NiloZOffset.hlsl）

在 view space 把一個「想像頂點」往相機推 N 單位，只拿它算出的 clip z 覆寫原本的 z，螢幕位置完全不變。作者列的用途：
- 藏起臉、眼睛上醜的描邊
- **讓眉毛畫在頭髮上面**（另一種做法是 stencil，見 toon-modeling.md §8）
- 不動幾何就解決 Z-fighting

透視與正交相機各有一條公式（檔案只有 38 行，可直接搬）。

## 臉部陰影偏移

```hlsl
float3 shadowTestPosWS = positionWS + mainLight.direction * (_ReceiveShadowMappingPosOffset + _IsFace);
```
取樣 shadow map 前把位置往光源方向推（臉固定再推 1 單位），**臉上就不會出現瑣碎的自投影**，但頭髮、帽子等外物的投影仍保留。這是 SDF 臉影之外最便宜的臉部陰影處理。

## 效能與變體的取捨（shader 開頭的長註解）

- 可開關的功能優先用**靜態 uniform 分支**（`if(_Uniform)`）或條件運算，而不是 `multi_compile`／`shader_feature`，理由：
  - 變體數 2^n，建置時間與記憶體暴增，**2GB 記憶體的 iOS 裝置容易當掉**
  - 新變體第一次出現在畫面時會卡頓（Profiler 的 create GPU program）
  - SRP Batcher 是**以變體為單位**合批，變體多就合不起來
  - 現代 GPU（含高階手機）對靜態 uniform 分支幾乎沒成本
- 材質參數全部放進 `CBUFFER_START(UnityPerMaterial)`，只靠 SRP Batcher 合批（大量不同的 SkinnedMeshRenderer 角色最實際的方式）。
- **Outline pass 預設不吃 SRP Batcher**（沒有 LightMode tag 的第二個 pass）。作者給的正解：給描邊 pass 一個自訂 `LightMode`，再用 RendererFeature 畫那個 tag——Unity 6 要用 Render Graph 版的 RendererFeature 寫（engines.md）。
- 屬性名沿用 URP Lit（`_BaseMap`、`_BaseColor`…），把 Lit 材質換成這個 shader 時參數大多會保留。

## 和本 skill 其他內容的對照

| 本 skill 的技術 | 這個範例有沒有 | 要加的話看哪 |
|---|---|---|
| Ramp 貼圖、多列 ramp | 沒有（只有 smoothstep 兩色） | recipes.md R1、genshin.md §1 |
| SDF 臉影 | 沒有（臉只壓明暗＋陰影偏移） | recipes.md R2 |
| LightMap 材質 ID、金屬 matcap | 沒有 | genshin.md §1–2 |
| 平滑法線描邊 | 沒有（用原始法線） | dcc-workflow.md §3 |
| 頂點色控制線寬／Z 推移 | 沒有（用貼圖遮罩控制 ZOffset） | toon-modeling.md §7 |
| 深度 rim | 沒有 | recipes.md R5 |
| 描邊距離／FOV 補償 | **有** | — |
| 描邊色跟著光照 | **有** | — |
| ZOffset 藏線、眉毛蓋頭髮 | **有** | — |
| 臉部 shadow map 偏移 | **有** | — |
| 防過曝的光照合成 | **有** | — |
| 變體與 SRP Batcher 策略 | **有** | — |

**建議用法**：Unity URP 專案要自寫 toon shader 時，拿它當骨架（pass 結構、Shared.hlsl 的 `#define` 注入、CBUFFER、防過曝合成都直接沿用），再依 SKILL.md 步驟 2 選的技術，把 ramp、SDF 臉影、平滑法線描邊等逐層加進 `LightingEquation.hlsl` 與描邊 vertex 程式。

# 配方：公式與貼圖通道

每條配方標出可信度。社群還原（⚠社群）是「依視覺效果還原」，不是官方規格；拿來當起點，數值以自己專案的參考圖調。

## R1｜Ramp＋LightMap 材質分區 [⚠社群：原神還原]

來源：[掘金《原神角色渲染 Shader 分析還原》](https://juejin.cn/post/7207631397094948920)

```hlsl
// LightMap 通道：R=高光強度（R>0.9 ＝ 金屬區，改走 matcap；不是看材質 ID 128）  G=陰影權重  B=高光門檻  A=材質 ID
// 更完整的 PrimoToon 版公式見 genshin.md
// A 值對應：0=硬物/自發光/絲  77=一般  128=金屬  179=絲襪  255=皮膚
float halfLambert = dot(N, L) * 0.5 + 0.5;
float lambert     = halfLambert * lightMap.g * vertexColor.r;   // 概念寫法，權重組合依專案
float rampU       = lambert * (1.0 / _RampShadowRange - 0.003);  // -0.003 防 ramp 邊緣黑線
// Ramp 10 列：V=0.95..0.55 白天暖色 5 列，0.45..0.05 夜晚冷色 5 列，依材質 ID 選列
float matMask = step(abs(lightMap.a * 255 - matID), 10);
float shadow  = step(_RampShadowRange, lambert);
float3 col    = shadow * base + (1 - shadow) * SampleRamp(rampU, rowV) * base;
```

崩壞3 的雲貼圖做法 [V：[Unite Tokyo 2018](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)]：R＝陰影層 1、G＝陰影層 2（分 noon／afternoon／dusk／night 四時段）、B＝rim 層。

## R2｜SDF 臉部陰影 [⚠社群]

來源：同 R1；[NoiRC256/URPSimpleGenshinShaders](https://github.com/NoiRC256/URPSimpleGenshinShaders)；[SDF Shadowmap 製作（Notion）](https://destiny-fine-0ac.notion.site/SDF-Shadowmap-9527f23116aa42dc89e3c9e17a54ddf3)

```hlsl
float2 F = normalize(objFront.xz);
float2 R = objRight.xz;
float2 L = normalize(Rotate(lightDir.xz, _FaceShadowOffset));
float FrontL = dot(F, L);
float RightL = -(acos(dot(R, L)) / PI - 0.5) * 2;
float dL = pow(SampleSDF(uv), p);                      // p 約 0.15–0.3
float dR = pow(SampleSDF(float2(-uv.x, uv.y)), p);     // 左右鏡像
float lit = step(0, FrontL) * min(step(RightL, dL), step(-RightL, dR));
lit *= mainLightShadowAttenuation;                     // [推論] 補回外部投影，見 SKILL.md 陷阱
```

**SDF 圖製作**：畫 N 張固定光角（例如 0°、15°…180°）的臉部陰影形狀二值圖 → 各自轉 SDF → 依角度插值合成一張灰階漸層。原神那張存的是 xz 平面左側 0°–180° 的光照覆蓋。

## R3｜Guilty Gear 式 ILM 貼圖 [官方 PDF 已讀，完整內容見 guilty-gear.md]

官方確認：ILM.G＝容易變陰影的權重；陰影色＝base × SSS；頂點色 R 偏移門檻。以下通道語意是社群說法：

- R：高光強度；G：陰影偏移（也有人解讀為 AO）；B：高光大小；A：內部線條（直接畫在貼圖上）。
- Vertex color 控 outline 粗細與陰影偏移。
- 臉部手動編輯法線讓明暗乾淨 [推論：業界常識，未從官方來源確認]。
- 背景：[F] Motomura, GDC 2015 [GuiltyGearXrd's Art Style](https://gdcvault.com/play/1022031/GuiltyGearXrd-s-Art-Style-The)；UE3、每角色約 4 萬面、不用 normal map [S]。

## R4｜Inverted hull outline

```hlsl
// Pass: Cull Front
float3 n = SmoothNormal;   // 存在 vertexColor.rgb 或 UV2；若存 tangent space 要轉回 object space
float  w = _Width * vertexColor.a * saturate(Remap(viewDist, _Near, _Far, 1, 0));  // UTS 的距離衰減 [S]
float4 posCS = TransformObjectToHClip(pos);
float2 nCS   = normalize(mul((float3x3)UNITY_MATRIX_VP, TransformObjectToWorldDir(n)).xy);
posCS.xy += nCS * w * posCS.w;   // [推論] 乘 w 讓線寬在螢幕上固定
// outline 顏色可依 LightMap.A 選，例如皮膚區用深膚色線
```

- 平滑法線一定要預先烘（shader 內每個頂點只知道自己的法線）[S：[Delt06 wiki](https://github.com/Delt06/urp-toon-shader/wiki/Outline)]。
- 崩壞3 比較三種 outline [V：Unite Tokyo 2018]：幾何法（需連續法線、vertex color 控寬、透視校正）／增強幾何法（預處理偵測 crease edge）／影像空間法（固定成本，適合場景）。
- UE5.1+ 可用 Translucent **Overlay Material** 做 hull，不必複製 mesh；Nanite 不支援 vertex color 與 Overlay [S：[Epic Japan 2023](https://docswell.com/s/EpicGamesJapan/5DEVPV-2023-12-01-082936)]。

## R5｜Rim light

- **Depth-offset 等寬 rim** [S；公式細節未驗證]：沿法線的螢幕投影方向偏移固定像素數，再取樣 depth；深度差大於閾值即 rim。寬度以像素計，螢幕上固定。參考 [FernRP](https://github.com/FernRP/FernRPExample/wiki/NPR-Shading)、[TURP](https://github.com/ChiliMilk/TURP)。
- **Fresnel 版**：`rim = pow(1 - saturate(dot(V, N)), k) * saturate(dot(N, L));`

## R6｜髮絲 angel ring

- 崩壞3 [V]：切線方向 anisotropic，低頻與高頻兩層高光，加 jitter map 與每束髮的 UV 方向漸層形成條紋。
- 常見寫法 [推論：Kajiya-Kay 非出自該簡報]：
  ```hlsl
  float3 T2 = normalize(T + N * (jitter + _Shift));
  float  spec = pow(sqrt(1 - pow(dot(T2, H), 2)), _Exp);
  ```
  兩層用不同 `_Shift`／`_Exp`，再乘 ramp 化或 step。

## R7｜Screen-space outline 與 Jump Flood

- 對 depth、normal、material ID 三種 buffer 做 Roberts Cross 或 Sobel；Valkyrie Elysium 用三種 buffer 分別畫角色與背景的線 [S：Epic Japan]。
- 深度差除以中心深度，線寬不隨距離變化 [S：[openupm ToonShading](https://openupm.com/packages/com.zzamjak.toonshading/)]。
- **JFA**（寬線、物件少時）[F：Ben Golus〈The Quest for Very Wide Outlines〉2020，原文 403 未讀]：silhouette mask → 種子 UV → log2(N) 次步長減半 pass → 距離場 → 依閾值畫線。brute force 半徑約 5–6px 以內還可用，更寬就換 JFA [S]。

## R8｜Sable／Moebius 陰影描線 [⚠社群]

posterize 後，相鄰像素的量化等級不同就畫黑線；再疊 Sobel 外輪廓。來源：[80.lv Sable 風 Godot shader](https://80.lv/articles/have-a-look-at-this-bright-godot-shader-inspired-by-sable/)、[Maxime Heckel Moebius post](https://blog.maximeheckel.com/posts/moebius-style-post-processing)。

## R9｜Tonal Art Map hatching [F，V]

來源：Praun, Hoppe, Webb, Finkelstein〈[Real-Time Hatching](https://gfx.cs.princeton.edu/proj/hatching)〉SIGGRAPH 2001。

- 6 張由淺到深的筆觸圖，每張自帶 mip，筆觸在 mip 間保持連貫（深色張包含淺色張的筆觸）。
- `t = luminance * 5`；取 `floor(t)` 與 `ceil(t)` 兩張，依小數部分 lerp。
- 6 張打包成 2 張 RGB 貼圖可減少取樣。

## R10｜Stylized light transport 的即時近似 [推論]

學術上把 toon 函數放進每次 bounce（見 research-frontier.md §1）只能離線。即時近似：在烘 reflection probe／light probe 前，讓被取樣的表面先輸出 toon 化後的 radiance，反射與 GI 裡就會看到風格化結果。

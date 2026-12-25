# 原神渲染：實作層級整理（2026-11-03）

要做「原神風」角色或場景、或使用者拿原神當參考時讀。

**來源性質**：官方只有三份——Unity Dojo 2021 弋振中投影片（主機管線）[V]、GDC 2021 session 頁（只有摘要）、Famitsu GDC 報導 [V]。**角色 shader 公式全部是社群還原**，最完整的是 [festivities/PrimoToon](https://github.com/festivities/PrimoToon)（屬性名像遊戲原名，但運算式是社群近似）[V]。其他：[掘金轉載知乎 p/360229590](https://juejin.cn/post/7207631397094948920) [V]、[GenshinCelShaderURP](https://github.com/Gaolingx/GenshinCelShaderURP) [V]、[URPSimpleGenshinShaders](https://github.com/NoiRC256/URPSimpleGenshinShaders) [V]。

## 1. 漫射：ramp × 材質 ID × 陰影權重 [⚠社群：PrimoToon]

- `lightmap.a` 用**區間**判 ID：0–0.2→1、0.2–0.4→4、0.4–0.6→3、0.6–0.8→5、0.8–1→2（原始值 0/77/128/179/255）。每個 ID 有自己的 `_Shininess`、`_SpecMulti`、`_OutlineColor`。
- 掘金的語意：0＝硬質／自發光、77＝一般、128＝金屬、179＝絲襪、255＝皮膚；哪個 ID 對哪列 ramp 是材質參數，不是固定規則。
- Ramp V：白天 `v = (5 - id) * 0.1 + 0.05`，夜晚 `+0.5`；`lerp(night, day, _DayOrNight)`。頭髮與身體各一張 ramp。
- Ramp U 與陰影權重：
  ```hlsl
  float hl  = dot(N, L) * 0.5 + 0.5;
  float occ = smoothstep(0.01, 0.4, lm.g * vc.r);          // G×頂點色 R：AO／陰影權重
  hl = lerp(0, hl, saturate(occ));                           // G≈0 ⇒ 永遠在陰影
  bool inShadow = hl < _LightArea;                           // 約 0.55
  float u = 1 - ((_LightArea - hl) / _LightArea) / (vc.g * 2 * _ShadowRampWidth);   // 頂點色 G＝過渡寬度
  float3 sh = (inShadow && lm.g < 0.95) ? Ramp(u, v) : 1;    // G>0.95 ⇒ 永遠受光（眼睛）
  ```
- **金屬區不乘 ramp**：`final = metal ? diffuse : diffuse * shadow`。

## 2. 高光與金屬 matcap [⚠社群：PrimoToon]

- 非金屬：`spec = step(1.03 - lm.b, pow(NdotH, _Shininess[id])) * _SpecMulti[id] * lm.r`（B＝門檻、R＝強度）。
- **金屬遮罩是 `lightmap.r > 0.9`，不是材質 ID 128**（PrimoToon 與掘金一致）。
- Matcap：view-space 法線經 RNM 式視角修正後 `*0.5+0.5` 取 `_MTMap`；`lerp(_MTMapDarkColor, _MTMapLightColor, matcap)`；陰影側乘 `_MTShadowMultiColor`。
- 金屬高光：`s = saturate(pow(NdotH, _MTShininess) * scale)`；超過 `_MTSharpLayerOffset` 給硬色，否則查 `_MTSpecularRamp`；乘 `lm.b`；最後 `col = diffuse * metal + mSpec`。

## 3. 臉部 [⚠社群]

- SDF（PrimoToon）：`FdotL`、`RdotL` 只用 xz；`RdotL` 決定是否鏡像取樣；門檻 `range = pow(min(0.999, 1-(FdotL*0.5+0.5)), pow(2-(_LightArea+0.5), 3))`；`smoothstep(range ± _FaceMapSoftness, sdf)`；結果再當 ramp 的 U。
- 官方報導 [V：Famitsu]：自訂 shadow mask 跟隨任意光角；美術可調陰影深淺與環境色染色。
- **沒找到原神專屬資料**：頭髮投到臉的陰影、眼睛透過頭髮的 stencil、鼻線、腮紅。通用做法（非原神）：另渲一張頭髮深度 RT，臉部沿 view-space 光方向偏移取樣比較深度（[Stylized-NextGen](https://github.com/gucheng0712/Stylized-NextGen)）。
- 眼睛發光：`lm.g > 0.95` 處 `emission = mainTex * _EyeGlowStrength`。

## 4. 深度 rim [⚠社群：PrimoToon `calculateRimLight`]

```hlsl
float d0 = LinearEyeDepth(depth(uv));
uv.x += nVS.x * (0.00125 * max(_ScreenParams.x * 0.00025, 1) + (thick - 1) * 0.001);
uv.y += nVS.y * 0.001;
float d1  = LinearEyeDepth(depth(uv));
float rim = saturate(smoothstep(0, 1, d1 - d0)) * saturate(1 - (d0 - 8));   // 8–9m 淡出
rim *= inShadow ? 0.1 : 0.2;                                                  // 受光側較亮
// 加法或 ColorDodge
```
偏移是固定 UV 量（螢幕寬 >4000px 才放大）；HoyoToon 3.0 才加 FOV 縮放 [S]。有人觀察白邊來自 Sobel 後處理 [S]，未定。

## 5. 描邊 [⚠社群：PrimoToon outlines]

- 擠出方向：normal 或 **tangent**（推論平滑法線烘在 tangent）[推論]。
- 寬度：`(2.414 / P[1][1]) * -viewZ * vc.a * _OutlineWidth * 2.25`——以 45° FOV 正規化，螢幕上近似等寬；**頂點色 A＝寬度**。
- **頂點色 B＝Z 偏移**：`viewPos -= viewDir * saturate(vc.b - 0.48) * _MaxOutlineZOffset`，把不想要的內側線推到後面藏起來。
- 線色依 ID 選 `_OutlineColor1..5`。
- 頂點色彙整：R＝AO、G＝陰影過渡寬度、B＝描邊 Z 偏移、A＝描邊寬度。

## 6. 自發光 [⚠社群]

主貼圖 alpha 當自發光遮罩（`_MainTexAlphaUse == 2`），可加 `sin` 脈動；bloom 交給後製。逐角色 bloom 沒有證據。

## 7. 頭髮高光

沒有原神專屬資料。PrimoToon 裡頭髮走一般 Blinn-Phong＋lightmap 門檻，**推論**天使環形狀主要畫在 lightmap，靠 `pow(NdotH)`＋門檻隨視角出現，不是 Kajiya-Kay。

## 8. 場景與後製

官方 Famitsu GDC 2021 [V]：
- 角色與場景分開打光；美術可調陰影深淺與環境色。
- 地形最多 8 層混合＋自訂色調函數；草每個模型只存一個頂點色（行動裝置成本）；岩壁三張貼圖依近中遠混合。
- 樹：陰影區設最低光強避免太暗，葉片朝向逐片手修。
- 雲：美術畫輪廓並對生長打 keyframe → 工具轉成漸層圖；light map＋rim 高光圖撐 24 小時光照。

官方 Unity Dojo（主機）[V]：
- 8 層 CSM（前 4 每幀、後 4 交錯）；screen-space 11 tap Poisson；1/4 解析度半影 mask，2–2.6ms → 1.3–1.7ms。
- AO：HBAO＋AO Volume（烘焙）＋角色 Capsule AO，半解析度＋雙邊升採樣。
- Clustered deferred 64×64 tile × 16 層、最多 1024 燈、約 100 燈投影；靜態陰影壓縮 8MB → 274KB。
- 體積霧（體素化、temporal、<1ms）與 god ray（半解析度 ray march）分開做。
- Reflection probe：離線 mini G-buffer → 執行期 relight → BC6H；抽 3 階 SH，加 shadow SH 與 local light SH 修漏光。
- SSR Hi-Z，PS4 Pro 約 1.5ms。
- **不用 ACES**（不合風格）；自製寬色域 LUT <0.05ms；HDR10 PQ＋Rec.2020，和 tonemap 結果混合讓 HDR 接近 SDR 觀感；shader 內模擬 hue shift。
- 行動裝置是主要開發平台；主機一半以上功能用 compute shader。

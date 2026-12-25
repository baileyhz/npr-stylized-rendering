---
name: npr-stylized-rendering
description: NPR（非寫實渲染）與風格化渲染的實作指南、可執行 demo 與 2023–2026 研究整理。Use when 要做或修 toon／cel／anime 角色 shader、ramp、SDF 臉部陰影、頭髮投影、outline（inverted hull、screen-space、Jump Flood）、內線／本村線、rim light、髮絲 angel ring、金屬 matcap、hatching、水彩／繪畫風、Moebius／Sable 風、stylized PBR、PBR＋NPR 混合材質（3D 厚塗筆觸、仿真皮革、布料絨光、不油亮的金屬）、limited animation，低模／PS1 角色的骨架代理法線、眼睛（程序化虹膜、眼睛透過瀏海、眨眼）、配件穿模，toon 角色的建模、面數預算、法線編輯／轉寫、頂點色、拆件、依鏡頭角度修正臉型、FBX 匯出保留自訂法線，要做出像罪惡裝備 Guilty Gear Xrd 或原神 Genshin 的畫面，在 Unity 6 URP、UE5 Substrate Toon、Blender EEVEE、Godot、three.js、Cocos 裡實作風格化外觀，或被問到 NPR 最新論文、stylized Gaussian Splatting、diffusion 風格化、stylized light transport 能不能用。
---

# NPR／風格化渲染

把「想要的看起來的感覺」拆成分層，每層挑一個已知可上線的技術，在目標引擎做最小可看版本，對參考圖逐層驗收。

參考作品只代表外觀目標，不代表要用它的技術（「像原神」≠ 必須用 SDF 臉影；「看起來像水彩」≠ 要做流體模擬）。

## 步驟

### 1. 釘住外觀目標

- 收參考圖（作品截圖、概念圖、使用者手繪），每張標出要學的是哪一層：明暗分界、陰影顏色、線條、高光、材質筆觸、後製色調。
- 寫下**可客觀判斷的驗收標準**，交給使用者確認。範例：「主光 360° 旋轉時臉部陰影邊界不出現鋸齒或破碎」、「1080p 下 outline 在 2m～30m 維持 1～3px」、「手機目標機 60fps 時角色 shader 每幀 ≤ X ms」。
- 便宜的先驗：外觀還不確定時，先拿引擎的 greybox 截圖做 img2img／ControlNet（depth 或 lineart）出 look-dev 圖給使用者挑方向，再寫 shader（AI 圖只當方向參考，執行期的效果一律靠 shader）。

完成條件：每張參考圖都對應到一層，驗收標準使用者已確認。

### 2. 逐層選技術

依下表為每一層選一個做法。公式、貼圖通道與寫法在 [references/recipes.md](references/recipes.md)。

| 層 | 預設選擇 | 什麼時候換 |
|---|---|---|
| 明暗分界 | Half-Lambert → ramp 貼圖（1D 或多列；多列可依時段／材質 ID 切換） | 只要兩色調時用 `step`／`smoothstep` 加窄軟化帶 |
| 自陰影形狀 | 法線從代理形狀轉寫（衣服＝圓柱、頭＝球）＋頂點色 R 偏移門檻（float，0＝永遠陰影） | 衣褶要固定陰影時用 lightmap.G 畫進貼圖 |
| 陰影色 | base × SSS 色票（皮膚偏紅、白布偏紫灰），不是單純壓暗 | 多材質角色改用 lightmap.A 材質 ID 選 ramp 列 |
| 臉部陰影 | SDF face shadow map（光方向投到臉部 xz 平面取樣） | 低規專案改用法線編輯／normal transfer 讓臉部 NdotL 乾淨 |
| Outline（角色） | Inverted hull＋平滑法線（存在 vertex color 或 UV2）＋距離與 vertex color 調寬 | Nanite 或無法改模型時改 screen-space |
| Outline（場景） | Screen-space：depth＋normal＋material ID 做 Roberts／Sobel，深度差除以中心深度 | 很寬的選取外框用 Jump Flood |
| 內部線條 | 本村線：貼圖只畫軸對齊直條，UV 沿線排列，UV 跨距＝線寬（特寫不鋸齒） | 不需特寫時直接畫在貼圖或用 ID buffer 邊緣 |
| 動畫節奏 | 要「2D 動畫感」時 stepped key、每姿勢停留 1–4 格（60fps 計） | 一般 3D 遊戲維持補間 |
| Rim | Depth-offset 螢幕空間等寬 rim | 不需等寬時用 Fresnel × NdotL |
| 高光 | ramp 化 Blinn-Phong＋lightmap 遮罩；髮絲用 Kajiya-Kay 雙層＋jitter | 金屬區域加 matcap |
| 環境光／GI | SH ambient 或 light probe，陰影色指定（色相偏移，不只壓暗） | UE5.8 Substrate Toon 可調 GI scale |
| 後製 | LUT 調色；posterize、hatching、Kuwahara 這類全螢幕風格化留到最後再評估 | 見下方「已知陷阱」 |
| 繪畫風筆觸 | 貼圖手繪筆觸＋TAM hatching（色調驅動混合） | 截取場景（3DGS）可用 feed-forward 風格化，見研究前沿；3D 物件上的程序化厚塗見 lowpoly-hybrid.md §5 |
| 材質（PBR＋NPR） | 布＝掠角絨光、皮革＝GGX 收成色塊、金屬＝環境反射分 3 階；越靠近頭部細節越少 | 要仿真皮革時用 GGX＋亮光漆＋皮紋凹凸＋程式化環境反射，見 lowpoly-hybrid.md §6 |
| 眼睛 | 眼睛範圍不吃明暗＋高光；被瀏海蓋住時頭部再畫一次、只拉深度 | 貼圖眼睛太粗時用程序化虹膜，見 lowpoly-hybrid.md §7 |

低模、AI 生成貼圖的角色先讀 [references/lowpoly-hybrid.md](references/lowpoly-hybrid.md)：代理法線可以依骨架自動算、貼圖已帶明暗時陰影要淺，以及哪些做法已經試過被否決。

完成條件：每一層都有選定的技術，沒有選的層明確寫「本專案不做」。

### 3. 準備模型

Toon 的陰影與線條大半由模型決定，shader 救不回來。要建模、修模或審查模型時，照 [references/toon-modeling.md](references/toon-modeling.md) 的建模檢查清單逐項走（面數預算、拆件、陰影邊的 loop、兩組法線、線寬頂點色、鏡頭角度修正）；Blender／Maya 的實際操作與 FBX → Unity／UE 匯出設定在 [references/dcc-workflow.md](references/dcc-workflow.md)。

- 模型一進引擎就先掛最簡單的兩色 toon shader，光源轉 360°、相機繞一圈（含側臉、仰角、俯角），比貼圖更早抓出色塊、斷線、浮線、鼻子破綻。
- 法線或頂點色是自訂資料時，進引擎後用 debug 檢視（輸出 normal／頂點色）確認沒被匯入設定覆蓋。

完成條件：檢查清單每項有結果；360° 光源與繞圈相機截圖沒有色塊、斷線、浮線。

### 4. 在目標引擎做最小版本

依引擎讀 [references/engines.md](references/engines.md)（Unity URP 自寫 shader 的骨架用 [nilo-urp-toon-example.md](references/nilo-urp-toon-example.md)、Unity 6 Render Graph 寫法、UE 5.8 Substrate Toon、Blender 5.x、Godot `light()`、three.js TSL、Cocos `builtin-toon`）。

- 先看 [assets/npr-demos.html](assets/npr-demos.html) 裡對應的 demo：每個配方都有一份可運作的 GLSL（three.js r160），用瀏覽器打開就能看效果與錯誤示範，移植到目標引擎時當作對照組。
- 測試場景放：一個角色（或球＋立方體＋有硬邊的模型）、可轉動的主光、可前後移動的相機，加上**手動觸發用的測試按鈕或滑桿**（光角、相機距離、ramp 切換），讓使用者能親手測。
- 一次只開一層效果，看完再加下一層。

完成條件：測試場景能跑，每一層都能單獨開關。

### 5. 對參考逐層驗收

- 對照步驟 1 的每條驗收標準逐條回報「通過／不通過＋截圖」，不籠統說「完成」。
- 固定三個角度截圖：正面、側光 90°、逆光；outline 另截近、中、遠三種距離。
- 效能用 Frame Debugger／RenderDoc／Profiler 實測（多一個 outline pass、DepthNormals prepass 的成本以實測為準）。

完成條件：每條驗收標準都有對應截圖或數據。

## 已知陷阱

- **Ramp 取樣邊緣黑線**：U 座標內縮（例如 `-0.003`）或 ramp 貼圖設 Clamp。
- **Inverted hull 在硬邊斷線**：必須用平滑後的法線，不能用渲染法線。
- **SDF 臉影吃掉外部投影**：臉部開 SDF 後要另外乘上 shadow map 的投影結果，並把臉影用的光方向固定在水平面加偏移角。
- **臉部 forward 軸向不一**：不同 DCC 匯出的前方向不同，shader 要留 flip 參數；SDF 圖必須對齊臉部 UV。
- **全螢幕風格化後製（posterize、Kuwahara、bilateral、hatching）**：調整成本高、GPU 成本固定，日本 UE 作品多半在正式版拿掉；優先在材質層解決。
- **MSAA 與 screen-space 邊緣偵測**：depth 是 resolve 後的，線會鋸齒；搭 FXAA／SMAA 或改用 hull。
- **Forward 管線 shader variant 暴增**：鳴潮因此連手機也選 deferred；變體數要早點量。
- **Godot `light()` 在手機預設不跑**（Force Vertex Shading 在 mobile 預設開啟）。
- **原神式金屬判定看 LightMap.R > 0.9**，不是材質 ID 128；ID 只決定 ramp 列。
- **three.js**：`gradientMap` 必須設 `NearestFilter`；多列 ramp 的 `CanvasTexture` 要設 `flipY = false`，否則列序顛倒；自訂 render target 管線要關 `ColorManagement` 或統一色彩空間，否則 clear color 被轉成線性值、畫面變暗。
- **three.js 蒙皮網格**：量身高用 `SkinnedMesh.computeBoundingBox()`（`Box3.setFromObject` 不套骨架）；`bindMode` 是 attached 時 `bindMatrixInverse` 每幀會被改成世界矩陣的反矩陣，回網格空間要自己算 `bindMatrix.clone().invert()`。其他見 lowpoly-hybrid.md §11。
- **程序化細節會閃**（皮紋、細線）：用 `fwidth` 依一格佔幾個像素淡出或決定線寬。
- **Unity 6.4 已移除 URP Compatibility Mode**：舊的 `Execute()` 式 outline 資產失效，要改寫成 `RecordRenderGraph`。

## 延伸資料

- [references/recipes.md](references/recipes.md)：配方級公式與貼圖通道（ramp、SDF 臉影、ILM、hull、rim、髮絲、screen-space／JFA、Sable 描線、TAM）。
- [references/engines.md](references/engines.md)：各引擎目前版本狀態與 API 寫法。
- [references/nilo-urp-toon-example.md](references/nilo-urp-toon-example.md)：NiloCat UnityURPToonLitShaderExample（MIT）原始碼解析：5 個 pass、防過曝光照合成、描邊距離／FOV 補償、ZOffset 藏線與眉毛蓋頭髮、臉部 shadow map 偏移、變體與 SRP Batcher 策略，以及它缺哪些技術。在 Unity URP 自寫 toon shader 時當骨架。
- [references/guilty-gear.md](references/guilty-gear.md)：罪惡裝備 Xrd 完整管線（GDC 2015 全文＋CEDEC 報導）：頂點色門檻、法線轉寫、base×SSS、本村線、角色專屬光、limited animation。做格鬥遊戲或「2D 動畫感 3D」時讀。
- [references/genshin.md](references/genshin.md)：原神角色 shader 的社群還原公式（LightMap 四通道、材質 ID 選 ramp、金屬 matcap、深度 rim、描邊頂點色）與官方場景／後製資料。做多材質動漫角色或開放世界時讀。
- [references/toon-modeling.md](references/toon-modeling.md)：toon 角色建模技巧（學園偶像大師、賽馬娘、Relink、ASW 描線控制）：面數預算、臉部法線、五官拆件、Side90 等鏡頭角度修正、頭髮髮束、皺褶分工、拓撲、為描線設計的頂點色，附 22 項建模檢查清單。
- [references/dcc-workflow.md](references/dcc-workflow.md)：Blender 4.1+／5.x 自訂法線（Data Transfer、Normal Edit、Alt+N）、Maya／Max 對應、描邊平滑法線存哪、頂點色色彩空間、FBX 匯出與 Unity／UE 匯入設定、鏡頭驅動 shape key。
- [references/lowpoly-hybrid.md](references/lowpoly-hybrid.md)：低模／PS1 角色在 three.js 的 NPR＋PBR 混合實戰（2026-11 LUDYN 霧荊）：骨架自動代理法線、量膚色判斷皮膚、PCF 收窄自投影、3D 厚塗平筆筆觸、布料／仿真皮革／金屬、程序化眼睛與眼睛透過瀏海、眨眼、程序化貼花、配件穿模補救、等距像素化與多鏡頭管線、three.js 蒙皮的坑，以及被否決的頭髮髮流做法。做低模或 AI 生成角色、PBR＋NPR 混合、或在 three.js 自寫蒙皮 shader 時讀。參考實作 [assets/lowpoly-hybrid-viewer.html](assets/lowpoly-hybrid-viewer.html)。
- [references/production-cases.md](references/production-cases.md)：其他遊戲與電影的官方演講、社群還原，要對照某部作品或找業界先例時讀。
- [references/research-frontier.md](references/research-frontier.md)：2023–2026 學術前沿（stylized light transport、3D 線條、3DGS 風格化、diffusion NPR）與「今天能不能用」的判斷；被問到最新論文或要評估新技術時讀。
- [assets/npr-demos.html](assets/npr-demos.html)：「NPR 技術圖鑑」單檔網頁，21 節、25 個可拖滑桿的即時 demo。要給使用者看效果時直接打開，或在 Artifact 發佈。章節錨點：`#shade` 明暗、`#ramp`、`#face` SDF 臉影、`#hull`、`#ss` 螢幕空間描線、`#jfa`、`#rim`、`#hair`、`#tam`、`#sable`、`#gg` 罪惡裝備（法線轉寫／本村線／limited animation）、`#gs` 原神（材質 ID＋matcap／頭髮投影）、`#model` 建模（面數與明暗交界／Side90 鼻子／皺褶浮線）、`#nilo` NiloCat 範例（防過曝合成／描邊距離補償／ZOffset）、`#frontier`、`#engines`、`#cases`、`#ca` 色散（徑向光譜／RGB／等寬錯位，描線旁彩邊）、`#paint` 厚塗化（筆觸擾動色階、冷暖、筆觸色差、anisotropic Kuwahara；含 Albedo＋Emission 手繪厚塗案例）、`#psx` PS1／#256fes／Y2K（低解析光柵化 vs 縮小再放大、頂點抖動、仿射貼圖、15 位元＋PS1 4×4 抖色、複合訊號色溢、CRT、貼紙描邊、報紙油墨（影印顆粒、墨洞、刮痕，CMYK 網點選配）；五種風格預設）、`#arcane` 奧術（光畫進貼圖 vs shader 畫光的對照 demo、資料可信度表、霧荊外衣烘焙實驗與失敗版）。three.js 從 jsDelivr 載入，需要網路。

資料可信度標記（各 reference 通用）：**[V]** 已開原始頁面核對；**[S]** 只看到搜尋摘要或二手報導；**[⚠社群]** 社群還原，非官方；**[推論]** 整理者補充，未在來源中看到；**[F]** 2023 年前的奠基經典。引用給使用者時保留標記，[S]／[推論] 的內容不可說成已驗證。研究整理日期：2026-11-03。

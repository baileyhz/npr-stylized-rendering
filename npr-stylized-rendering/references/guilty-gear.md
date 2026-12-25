# Guilty Gear Xrd 渲染管線（含 DBFZ／Strive 演進，整理於 2026-11-03）

要做「格鬥遊戲／2D 動畫感 3D」、或使用者拿罪惡裝備當參考時讀。

**主要來源**
- **[GDC]** Motomura, GDC 2015〈GuiltyGearXrd's Art Style〉講者稿全文 34 頁。官網直連會被拒，Wayback 原檔可下載：`https://web.archive.org/web/2015id_/http://www.ggxrd.com/Motomura_Junya_GuiltyGearXrd.pdf` [V]
- **[4G-1]** [4Gamer 西川善司 前編](https://www.4gamer.net/games/216/G021678/20140703095/)、**[4G-2]** [後編](https://www.4gamer.net/games/216/G021678/20140714079/) [V]
- **[UT18]** [CGWORLD Unite Tokyo 2018 トゥーンシェーダー座談](https://cgworld.jp/feature/201806-unite-04toonshader01-3.html)（本村發言）[V]
- **[REV]** [CGWORLD REVELATOR](https://cgworld.jp/feature/201607-cgw215t2-guilty.html) [V]
- **[UF18]** [Famitsu UNREAL FEST 2018 DBFZ](https://www.famitsu.com/serial/nakamura_game_industry/201805/11157135.html) [V]
- 社群逆向：[UNITY-Arc-system-Works-Shader](https://github.com/unitycoder/UNITY-Arc-system-Works-Shader)、[Unity 論壇討論串](https://discussions.unity.com/t/guilty-gear-xrd-shader-test/650399) [⚠社群]

**核心原則** [V：GDC p17]：明暗＝`step(門檻, N·L)`，美術控制三個要素——**門檻、光向量、法線**。會在特寫時出鋸齒的資訊（陰影門檻、線寬）一律放頂點色或 UV，不放貼圖 [V：GDC p15, p18]。

## 1. 貼圖

- **Base × SSS（Tint）**：base 是受光色，Tint 決定陰影暗多少，**陰影色＝base × tint** [V：GDC p22]。兩張都只是單色方塊查色表，「有意義的資訊都存在 mesh 本身」。陰影理念：越不實心的材質透光越多，陰影越亮且帶內部色調（皮膚偏紅）。
- 社群經驗 [⚠社群]：SSS 上皮膚偏粉、白色區淡紫灰、頭髮偏藍、其餘多用紫。
- Base 的 alpha＝rim 遮罩（REVELATOR 起）[V：REV]。
- **ILM**：官方只確認 **G＝容易變陰影的權重，最大值當焼き込み陰影** [V：4G-1]。R＝高光強度、B＝高光大小、A＝內線是社群說法 [⚠社群]。ILM 以線性讀取。

## 2. 頂點色

- 官方 [V：GDC p18、4G-1、UT18]：**R 通道偏移明暗門檻**，越被遮蔽越難受光，0＝永遠陰影（Sol 的下巴下、脖子）。頂點色是 float，比 8-bit 貼圖乾淨，且在 DCC 裡即時預覽。
- 輪廓線粗細由頂點色控制，可局部設 0 消線 [V：GDC p23]。
- 社群對應 [⚠社群，且版本間有矛盾]：G＝線寬隨距離放大係數、B＝線的 Z 偏移、A＝線粗細。

## 3. 內線（社群俗稱「本村線」，官方無此名）

[V：GDC p24、Famitsu] 直接在貼圖畫線會在特寫時鋸齒。做法：貼圖上只畫**與軸對齊的直條**，再把 mesh 的 UV 沿著要畫線的位置排列，**UV 蓋住直條的寬度就是線的粗細**。因為 texel 本身軸對齊，放大也不鋸齒；代價是 UV 嚴重扭曲，但 base／SSS 本來就只是單色查色塊所以沒差。線存在 ILM.A，shader 中相乘。Strive／DBFZ 另有走 UV2 的 Detail 貼圖 [⚠社群]。

## 4. 法線編輯、角色專屬光、鏡頭作弊

- 臉部手動編輯法線（頰部拉向太陽穴）做出大塊陰影；Sol 眼下三角影靠改法線 [V：4G-1、CG16]。「每個主要特徵都改過法線」[V：GDC p20]。
- 衣服、頭髮用 Softimage **Gator** 從簡單代理形狀（褲子用圓柱）轉寫法線 [V：4G-1]。UE3 預設重算法線，所以改了匯入流程保留編輯過的法線。
- **角色專屬光向量**：每個角色一個 light vector 存在 shader 參數，對 idle 姿勢調到最好看；戰鬥中隨招式調整、過場逐格 key；角色左右翻轉時光也鏡射。全域只有一盞平行光，只用來投影 [V：GDC p19、4G-1、4G-2]。
- REVELATOR 起角色受環境光；點光源依距離「取代」環境光而不是疊加 [V：REV]。
- 戰鬥頭與特寫頭分開做兩顆；投影約 3 成透視 7 成平行（只在水平方向）；四肢伸出用骨骼縮放而非加寬 FOV（改了 UE3 支援逐軸縮放）；攻擊方深度往鏡頭偏約 1m 避免穿插 [V：4G-1、4G-2、GDC p27–28]。

## 5. 輪廓線

- Inverted hull；不用後製是為了在建模視窗預覽、能逐頂點控制粗細與消線 [V：GDC p23]。
- **硬邊裂縫解法：匯入時另算平滑法線存進 tangent，外擴用它** [V：UT18]。
- 角色共畫 3 次（Z-prepass＋本體＋輪廓）[V：4G-1]。刻意畫粗，像報紙標題的粗字 [V：UT18]。

## 6. Limited animation

- 關掉 key 插值，每格都是 key；試過 full animation 後放棄 [V：GDC p26]。
- 戰鬥中停留格數如「2F,3F,3F,1F,1F,2F,2F,3F,4F」（1F＝1/60s）；過場以每秒 15 張為基準；輸出與判定仍是 60fps [V：4G-2]。
- 完全不用物理模擬，次級運動全手 key；每角色約 460–600 根骨骼（頭部約 170，其中表情約 70）[V：4G-1、GDC p27]。

## 7. 其他

- Forward＋Z-prepass；FXAA；HDR FP16，bloom 只作用在亮度 ≥1.0 [V：4G-1、4G-2]。
- 特效不打光、不描線，陰影畫進貼圖。文字 decal 用自訂 ×2 乘算混合，翻轉時換 UV [V：4G-2]。
- 數值：角色約 4 萬三角面；場景約 80 萬（角色 2 人約 25 萬）；720p（街機／PS3）、1080p（PS4）、60fps [V]。

## 8. DBFZ／Strive

- DBFZ（UE4）：幾乎不用 UE 內建光照，Unlit 材質把自算結果接 Emissive；光向量是材質參數，兩角色各自鏡射打光；移植框架約 1–1.5 個月 [V：UF18]。
- Strive：多了 Detail（UV2）與 OLM 貼圖 [⚠社群]；美術總監說「不模仿手繪，做獨自風格」[S]。

## Recipe

```hlsl
float3 base = tex(Base, uv).rgb, tint = tex(SSS, uv).rgb;
float4 ilm  = tex(ILM, uv);                         // 線性
float  hl   = dot(N_edited, L_char) * 0.5 + 0.5;    // 法線：手編／代理轉寫；L：角色專屬
float  term = hl * vertexColor.r + (ilm.g - 0.5);   // [⚠社群組合方式] R=0 ⇒ 永遠陰影
float  lit  = step(0.5, term);                      // 二值，不平滑
float3 col  = lerp(base * tint, base, lit);         // 陰影色＝base×SSS（官方）
col *= ilm.a;                                       // 內線：UV 對齊直條（官方方法）
// Outline：Cull Front，沿 tangent（平滑法線）外擴，寬度 × vertexColor
// 動畫：stepped key，停留 1–4 格
```

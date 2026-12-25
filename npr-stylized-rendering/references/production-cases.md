# 業界案例：遊戲與電影

要對照某部作品、找業界先例時讀。只有官方演講頁面的才算「官方做法」；社群還原另外標 ⚠社群。

## 動漫角色渲染（官方演講）

| 演講 | 講者／工作室 | 年份 | 重點 |
|---|---|---|---|
| [3D Toon Rendering in Hi-Fi RUSH](https://gdcvault.com/play/1034251/3D-Toon-Rendering-in-Hi) | Tanaka、Komada／Tango Gameworks | GDC 2024 | [V] 魔改 UE4 的 deferred toon renderer，角色與場景全 toon，原生解析度 60fps；comic shader、toon light、動靜態 shadow map、light probe GI、face shadow（[80.lv](https://80.lv/articles/the-making-of-hi-fi-rush-s-3d-toon-rendering-style)）。[S] 兩色調、角色與場景光照分開、自陰影指定顏色；場景用 post outline、角色不用；hatching 疊在 AO pass。簡報 PDF 未讀（>10MB）。 |
| [Finding Harmony in Anime Style and PBR](https://gdcvault.com/play/1027597/Technical-Artist-Summit-Finding-Harmony) | Chen Zhou／NetEase | GDC 2022 | [V] deferred 管線同時做物理光照世界與動漫角色：lighting、shadow、post、hair、臉部。 |
| [原神主機管線（Unity Dojo）](https://docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi) | Zhenzhong Yi／miHoYo | 2021 [F] | [V] 手機是主要開發平台；8 層 CSM（後 4 層交錯更新）；1/4 解析度 penumbra mask 只在半影區做 Poisson 軟陰影（2–2.6ms → 1.3–1.7ms）；HBAO＋AO Volume＋角色 Capsule AO；reflection probe relight 抽 3 階 SH 當 ambient，並烘 shadow SH 防陰影處太亮；室內外 mask 切 ambient；色調偏移在 shader 模擬、tone curve 烘進 LUT。核心原則：炫的技術不一定合風格。 |
| [崩壊3rd アニメ風レンダリングの極意](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd) | Jack He／miHoYo | Unite Tokyo 2018 [F] | [V] 多通道 ramp、髮絲雙頻 anisotropic、三種 outline 比較、vertex color 遮臉部 diffuse、HBAO 改的動漫 AO；手機 planar reflection ≤1/3 解析度、bloom 1/4→1/32 downsample 鏈。 |
| [Genshin Impact: Crafting an Anime Style Open World](https://www.gdcvault.com/play/1027538/-Genshin-Impact-Crafting-an) | Cai Haoyu／miHoYo | GDC 2021 [F] | [S] 偏美術與管線。 |
| [GuiltyGearXrd's Art Style](https://gdcvault.com/play/1022031/GuiltyGearXrd-s-Art-Style-The) | Motomura／Arc System Works | GDC 2015 [F] | [S] 專為 cel shader 做的模型、約 4 萬面、不用 normal map、臉部手調光照；UE3。 |
| BLUE PROTOCOL アニメ表現技法（實裝篇） | 大井隆義／Bandai Namco | CEDEC 2021 | [S] UE4 兩種 cel：關引擎光照的 surface material vs 引擎光照上的 post material（[Famitsu](https://www.famitsu.com/news/202108/25231530.html)）。 |
| [Stylized Rendering Insights from Japan](https://docswell.com/s/EpicGamesJapan/5DEVPV-2023-12-01-082936) | Epic Games Japan | Unreal Fest 2023 | [V] 日本 UE 作品集：LUT 普遍使用；SMT V 用 shadow mask＋normal transfer；No More Heroes 3 Fresnel 假 rim；Valkyrie Elysium 彩色陰影與 normal/depth/ID 三 buffer 描線；IDOLM@STER 自訂 shading model 與 G-Buffer；**全螢幕風格化 post 多數在正式版拿掉**。 |
| Arknights: Endfield | Honghui Fei／Hypergryph | Unite Seoul 2026 | [S] NPR＋PBR 混合，大幅改寫 Unity 管線，角色約 10 萬面（[Automaton](https://automaton-media.com/en/news/arknights-endfield-devs-heavily-modified-unity-to-accommodate-the-games-100000-polygon-characters-models-and-massive-factory-systems/)）。 |
| [Wuthering Waves 訪談](https://www.unrealengine.com/developer-interviews/exploring-the-post-apocalyptic-charm-of-asg-open-worlds-in-wuthering-waves) | Kuro Games | 2024 | [S] 手機也用 deferred，因 forward shader variant 暴增。 |

**沒找到官方渲染演講**：Zenless Zone Zero、Honkai: Star Rail、Uma Musume。對照這些作品只能用社群還原：
- ⚠社群 [stalomeow/StarRailNPRShader](https://github.com/stalomeow/starrailnprshader)（作者自述非 100% 準確）、[HoyoToon](https://github.com/Melioli/HoyoToon/wiki/Using-the-Genshin-Shader)（datamined 資產用）、[URPSimpleGenshinShaders](https://github.com/NoiRC256/URPSimpleGenshinShaders)。

## 繪畫風與插畫風

- **Sea of Thieves** [F，V：[SIGGRAPH 2018 PDF](https://history.siggraph.org/wp-content/uploads/2022/09/2018-Talks-Ang_The-Technical-Art-of-Sea-of-Thieves.pdf)]：Tessendorf FFT 海面＋手繪 foam 貼圖混合；「寫實基底上再加風格化」。
- **Hades II** [S]：改用即時 3D 角色，保留一代手繪外觀（[DigiPen](https://www.digipen.edu/showcase/news/hades-2-graphic-programmer)）。
- **Sable**：無官方分享；⚠社群復刻見 recipes.md R8。
- **BotW／TotK**：無官方演講；⚠社群 [unitycoder 復刻](https://github.com/unitycoder/shaders-botw-cel-shading)。
- Tunic、Okami、Pentiment、Echoes of Wisdom、Metaphor、Persona：沒找到可引用的渲染技術頁面。
- **Stylized PBR**：[F][S] GDC〈[Agents of Mayhem: Physically-Based Materials in a Stylized Open World](https://gdcvault.com/play/1023985/-Agents-of-Mayhem-Physically)〉；近年趨勢是 PBR 世界＋NPR 角色（NetEase 2022、原神、Endfield 2026）。

## 電影（即時化的參考）

- **Spider-Verse** [S]：SIGGRAPH 2023〈[Linework in Across the Spider-Verse](https://history.siggraph.org/learning/linework-in-spider-man-across-the-spider-verse-by-grochola-maccari-lee-and-boulet-gilly)〉墨線曲線綁在動畫幾何上，ML 用藝術家過去的修正訓練出第一版；〈[NPR compositing](https://history.siggraph.org/?p=129579)〉第一集風格多在合成階段做（含 Ben-Day dots）。
- **Puss in Boots: The Last Wish** [S]：SIGGRAPH 2023〈[Visual Style](https://history.siggraph.org/?p=131616)〉edge breakup、graphic rim、紋理化 FX、銳化布料皺褶。
- **The Bad Guys** [S]：表情線做進 rig；lighting 依光角逐 shot 減少線條細節（[VFX Voice](https://vfxvoice.com/dreamworks-animation-hangs-out-with-the-bad-guys/)）。
- **KPop Demon Hunters** [S]：SIGGRAPH Asia 2025，SPI 用 Nuke 從 look-dev 就建立風格，每個 sequence 客製合成（[3DVF](https://3dvf.com/en/siggraph-asia-2025-opens-its-doors-and-3dvf-is-on-site/)）。
- **Arcane** [S]：無官方技術演講；手繪貼圖與手繪光、2D matte 投到簡單幾何（[RedShark](https://redsharknews.com/why-netflixs-arcane-looks-so-good-how-fortiche-ramped-up-the-animation-pipeline)）。

## 尚未讀到、值得人工補的原始資料

- Hi-Fi Rush GDC 2024 簡報 PDF：<https://media.gdcvault.com/gdc2024/Slides/GDC+slide+presentations/Tanaka_Kosuke_3D_Toon_Rendering.pdf>
- Guilty Gear Xrd 作者 PDF：<https://www.ggxrd.com/Motomura_Junya_GuiltyGearXrd.pdf>
- Ben Golus〈The Quest for Very Wide Outlines〉：<https://bgolus.medium.com/the-quest-for-very-wide-outlines-ba82ed442cd9>
- CEDEC Digital Library 2024–2026 場次

# 學術前沿 2023–2026（整理於 2026-11-03）

被問到最新論文、或要評估某個新技術能不能進專案時讀。先看最後的「今天能不能用」。

## 1. Stylized light transport：把風格放進渲染方程式

2024 年後最明確的新方向：toon ramp、量化這類非線性函數在每次 bounce 內套用，反射、color bleeding、GI 也帶著風格。

| 論文 | 出處 | 核心 | 可用性 |
|---|---|---|---|
| Stylized Rendering as a Function of Expectation（West, Mukherjee） | SIGGRAPH 2024, TOG 43(4) | 把風格化當作對期望 exitant radiance 的函數，推廣渲染方程式的遞迴積分；有 unbiased／biased estimator [V] | 離線；naive 採樣隨風格化層數指數成長。[archive](https://history.siggraph.org/?p=164273) |
| Practical Stylized Nonlinear Monte Carlo Rendering（Tong, Hachisuka） | SIGGRAPH 2025 | nonlinear path filtering（NL-PF）與 nonlinear neural radiance caching（NL-NRC），指數級加速；第一個實用解 [V] | 離線／接近互動；**有 code**：[LuisaGroup/practical-stylized](https://github.com/LuisaGroup/practical-stylized)，[PDF](https://cs.uwaterloo.ca/~thachisu/psty.pdf) |
| Lifting Lines and Tone: Image-space Stylization in Path-space（West, Mukherjee, Yue） | SIGGRAPH 2026 | [S] 只看到標題；推測把線條與色調等影像空間風格提升到 path space（如反射中的線條） | 未知 |
| Stroke Transfer for Participating Media（Shirashima … Yue） | SIGGRAPH 2025 | [S] 煙、霧等體積的筆觸風格化；只看到標題 | 未知 |

## 2. 3D 線條、輪廓與筆觸

2024–2026 沒找到新的 occluding contour 擷取論文，最先進仍是 2023 這兩篇（都離線、求精確）：
- [F] ConTesse（TOG 2023）：重建 mesh 使輪廓可見性一致。[project](https://dgp.toronto.edu/~hertzman/contesse/)
- [F] Algebraic Smooth Occluding Contours（SIGGRAPH 2023）：G1 分段二次曲面，輪廓有封閉解。[arXiv](https://arxiv.org/abs/2306.01973)
- [S] Region-Aware Simplification and Stylization of 3D Line Drawings（EG 2024）：線與區域一起簡化。[PIXL](https://pixl.cs.princeton.edu/pubs/Nguyen_2024_RSA/index.php)
- [F] 入門教材：Bénard & Hertzmann〈[Line Drawings from 3D Models: A Tutorial](https://arxiv.org/abs/1810.01175)〉。

筆觸式 3D 表示（可微分、類向量輸出）：
- [S] 3Doodle（SIGGRAPH 2024）：多視角照片 → 3D 筆觸，每物件 <1.5kB；code：changwoonchoi/3Doodle。[arXiv](https://arxiv.org/abs/2402.03690)
- [S] Neural 3D Strokes（CVPR 2024）：場景表示成向量化 3D 筆觸，視角一致。[CVF](https://openaccess.thecvf.com/content/CVPR2024/html/Duan_Neural_3D_Strokes_Creating_Stylized_3D_Scenes_with_Vectorized_3D_CVPR_2024_paper.html)
- [V] SketchSplat（arXiv 2503.14786, 2025）：參數化 3D 邊緣取樣成 Gaussian 優化。[arXiv](https://arxiv.org/abs/2503.14786)

2D 線稿向量化：[V] Disney〈[2D Gaussian Splatting for Bézier Spline Line Art Vectorization](https://studios.disneyresearch.com/?p=44033)〉（SIGGRAPH 2026，含影片追蹤，無 code）；[S] SwiftSketch（SIGGRAPH 2025，有 code）、Neural Image Abstraction using long smoothing B-splines（SIGGRAPH Asia 2025，code：colormotor/calligraph）。

## 3. 風格化 radiance field／3D Gaussian Splatting

趨勢：從逐場景優化（2023–24）走向 **feed-forward、1 秒內完成（2025–26）**。

| 論文 | 出處 | 核心 | 速度／code |
|---|---|---|---|
| [F] Ref-NPR | CVPR 2023 | 一張手繪風格化參考視角 → 整個場景 | 逐場景 NeRF；有 code |
| [S] StylizedGS | TPAMI 2025 | 兩階段 3DGS 風格化＋深度保持，可控色彩、圖樣尺度、區域 | 逐場景；[arXiv](https://arxiv.org/abs/2404.05220) |
| [S] Styl3R | NeurIPS 2025 | 少量無 pose 圖＋一張風格圖 → 風格化 Gaussian，約 0.15s | [arXiv](https://arxiv.org/abs/2505.21060) |
| [S] Stylos | arXiv 2509.26455（2026 v2） | 單次 forward 預測風格化 Gaussian＋相機，voxel 3D style loss | **有 code**：HanzhouLiu/Stylos |
| [S] AnyStyle | arXiv 2602.04043 | 文字或圖片條件的單次風格化 | [arXiv](https://arxiv.org/abs/2602.04043) |
| [S] 3D Stylization via LRM | SIGGRAPH 2025 | 免訓練，把風格特徵注入 LRM attention | 有 code |
| [V] Thinking Like Van Gogh | arXiv 2601.10075 | 從畫作抽 flow field，把 Gaussian 改成順流筆觸 | 無 code |
| [S] Painting with 3D Gaussian Splat Brushes | SIGGRAPH 2025（NVIDIA） | 從掃描場景取 stamp 沿 spline 塗抹，SDXL inpainting 融合 | 即時互動 |
| [S] ReStyle3D | SIGGRAPH 2025 | 語意對應的場景外觀轉移 | 有 code |

**缺口**：沒找到專門做 line-art／toon／cel 的 3DGS 論文；splat 上的輪廓擷取仍是開放問題。

## 4. Diffusion 與生成式 NPR

- [V] Style-Aware Gloss Control for Generative NPR（arXiv 2602.16611；Computers & Graphics 2026）：分離光澤與風格的階層潛在空間＋adapter 接 LDM。
- [S] Artist-Inator（EGSR 2025）：五種媒材的光澤感知研究、134 萬張資料、SDXL ControlNet；**code、資料、模型都有釋出**。[project](https://graphics.unizar.es/projects/artist-inator_2025/)
- [S] Diffutoon（IJCAI 2024）：長篇高解析度動漫風影片。[arXiv](https://arxiv.org/abs/2401.16224)
- [S] From Rigging to Waving（SIGGRAPH Asia 2025）：render-then-stylize，3D 導引的影片 diffusion 讓手繪角色動起來；code：LordLiang/From-Rigging-to-Waving。
- [S] Synchronized Multi-Frame Diffusion（CGF 2025）：所有幀同步去噪，以光流共享資訊，改善時間一致性。
- [V] Generative World Renderer at the Speed of Play（AlayaRenderer-Flash，arXiv 2607.18703，2026-07）：遊戲引擎串流 G-buffer 給蒸餾後的自迴歸影片模型輸出風格化畫面，0.56 → 31.5 FPS，有 30 FPS 可玩 demo；無 code、解析度與硬體未說明。目前最接近「diffusion 當即時渲染器」。
- 非 diffusion 的遊戲內風格轉換：[S] Ioannou & Maddock〈Towards Real-time G-buffer-Guided Style Transfer〉（IEEE ToG 2024，約 10 FPS）；[S] PQDAST（arXiv 2502.16996）。

## 5. 研討會概況

- **Expressive 2025**（倫敦，與 EG 2025 同場）[V：[program](https://expressive.graphics/2025/program/)]：Motion Ribbons、Example-Based Authoring of Expressive Space Curves、PerceptualLift（hatching → 3D）、View-Dependent Deformation Fields、Inbetweening with Occlusions 等。**Expressive 2026 沒有找到舉辦證據。**
- **SIGGRAPH 2025／2026** [S：[Ke-Sen 2025](https://kesen.realtimerendering.com/sig2025.html)、[2026](https://kesen.realtimerendering.com/sig2026.html)]：除上列外有 Cobra（線稿上色）、Mixwell（Doug James，2D 流體筆刷，有 code）、See-through（動漫圖層分解，有 code）；2026 有「NPR, Style & Abstraction」場次。
- **Eurographics 2026** [V]：[Dripping Thin Films for Real-time Digital Painting](https://eliemichel.github.io/dripping-thin-films/)（Adobe，即時薄膜流體繪畫，有互動 demo）；另有黑白風格化、cutout 動畫生成。
- **EGSR 2025** [S]：Artist-Inator、Differentiable Search Based Halftoning。
- 水彩：沒找到 MNPR（Montesdeoca 2017–18 [F]）的 2024–26 直接後繼；新的物理繪畫研究集中在 2D 繪圖工具。

## 今天能不能用（給遊戲／即時專案）

1. **正式產品仍靠經典 shader NPR**：ramp、hull／screen-space outline、MNPR 式螢幕空間水彩紙張效果。2023 年後沒有新的可上線即時輪廓演算法。
2. **G-buffer 導引的神經風格化**：可用但重（約 10 FPS 級），適合濾鏡模式或過場，不適合當主渲染器。
3. **掃描場景 3DGS 風格化已可進內容管線**：Styl3R、Stylos（有 code）一秒內完成，結果以一般 3DGS 速度即時渲染；引擎支援 3DGS 時可做風格化背景。
4. **Diffusion 是離線資產／概念工具**：Artist-Inator 做概念圖，Diffutoon、From Rigging to Waving 做過場影片。AlayaRenderer-Flash 還只是研究。
5. **Stylized light transport 只能離線**：用於預渲染過場或烘焙；即時近似見 recipes.md R10。
6. **2D 線稿向量化與繪畫模擬**：適合 UI 手繪素材、過場線稿清理、遊戲內繪畫小遊戲。

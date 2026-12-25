# DCC 工作流：法線、頂點色、匯出（整理於 2026-11-03）

要在 Blender／Maya／3ds Max 準備 toon 角色、或資料到引擎後法線／頂點色跑掉時讀。建模的「做什麼」在 [toon-modeling.md](toon-modeling.md)，這裡是「怎麼按」。

版本基準：Blender 5.2 LTS 手冊 [V]。法線 modifier 在 `Modifiers > Normals`（Normal Edit、Weighted Normal、Smooth by Angle），Data Transfer 在 `Modifiers > Modify` [V]。

## 1. Blender 自訂法線

### 4.1 之後的變化（舊教學會錯）
- **Auto Smooth 已移除**，網格預設等同舊版 Auto Smooth 180°；custom normals 只要存在就會被使用 [V：[4.1 notes](https://developer.blender.org/docs/release_notes/4.1/modeling/)]。
- Edit Mode `Set Sharpness by Angle`、Object Mode `Shade Smooth by Angle`；Smooth by Angle modifier 有 `Angle`、`Ignore Sharpness` [V]。
- Python：`use_auto_smooth`、`calc_normals_split` 等已移除，改用 `Mesh.corner_normals`；寫入用 `normals_split_custom_set()`／`normals_split_custom_set_from_vertices()` [V：[4.1 Python](https://developer.blender.org/docs/release_notes/4.1/python_api/)]。**4.1 以前寫的法線烘焙腳本都要改寫。**
- 4.5：Geometry Nodes `Set Mesh Normal`，`Tangent Space` 模式支援變形，`Free` 模式不支援變形 [S]——**有骨架的角色用 Tangent Space 或傳統 custom normals**。
- 5.0 沒有 custom normals 的變更 [V]。

### Data Transfer：從代理形狀轉寫（臉、衣服、頭髮）[V：[手冊](https://docs.blender.org/manual/en/latest/modeling/modifiers/modify/data_transfer.html)]
1. 做代理形狀（臉＝球或簡化頭、袖子＝圓柱），放進不渲染的 collection。
2. 目標網格加 `Data Transfer` → 勾 **Face Corner Data** → 選 **Custom Normals**。
3. Mapping：`Nearest Face Interpolated` 或 `Projected Face Interpolated`。
4. `Vertex Group` 限制範圍（只轉臉部，脖子耳朵保留原法線）。來源與目標不重疊時關 `Object Transform`。
5. EEVEE 用 Shader to RGB＋Color Ramp（Constant）轉光源確認。
- 已知 bug：4.1 alpha 時權重介於 0–1 的 vertex group 轉移會壞，是否修好未確認 [U]——漸層權重要實測。

### 其他工具
- **Normal Edit** [V]：`Radial`（以 origin 或 Target 為中心放射）／`Directional`；`Mix Mode`、`Mix Factor`、`Vertex Group`、`Offset`。臉部慣例：Radial＋頭部中心 Empty 當 Target＋臉部 vertex group [U]。
- **Weighted Normal** [V]：適合盔甲、武器等硬表面配件，不適合臉 [U]。
- **Edit Mode `Alt+N`** [V]：`Set from Faces`、`Rotate`、`Point to Target`、`Average`、`Copy/Paste Vector`、`Smooth Vectors`、`Reset Vectors`。清除 custom normals 在 Object Data › Geometry Data。
- **Abnormal**（BNPR 互動式法線編輯）：4.1+／5.x 相容性未確認 [U]。

## 2. Maya／3ds Max [S，選單位置以舊版說明頁為準]

- Maya：`Mesh > Transfer Attributes` 勾 Vertex normal（Sample space：World／Local／UV／Component），結果存成 user normals；`Mesh Display > Vertex Normal Edit Tool`、`Lock Normals`、`Set Normal Angle`。編輯前先 lock 不想動的法線；Transfer Attributes 可能動到整個網格。
- 3ds Max：`Edit Normals` modifier（Unify、Break）。**堆疊上方任何改拓撲的 modifier 會清掉編輯過的法線。**

## 3. 描邊用平滑法線烘到哪裡

| 存放位置 | 優點 | 代價 |
|---|---|---|
| Vertex color | 引擎都讀得到 | 佔掉 mask 通道 |
| UV2/3 | 不佔顏色 | **不跟 skinning 轉**：要存 tangent space，在 shader 用 TBN 重建 |
| Tangent | 跟 skinning 轉 | 不能再直接用 normal map |

- Unity：[AleFeng/OutlineSmoothNormalsGenerator](https://github.com/AleFeng/OutlineSmoothNormalsGenerator)（`Tools → Smooth Normal Generator`；1.5.0 起 skinned mesh 改寫 tangent，1.8.0 可匯入時自動烘）[S]；[zane133/UnityNormalSmoothTools](https://github.com/zane133/UnityNormalSmoothTools)（寫 vertex color）[S]；Unity Toon Shader 用 **`Baked Normal Map` 貼圖**存烘好的法線 [V]。
- UE：Fab「Local Outline Fix Tool」寫入 vertex color RGB（Tangent／Object／World）[S]。
- **建議：描邊資料要存 tangent 時，在引擎匯入後用編輯器腳本寫入，不要走 FBX**（FBX 的 tangent 會被 Mikktspace 重算或被 Blender 的 tangent 取代）[推論]。

## 4. 頂點色（陰影門檻、描邊寬度）

- Blender Color Attribute：Domain `Vertex`／`Face Corner`；Type `Color`（float）／`Byte Color`（8-bit）[V]。3.2 起數值是 scene linear；Byte Color 內插有 sRGB／linear 不一致的 bug #92444 [S]。
- **資料用途的頂點色**：用 `Color`（float）＋`Face Corner`，數值盡量用腳本寫入；FBX 匯出 Vertex Colors 選 **Linear**，讓 0.5 到引擎仍是 0.5 [推論]。
- Unity 6 FBX 匯入沒有頂點色開關，色彩空間會不會轉換**未確認**——匯出灰階 0.5 色塊，在 shader 輸出比對。UE：`Vertex Color Import Option` 設 Replace [V]。

## 5. 匯出／匯入設定

**Blender FBX 匯出** [V：[API](https://docs.blender.org/api/latest/bpy.ops.export_scene.html)]
- Smoothing＝**Normals Only**（`mesh_smooth_type='OFF'`）。
- **Apply Modifiers 會讓 shape keys 無法匯出**：有表情的臉要先在副本上把 Data Transfer 手動 Apply 到 base 與各 shape key，再關 Apply Modifiers 匯出。
- Vertex Colors（`colors_type`）：Linear；`prioritize_active_color` 讓 active color 排第一。
- 5.x 有新的 C++ FBX **匯入**器，**匯出仍是 legacy add-on** [V]。

**Unity 6 Model Import（Geometry）** [V：[手冊](https://docs.unity.com/en-us/engine/6000.0/manual/assets-and-media/asset-types/models/importing/fbximporter-model)]
- `Normals = Import`（設成 Calculate 會蓋掉 custom normals）。
- `Blend Shape Normals = Import`（要先關 Legacy Blend Shape Normals；應與 Normals 一致）。
- `Tangents`：用 normal map 時 `Calculate Mikktspace`；只有 Normals=Import 時才能選 Import。
- `Weld Vertices` 預設開，會依法線／UV／頂點色合併頂點。

**UE FBX Import** [V：[參考](https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-import-options-reference-in-unreal-engine)]
- `Normal Import Method = Import Normals`（或 `Import Normals and Tangents` 完全不重算）；`Normal Generation Method = MikkTSpace`；`Import Morph Targets` 開；`Vertex Color Import Option = Replace`。
- Morph target 是否保留 custom normals 未驗證——切換表情看陰影。

## 6. 依鏡頭角度驅動 shape key（側臉修正）

- Blender：Driver 變數型別 **Rotational Difference** 可用來量兩個物件的夾角 [S：手冊範例]。做法 [推論]：頭骨下掛朝前的 Empty → Driver 量 Empty 與相機的夾角 → F-Curve 把 0–90° 映到 shape key 0–1（鼻子、嘴角、側臉眼睛位置）。
- Unity runtime [推論]：`LateUpdate` 算 `Vector3.SignedAngle(head.forward, cam.position - head.position, head.up)` → `SkinnedMeshRenderer.SetBlendShapeWeight()`。

## 7. 建模時即時預覽 toon

- EEVEE：Diffuse BSDF → **Shader to RGB** → Color Ramp（Constant、門檻 0.5、兩色）→ Emission；放一盞 Sun 繞著轉看明暗交界有沒有破碎。Shader to RGB 是 EEVEE only，AO／SSR／SSS 會不正確 [S]。
- Viewport MatCap 可載入自訂兩階 toon matcap 快速看法線，但它跟著視角走，不等於真實光源 [推論]。
- `Overlays > Normals` 顯示 split normals [推論]。
- 多角度檢查：每 45° 一台相機＋俯仰，批次輸出縮圖 contact sheet [推論]。

## 流程總整理

**Blender → Unity**
1. 建模完先存檔（或 commit）當檢查點；Shade Smooth（必要時加 Smooth by Angle）。
2. 臉／衣／髮：Data Transfer 從代理形狀轉寫（或 Normal Edit Radial），EEVEE toon 預覽確認。
3. 頂點色：float Color、Face Corner，依 shader 規格分通道，用腳本寫值。
4. 有 shape key：在副本上 Apply Data Transfer，**不要**用 Apply Modifiers 匯出。
5. FBX：Normals Only、Vertex Colors Linear。
6. Unity：Normals Import、Blend Shape Normals Import、Tangents 依需求。
7. 描邊平滑法線：匯入後用 OutlineSmoothNormalsGenerator 寫入 tangent，或 UTS Baked Normal Map。
8. 驗收：shader 輸出 normal／頂點色 debug 檢視，8 個角度截圖。

**Blender → UE5**：1–5 同上；描邊資料存 UV2/3（tangent space）或 vertex color；匯入 Import Normals、MikkTSpace、Morph Targets 開、Vertex Color Replace；描邊用 inverted hull 材質＋WPO 沿平滑法線外推。

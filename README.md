# npr-stylized-rendering

給 Claude 使用的 skill：NPR（非寫實渲染）與風格化渲染的流程、配方、各引擎寫法與作品拆解。

線上圖鑑（可拖滑桿的即時示範）：https://claude.ai/artifact/Qx8AbEttu7FAxPauuWa1Dn

## 安裝

1. 下載 [npr-stylized-rendering.zip](https://github.com/baileyhz/npr-stylized-rendering/releases/latest/download/npr-stylized-rendering.zip) 並解壓縮。
2. 把 `npr-stylized-rendering` 資料夾放進 `~/.claude/skills/`（Windows 是 `%USERPROFILE%\.claude\skills\`）。

## 內容

- `SKILL.md`：流程與已知陷阱。
- `references/`：配方、引擎寫法、建模與 DCC 流程、作品拆解、研究整理。
- `assets/npr-demos.html`：示範網頁，用瀏覽器打開即可（需要網路載入 three.js）。
- `assets/lowpoly-hybrid-viewer.html`：低模角色檢視頁的參考原始碼，未附模型，要換成自己的模型路徑。

文件裡的 [V]、[S]、[推論] 等標記代表資料可信度，說明在 `SKILL.md` 最後。

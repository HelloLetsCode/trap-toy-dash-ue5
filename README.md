# Trap Toy Dash（機關玩具跑）— Unreal Engine 5.9 開發專案包

本儲存庫完整封裝了 **Trap Toy Dash（機關玩具跑）** 轉移至 **Unreal Engine 5.9** 所需的全部資產、設計聖經、Antigravity `Unreal MCP` 設定、五大專屬開發 Skills 與已驗證的邏輯參考腳本。

> 由於本專案包刻意**不包含** `.uproject`、`Config/` 或 `Content/`，因此無論你本機的 `D:\workspace\trap-toy-dash-ue5` 是**空資料夾**，還是**已經建立好全新的 UE 5.9 專案**，都可以安全拉取且不會覆蓋任何引擎檔案。

---

## 1. 安全拉取到 Windows 本機 `D:\workspace\trap-toy-dash-ue5`

請開啟 **CMD 或 PowerShell** 執行以下指令（不會覆蓋已存在的 `.uproject`、`Config/`、`Content/`）：

```bat
cd /d D:\workspace\trap-toy-dash-ue5
git init -b main
git remote add origin https://github.com/HelloLetsCode/trap-toy-dash-ue5.git
git pull origin main
```

> 若執行過 `git init`，也可先查看提示再執行 `git remote set-url origin https://github.com/HelloLetsCode/trap-toy-dash-ue5.git && git pull origin main`。

---

## 2. UE 5.9 編輯器必要設定（首次開啟確認一次）

1. 以 **Unreal Engine 5.9** 開啟 `D:\workspace\trap-toy-dash-ue5` 內的專案（尚未建 `.uproject` 者請選 **Games -> Third Person** 建立於該目錄）。
2. 確認 **`Edit -> Plugins`** 已勾選並重啟：
   - **`Unreal MCP`**
   - **`All Toolsets`**（務必檢查，否則 AI 連上後會看不到工具）
   - **`Unreal Assistant`**（選用，若想在編輯器內建面板聊天）
3. 確認 **`Edit -> Editor Preferences -> Agentic Workflows -> Model Context Protocol`**：
   - **`Auto Start Server`**：開啟（預設 `http://127.0.0.1:8000/mcp`）
   - **`Enable Tool Search`**：開啟（避免一次載入過多工具描述消耗 Token）
4. 右上角 **`Settings -> Engine Scalability Settings`** 設為 **`High`**（配合 **RTX 2060 Super 8 GB VRAM** 穩定流暢運作）。

---

## 3. 在 Windows Antigravity App 開啟專案

1. 開啟 **Antigravity App**（Windows 桌面版，可正常使用中文輸入法與拖拉截圖／影片）。
2. 點選左側 **Projects**，開啟資料夾 **`D:\workspace\trap-toy-dash-ue5`**（出現信任提示時請選擇信任該工作區）。
3. 應用程式會自動載入：
   - `AGENTS.md`（專案總規則與硬體／MCP 守則）
   - `.agents/mcp_config.json`（自動掛載 `unreal-mcp` -> `http://127.0.0.1:8000/mcp`）
   - `.agents/skills/*`（5 套針對 UE 5.9 改寫的美術、手感、留存、QA 與營利技能）
4. 前往 **Plugins -> Installed -> MCP Servers**（若看不到請至 **Settings -> General -> Interface Layout** 切至 **Software Engineering**），確認 `unreal-mcp` 已顯示連線。

---

## 4. 貼上這句「首則啟動指令」開始開發

在 Antigravity App 新對話視窗直接複製貼上：

> 請先閱讀 `AGENTS.md`、`Docs/03_UE5_Migration_and_Architecture_Guide.md` 與 `Docs/04_Godot_V2_Lessons_and_QA_Backlog.md`，並透過 Unreal MCP 唯讀檢查目前開啟的 UE 5.9 專案狀態、可用工具集數量與目前關卡的主要 Actor，同時截取一張視埠畫面確認連線正常。確認無誤後，請依據里程碑 M1 向我回報接下來的實作步驟，先不要修改任何現有資產。

---

## 5. 儲存庫內容總覽

- **`Docs/`**：4 份完整規格與避坑書（3D 賽道與陷阱藍圖、方案 C 角色與道德營利、Godot -> UE 5.9 遷移與架構指南、Godot V2 視覺基準與 QA 避坑清單）
- **`DesignAssets/ConceptArt/`**：6 張風格與角色概念圖（供 Unreal Canvas / Meshy 轉製高質感 3D 模型）
- **`DesignAssets/Fonts/`**：SIL OFL 1.1 開源重磅圓體（`GenSenRounded2TW-H.otf` / `GenSenRounded2TW-B.otf`）
- **`DesignAssets/UI/`**：3D 擠出立體 Logo 與 16 張透明 3D Cycles 渲染圖示（陷阱、獎盃、生肖頭像）
- **`DesignAssets/Textures/`**：3 張 512×512 無縫抱枕地磚貼圖與法線圖
- **`DesignAssets/PrototypeModels_GLB/`**：35 件舊版原型 `.glb`（僅供比例、碰撞尺寸與灰盒佈局參考）
- **`DesignAssets/PrototypeScreens_V2/`**：4 張 Godot V2 實機截圖（UE 5.9 必須明顯超越的視覺底線）
- **`ReferencePrototype/godot_reference/`**：6 支已通過 874 項斷言驗證的參考腳本（多語系字典、三局盃賽計分、賽道 1 佈局、跳躍物理曲線、陷阱冷卻與狀態機）
- **`.agents/`**：`mcp_config.json` 與 5 套 UE 5.9 專屬開發 Skills

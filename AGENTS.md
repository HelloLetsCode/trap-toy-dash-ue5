# Trap Toy Dash（機關玩具跑）— UE 5.9 專案代理工作憲章

本檔案會由 Windows 本機 **Antigravity App / Antigravity CLI (`agy`) / IDE** 自動載入，作為所有對話與子代理開發本專案時的最高準則。請在任何修改前先閱讀本文件與對應技能（`.agents/skills/`）。

---

## 1. 專案定位與不可變更的核心共識

- **暫定遊戲名稱**：`Trap Toy Dash`（標準書面語繁中：**機關玩具跑**）。所有顯示名稱必須集中管理於 StringTable（`ST_GameUI`），確保未來一行即可全專案更名。
- **核心類型與定位**：Steam **2–8 人連線** **全 3D 第三人稱障礙衝刺競速 × *Orcs Must Die!* 表面吸附陷阱布置** 多人派對遊戲。
  - 不是空白平台解謎（嚴禁做成《超級雞馬》翻版），而是**開局即熱鬧滿載的 3D 動態賽道**，每局賽前 15–20 秒再由玩家在 `200cm × 200cm`（2m × 2m）地板／側牆／頂樑網格吸附加料陷阱。
  - **三局升級盃賽**：第 1–3 局陷阱跨局保留累積、第 3 局套用動態賽道異變與 **2× 分數**；掉落懸崖 **1.5s 檢查點極速重生**（零軟鎖、零長時間旁觀）；即時陷阱擊倒分（`+15` 直接／`+25` 連擊／`+10` 推擠助攻／`-5` 自坑）。
- **角色原創定案（方案 C）**：**圓角方塊 × 十二生肖融合模組玩具**。
  - 單一共用骨骼架構＋**6 大外觀換裝插槽**（`head` / `face` / `torso` / `back` / `ko_fx` / `emote`）。
  - 手掌一律採用 **圓潤連指球掌（Mitten Hands）**；軀幹採大圓角軟膠方體。
  - **IP 侵權硬性紅線**：嚴禁 *Fall Guys* 膠囊／藥丸豆身與內凹橢圓面罩；嚴禁 LEGO 頂部圓柱凸粒（stud）與 C 型鉗狀手掌。
- **預設語系與防 AI 感鐵律**：
  - 全部遊戲內介面文字、道具／賽道名稱、提示、文件與對話一律使用 **標準書面語繁體中文（`zh_TW`）**，架構原生預留 `en` / `ja` 多語系 StringTable。
  - **嚴禁任何粵語口語**（例如：唔好、唔得、咁、啲、佢、冇、喺、睇、嘅、啦、虎仔、再戰一盃等）。
  - **嚴禁系統 Emoji** 與簡陋 2D 線條矢量圖示；所有圖示皆須為真正的 3D 渲染高光透明 PNG 或 UMG 精緻資產。

---

## 2. 目標引擎與本機硬體護欄

- **遊戲引擎**：**Unreal Engine 5.9**（Windows 10/11 64-bit）。
- **開發機 GPU 基準**：**NVIDIA RTX 2060 Super（8 GB VRAM）**。
  - 編輯器視埠預設請維持 **Scalability = `High`**（勿常態開啟 `Cinematic`），避免 8 GB VRAM 溢位閃退。
  - Lumen 全局光照與虛擬陰影圖（VSM）需針對明亮白天派對遊戲調整，貼圖優先使用合理尺寸（角色／道具 `1024–2048`、重複磚面 `512–1024`），兼顧 Steam 玩家中低階顯卡與筆電流暢度。
  - 目標更新率基準：`1280×720` / `1920×1080` 下維持穩定 **60 FPS+**。

---

## 3. Unreal MCP 協作紀律與防踩坑規範

1. **連線設定**：專案已預設 `.agents/mcp_config.json` 指向 `http://127.0.0.1:8000/mcp`。每次開工前確認 UE 5.9 已開啟且：
   - `Edit -> Plugins` 已啟用 **`Unreal MCP`** 與 **`All Toolsets`**（以及選用 `Unreal Assistant`）。
   - `Edit -> Editor Preferences -> Agentic Workflows -> Model Context Protocol` 中 **`Auto Start Server`** 與 **`Enable Tool Search`** 皆為開啟狀態。
2. **單一編輯器單一代理原則**：UE 5.9 的 `Unreal MCP` 在 Game Thread 上逐筆執行工具呼叫，**同時最多只允許 1 個代理操作同一個開啟中的 Unreal Editor**，嚴禁多代理併發寫入同一關卡或 Blueprint。
3. **優先使用 C++，少拉超大型 Blueprint 圖表**：
   - 核心玩法邏輯、狀態機、物理手感、吸附網格運算、計分與連線同步（Replication）優先寫於 **`Source/` C++**。
   - Blueprint 僅作為輕量資料設定與視覺綁定殼層（Data-only / 元件組裝），維持 Git 差異乾淨並大幅節省 Token 消耗。
4. **真 3D 資產工藝鐵律（告別程式方塊感）**：
   - **禁止用程式硬拼基本幾何體（球體／立方體）充當最終英雄角色、主要障礙或遠景道具。**
   - 優先採用：**Fab 商城**（可透過 Unreal MCP Fab 工具搜尋免費或已購風格化玩具素材）、**Unreal Canvas / Meshy / Tripo** 圖轉 3D（參考 `DesignAssets/ConceptArt/` 概念圖生成含 PBR 貼圖與自動綁骨的網格），以及 **Mixamo / UE5 Mannequin 重定向骨架動畫（`Animation Blueprint` + `BlendSpace` + `Control Rig`）** 與 **Niagara 粒子特效**。
   - `DesignAssets/PrototypeModels_GLB/` 僅供尺寸、比例、碰撞包圍盒與灰盒佈局參考（Scale / Blockout Reference）。
5. **視覺驗證閘門**：每完成任何場景、材質、角色動畫、HUD 或選單里程碑，**必須透過 Unreal MCP 截取實際 UE 5.9 視埠與 PIE 畫面**，直接檢視並對照 `.agents/skills/game-art-ui-director/SKILL.md` 與 `.agents/skills/qa-experience-verifier/SKILL.md` 逐項驗收，未通過前不得宣告完成。
6. **Git 安全紀律**：每次重大改動前確認當前工作區乾淨；每完成一個可編譯、可試玩的里程碑立即 `git commit` 備份，嚴禁無版控大幅度重構或刪除專案資料夾。

---

## 4. 專案資產與參考文件索引

| 路徑 | 用途與內容 |
| :--- | :--- |
| `Docs/01_3D_Gauntlet_Design_Blueprint.md` | 完整 3D 賽道、*Orcs Must Die!* 表面吸附規則、三局盃賽計分、異變、12 座陷阱、四層色彩與 Steam 路線圖 |
| `Docs/02_Character_IP_and_Monetization.md` | 方案 C 角色設計、防侵權紅線、6 大換裝插槽與道德營利策略（零 P2W／零抽卡） |
| `Docs/03_UE5_Migration_and_Architecture_Guide.md` | Godot 原型轉 UE 5.9 類別對照表、單位換算（`2m -> 200cm`）、材質與 2060 Super 最佳化指南 |
| `Docs/04_Godot_V2_Lessons_and_QA_Backlog.md` | Godot V2 視覺基準截圖、70%／30% 核心教訓、V1→V2 踩坑清單與 4 項 UE 5.9 待解 P2 改善點 |
| `DesignAssets/ConceptArt/` | 6 張視覺與角色概念圖（主視覺、玩法吸附視角、方案 A–D 角色設定，供 Unreal Canvas / Meshy 參考） |
| `DesignAssets/Fonts/` | SIL OFL 1.1 開源可商用重磅圓體：`GenSenRounded2TW-H.otf` / `GenSenRounded2TW-B.otf` |
| `DesignAssets/UI/` | 3D 擠出立體 Logo（`logo_trap_toy_dash.png`）與 16 張透明 3D Cycles 圖示（`icons/*.png`） |
| `DesignAssets/Textures/` | 3 張 512×512 無縫抱枕倒角地磚貼圖（`tile_ivory_albedo.png`、`tile_slate_albedo.png`、`tile_normal.png`） |
| `DesignAssets/PrototypeModels_GLB/` | 35 件舊原型 `.glb` 模型（僅供尺寸、關卡比例與插槽參考，不作為最終美術） |
| `DesignAssets/PrototypeScreens_V2/` | 4 張 Godot V2 實機截圖（主選單、部署吸附、競速、即時 3D 頒獎台），作為 UE 5.9 必須超越的視覺底線 |
| `ReferencePrototype/godot_reference/` | 已通過 874 項邏輯斷言驗證的 6 支參考腳本（多語系字典、三局盃賽計分、賽道 1 佈局、跳躍物理參數、陷阱冷卻與狀態機） |
| `.agents/skills/` | 5 套針對 UE 5.9 升級的專屬技能：`game-art-ui-director`、`game-feel-physics-engineer`、`gameplay-retention-architect`、`qa-experience-verifier`、`steam-monetization-strategist` |

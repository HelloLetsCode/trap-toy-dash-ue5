# Trap Toy Dash — Godot 原型轉 Unreal Engine 5.9 架構與遷移指南

本文件提供給 Windows 本機的 Antigravity App 代理與開發者使用，將已通過 **874 項邏輯斷言驗證** 的 Godot 參考腳本（位於 `ReferencePrototype/godot_reference/`）精準對應至 **Unreal Engine 5.9**（C++ 主架構＋輕量 Blueprint／CommonUI 殼層），並兼顧 **NVIDIA RTX 2060 Super（8 GB VRAM）** 效能基準。

---

## 1. 單位、座標系與碰撞通道換算

| 項目 | Godot 參考原型 | Unreal Engine 5.9 規範 |
| :--- | :--- | :--- |
| 長度單位 | `1.0` = `1m`（`-Z` 為前進方向、`Y` 為向上） | **`100.0` = `1m`**（`X` 為前進、`Z` 為向上，建議全程保持一致） |
| 陷阱／地磚網格 | `2m × 2m`（`FLOOR_COLS = [-4, -2, 0, 2, 4]`） | **`200cm × 200cm`**（五欄橫向中心：`[-400, -200, 0, 200, 400]`） |
| 賽道 1 全長／終點 | `FINISH_Z = -138.0m`、`FINISH_Y = 1.0m` | `~13800cm`～`16000cm`，終點平台抬高 `100cm` |
| 檢查點 | `CP1 = -64m`、`CP2 = -100m` | `CP1 = 6400cm`、`CP2 = 10000cm` |
| 墜落重生線 | `VOID_KILL_Y = -10.5m` | `KillZ = -1050.0`（於 `World Settings` 與 `GameMode` 同步處理 `1.5s` 重生） |
| 即時 3D 頒獎台 | `(0, 6.0, -172.0)`，前 3 名高 `1.60 / 1.10 / 0.78m` | 獨立舞台區（距離主賽道 `~3400cm`），基座高 `160 / 110 / 78cm` |
| 陷阱吸附射線通道 | Physics Layer `8`（`TRAP_SOCKET_MASK`） | 新增自訂 Trace Channel **`ECC_GameTraceChannel1`（`TrapSnapSurface`）**，專供準心掃描地板／側牆／頂樑插槽 |

---

## 2. 參考腳本 -> UE 5.9 C++ 類別對應表

> **原則**：核心規則、物理、狀態機與連線同步（Replication）一律寫在 **`Source/` C++**；Blueprint 僅負責綁定 SkeletalMesh、Material、Niagara 與 Sound 參考，維持 Git Diff 乾淨且節省 MCP Token。

| 參考腳本（`ReferencePrototype/godot_reference/`） | UE 5.9 建議類別 | 關鍵職責與連線（Replication）設計 |
| :--- | :--- | :--- |
| `autoload/match_state.gd` | **`ATrapToyGameMode`** + **`ATrapToyGameState`** + **`ATrapToyPlayerState`** | Replicated 三局盃賽狀態機（`LOBBY -> PREP -> RACE -> HEAT_RESULTS -> CUP_END`）、陷阱跨局保留陣列、第 3 局異變與 `2×` 分數、2–3 人窄道縮放、落後 ≥ `70` 分補 `+1` 陷阱配額、排行榜與頒獎稱號。 |
| `game/game_controller.gd` | **`ATrapToyGameMode`** + **`ATrapToyPlayerController`** | 階段計時、Prep 逾時自動補放、輸入模式切換（`GameOnly` / `UIOnly`）、`Esc` 暫停管理、再戰（Rematch）由 Server 重置並同步。 |
| `game/toy_racer_3d.gd` | **`AToyRacerCharacter`** + **`UToyMovementComponent`** | 繼承 `UCharacterMovementComponent` 實作非對稱重力、可變跳高、飛撲肚皮滑行、彈性推擠與 `1.5s` 檢查點重生；搭配真實 **Skeletal Mesh + Animation Blueprint** 與 `FCharacterCosmeticLoadout`（6 插槽）。 |
| `game/course_sky_dash.gd` | **`ACourseSkyDashActor`** + **`ATrapSlotVolume`** | 賽道 1《雲霄彩虹衝刺》佈局、5 組預設動態機關（各自具 `0.45s` per-player 冷卻）、183 個 `200×200cm` 吸附插槽、Open Clearance Lane 驗證與即時 3D 頒獎台（含 96+ 片 Niagara 彩紙）。 |
| `game/surface_trap_3d.gd` | **`ATrapBase`**（及其 6 種資料／子類） | 伺服器權威生成、依表面法線旋轉 `90°`、全息青／紅預覽材質、6 座核心陷阱物理衝量與擊倒／連擊／助攻／自坑歸因事件。 |
| `autoload/loc.gd` | **`ST_GameUI`**（UE StringTable） | 將 `loc.gd` 中的 `zh_TW` 與 `en` 字典匯入 UE `StringTable`，所有遊戲標題、按鈕、提示一律引用 Key（預留 `ja`），確保一行即可改名。 |
| （UI 層，待 UE 5.9 新建） | **CommonUI / UMG Widget 套件** | 匯入 `DesignAssets/Fonts/GenSenRounded2TW-H/B.otf`、`logo_trap_toy_dash.png` 與 `icons/*.png`；採厚實 3D 凸緣按鈕、雲白 `260px` 對齊設定頁與底部輕量頒獎托盤。 |
| （連線層） | **Online Subsystem Steam**（或 Null LAN） | 開發與雙開測試使用 `OnlineSubsystemNull`（ENet/UDP LAN）；Steam 上架前啟用 `OnlineSubsystemSteam`（AppID `480` Spacewar 測試大廳與 P2P）。 |

---

## 3. 核心物理與計分基準常數（可直接移植）

### A. 角色手感參數（來自 `toy_racer_3d.gd`，已換算為 UE `cm`）
- 水平移速：`MOVE_SPEED = 840 cm/s`（Prep 勘查模式 `1.8×` = `1512 cm/s`）
- 跳躍初速：`JUMP_VELOCITY = 1140 cm/s`
- 非對稱重力倍率：上升 `1.0×`、頂點滯空（`|Velocity.Z| < 260 cm/s`）**`0.52×`**、下落 **`1.55×`**
- 可變跳高鬆手截斷：`JUMP_CUT_MULT = 0.62`
- 土狼時間／跳躍緩衝：`0.12s` / `0.12s`
- 飛撲衝刺：前速 `1320 cm/s`、微拋 `480 cm/s`、落地肚皮滑行 **`0.28s`**、彈起 `380 cm/s`、回復 `0.45s`、冷卻 `0.85s`
- 推擠（Shove）：範圍 `165 cm`、冷卻 `0.70s`
- 角色軟彈性碰撞：半徑 `78 cm`、高度容差 `105 cm`、衝量 `220–480 cm/s`、冷卻 `0.16s`
- 阻尼彈簧擠壓拉伸：剛性 `k = 180`、阻尼 `d = 14`、縮放夾限 `[0.65, 1.40]`
- 加速帶：`1.90×` 速度持續 `0.80s`
- 檢查點重生：`1.5s` 延遲＋`1.2s` 透明無敵保護

### B. 三局盃賽計分參數（來自 `match_state.gd`）
- 4–8 人排名分：`[100, 80, 65, 50, 40, 30, 20, 10]`（第 3 局 **×2**）
- 2–3 人排名分：`[100, 65, 35]`（第 3 局 **×2**）
- 直接擊倒：`+15`（冷卻 `5.0s`）
- 連擊窗口 `3.0s`：啟動者 **`+15`**、終結者 **`+25`**
- 推擠助攻窗口 `2.0s`：**`+10`**
- 自坑扣分：**`-5`**（第 3 局 `-10`）
- 落後追分門檻：`>= 70` 分（補 `+1` 陷阱配額）

---

## 4. 真 3D 美術升級管線（徹底擺脫程式方塊感）

1. **角色與動畫**：
   - 使用 `DesignAssets/ConceptArt/char_concept_c_block_zodiac.jpg` 作為參考圖，透過 **Unreal Canvas / Meshy / Tripo** 生成圓角方塊軟膠主體與 6 款生肖頭套／尾飾（確保手部為圓潤連指球掌，無 C 型爪與頂部凸粒）。
   - 綁定單一共用骨架，從 **Mixamo** 或 **UE5 Mannequin Retargeter** 導入真實骨架動畫（Idle、Run Waddle、Jump、Fall、Dive、Tumble、Victory Dance），建立 `ABP_ToyRacer` 與 6 個 Attachment Socket（`Socket_Head`, `Socket_Face`, `Socket_Torso`, `Socket_Back`, `Socket_KO`, `Socket_Emote`）。
2. **場景與道具**：
   - 透過 **Unreal MCP Fab 工具** 搜尋風格化晴空玩具道具（熱氣球、風車、充氣圓柱、雲朵、浮島樹木），不足之處再由 Unreal Canvas / Meshy 補足。
   - 地磚直接使用 `DesignAssets/Textures/tile_ivory_albedo.png`、`tile_slate_albedo.png` 與 `tile_normal.png`，並於 `M_VinylToy` 主材質加入柔和冷天藍 AO 暗部著色（`#ADCEF9`）與奶油色 Fresnel 邊緣光。
3. **UI 資產直接沿用**：
   - 直接匯入 `DesignAssets/Fonts/GenSenRounded2TW-H.otf`、`GenSenRounded2TW-B.otf`、`DesignAssets/UI/logo_trap_toy_dash.png` 與 `DesignAssets/UI/icons/*.png`（全部皆為現成高光 3D 透明 PNG）。

---

## 5. RTX 2060 Super（8 GB VRAM）最佳化清單

- 編輯器常態使用 **`Scalability: High`**（勿常態開 `Cinematic`）。
- 關閉不必要的重度光追反射與過高解析度體積雲，改以 **明亮 `SkyAtmosphere` + `Lumen` + 風格化實體雲朵網格** 獲得更乾淨且更快的 *Fall Guys* 質感。
- 貼圖預算：角色 `1024×1024`（英雄主體最多 `2048`）、地磚與牆面 `512–1024`、UI 圖示 `256–512`（Logo `1024×512`）。
- 定期執行 `stat unit` / `stat gpu`，確保 `1280×720` 與 `1920×1080` 下維持穩定 **60 FPS+** 且 VRAM 佔用低於 **6.5 GB**。

---

## 6. 建議里程碑開發順序（透過本機 Unreal MCP 推進）

1. **M1（灰盒＋真角色動畫＋跳躍手感）**：確認 MCP 連線與 Git 基準 Commit -> 建立 `AToyRacerCharacter`、`UToyMovementComponent` 與 `ABP_ToyRacer` -> 導入 `DesignAssets/PrototypeModels_GLB/` 僅作尺寸參考建立賽道 1 灰盒與 5 組動態機關 -> PIE 實測手感與截圖驗收。
2. **M2（OMD 表面吸附與 6 座核心陷阱）**：建立 `TrapSnapSurface` 通道、`200×200cm` 網格插槽、`R` 旋轉 `90°` 青紅全息藍圖、保留車道檢查，並實裝 6 座陷阱與 Niagara 衝擊特效。
3. **M3（三局盃賽＋Listen Server 多人＋頒獎台）**：實裝 `ATrapToyGameState` 計分／連擊／異變／`1.5s` 重生、LAN 雙開測試、以及開放式即時 3D 頒獎台（含 Niagara 彩紙）。
4. **M4（Fab／Unreal Canvas 真美術替換＋CommonUI＋QA 簽核）**：替換最終 3D 模型與 `M_VinylToy` 主材質、完成 `ST_GameUI`（`zh_TW` / `en`）與雲白 `260px` 對齊選單，依 `qa-experience-verifier` 完成全畫面截圖與 2060 Super 效能驗收（**0 P0 / 0 P1**）。

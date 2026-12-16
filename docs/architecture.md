---
title: A07F02 3D 模型架構
date: 2026-12-16
version: 2.10.1
---

# 系統架構

單一靜態 HTML 檔，沒有後端與資料庫；另有 PWA 用的 manifest、service worker 與圖示，可加入手機主畫面並離線開啟。牆、門窗、柱與管道間的尺寸集中在 module script 開頭的「平面定義」區塊（依客戶單元圖 DWG 讀取，公分），房間、家具、樑、門片都由它推算；單位為公分，座標沿用 Sweet Home 3D 檔（x 向東、y 向南）。使用者的設定存在瀏覽器 localStorage。

## 架構圖

```mermaid
flowchart LR
  A[index.html] --> P0[平面定義 WL OP COL KIT]
  P0 --> B[推算資料 WALLS ROOMS BEAMS PARTS DOORS SLIDERS]
  A --> C[UI 面板 依區域分組的選單與滑桿]
  B --> D[建模函式 buildWall buildBeams buildJoinery box ell]
  C --> E[狀態 partition kitchen 預設原始隔間 living diningMode beamMode]
  E --> D
  E --> K[localStorage 設定存檔]
  K --> E
  D --> F[three.js Scene]
  F --> G[WebGLRenderer 與陰影]
  F --> H[CSS2DRenderer 文字標籤]
  C --> W[室內漫遊 walk]
  W --> F
  W --> DR[門片與拉門自動開關]
  DR --> F
  M0[A07F02_ikea_models.js IKEA glb] --> L0[GLTFLoader 與 DRACOLoader]
  L0 --> D
  I[jsDelivr three 0.160.0] --> A
  J[GitHub Pages] --> A
  MF[manifest.webmanifest 與 icons] --> A
  SW[sw.js service worker 快取] -.-> A
  SW -.-> I
```

## 流程圖

```mermaid
flowchart TD
  S[開啟頁面] --> L[載入 three.js 與字型]
  L --> M[建立地板 花台 固定設備 洞洞板]
  M --> R[rebuild 依剖切高度與隔間狀態產生牆 樑 弧形天花板]
  R --> T[buildTV buildLayout buildDining]
  T --> P[loadSettings 套用上次的設定]
  P --> U[render loop]
  U --> V{使用者操作}
  V -->|切換隔間 玻璃帶 樑| R
  V -->|切換家具擺法| T
  V -->|陽光滑桿| X[更新太陽位置與色溫]
  V -->|進入室內| Y[漫遊模式 完整牆高 顯示天花板 停用 OrbitControls]
  Y -->|點畫面| Z[碰撞檢查後走一步]
  Z --> DD[走近門時自動開門]
  Z --> U
  Y -->|離開室內| R
  X --> U
  V -->|旋轉縮放| U
  V -->|區塊立面 選單或立面按鈕| EV[elevView 相機退到視野角 35 的距離 視線水平]
  EV --> CP[setClip 全域剪裁平面切掉相機側]
  CP --> U
  U -->|轉離立面超過 60 度或越過剖切面| FR[checkTurnAway 清掉剖切 選單改自由視角]
  V -->|輸出圖片| SH[exportImage 放大繪圖緩衝 離線繪製 toBlob 下載 PNG 再還原]
  SH --> U
```

## 資料模型

沒有資料庫，因此沒有 ER Diagram。主要資料結構：

| 常數 | 內容 |
|---|---|
| WL / lo() / hi() | 平面定義：每道牆的中心線與厚度；lo、hi 取牆的兩側面 |
| OP / COL / KIT | 平面定義：門窗開口、柱與管道間、廚房設備尺寸 |
| WALL_H / SLAB_T / WALL_TOP | 室內淨高 306（2026-11 實測）、樓板厚 15、牆頂 321 |
| MB_BOX / mbBox | 主臥沿北牆的包管（假樑）與門內走道平釘天花的範圍與開關 |
| PIPE_Z / PIPE_R | 天花板明管與 VAF 風管的管中心高（淨高 − 10）與半徑 |
| CEIL / ceilH / B1_FLAT / b1Ceil | 各房間天花板高度（廚房、浴室降板；臥室一與走道平釘 278 由面板切換，崁燈跟著；玻璃帶頂不跟天花板、停在樑底） |
| BEAM_TOP / BEAM_BOTTOM | 樑頂（與牆頂切齊）、樑底離地（暫定 270） |
| WALLS | 由 WL、OP 推算的牆段：外牆面方向、端點外延、開口（門窗位置、窗台、楣樑、門窗形式） |
| BEAMS | 樑的平面範圍；ext 表示在外牆以外、用外牆磚材質 |
| PARAPETS / PLANTERS / SHAFTS / CANOPY | 女兒牆、花台、管道間與柱、陽台弧形天花板（頂面齊樓板頂，底面低於室內天花板 drop，藏 VAF 排風管） |
| ROOMS / FLOOR_PATCHES | 房間地板矩形、材質、尺寸與面積；牆下補片與門檻 |
| PARTS / GLASS_BAND / glassTop / waistOf | 臥室一北牆可切換頂部玻璃帶的牆段；玻璃帶頂 = 樑底（BEAM_BOTTOM）與臥室一天花板取較低者、玻璃內淨高預設 45（0～樑底 − 44、5 的倍數）、切割開口 openH = 玻璃淨高 ＋（展示櫃時）底板 4、牆頂 waistOf = 玻璃帶頂 − 開口（展示櫃 221、純玻璃帶 225）（西牆與木門不在內） |
| ENTRY_BENCH / entryRodPitch / entryRodX | 玄關櫃前段穿鞋椅方案：座面 45、座下兩抽屜、懸空 25；兩支壁掛側拉吊桿 rodH 160（2026-12-11 由 150 抬高，暫定；上櫃底 170 不動）、rodLen 33（到座面前緣）、由南牆朝客浴方向伸出，前段長 95.4 ÷ rods 2 = 47.7、中心 x = fx0 + 47.7 × (i + 0.5)；薄上櫃 170～306 深 30；匯出 entry.rodH／rods／rodLen／rodPitch |
| ENTRY_BACK_NICHE / entryBack / entryBackCfg / setEntryBack | 玄關櫃後段方案（預設 niche，可切 closed）：中空層 90～135（橡木檯面厚 3、頂板厚 2、頂板底 LED；兩側不封板：後段側板與前段交接側板只做 0～87 與 137～306 兩段、檯面與底板整櫃寬、背板保留，下櫃落地、上櫃為吊櫃；常數由公式推導）、抽屜列 72～87 左右兩個（櫃寬中央分割、淨高 15）、下櫃層板 24/47/72、中櫃 137～262 整寬鞋層板 162/186/211/236（hang false：無中隔板與吊掛，門片在櫃寬中央分割）、上櫃 262～306（層板 285）、把手 57/194.5/277；closed = ENTRY_BACK 原值；匯出 entry.backNiche／backHang／backNicheOpenSides／backNicheZ／backNicheH／backDrawerZ／backDrawerH／backDrawers |
| SHOWCASE / caseOn / caseMinBand / caseGlassH / caseDoorH / caseEndGap / caseLen / caseChannel / caseEndD / caseDoorW | 樑下展示櫃（預設開啟，partition.showcase）：客廳側上下槽外面 y = 落地窗開口南緣 OP.livDoor[1]（牆面外 20、櫃深 30）、長 235（東端留 10 不貼落地窗牆，與西端對稱，留空處原牆不切、到樑底（第 15 輪：北牆只切割頂部開口、下方牆體保留））、客廳側固定玻璃單片膠合（panes 1，panelsOf 在展示櫃時回 1）、木作底板厚 4、兩端玻璃側板厚 0.8（endMat glass，同客廳側玻璃，深 caseEndD = 櫃深 − 槽深：無框 26.5、有框 25）從客廳側槽／框後面（caseChannel：無框 3.5、有框 5）一路到書房側推拉門、書房側 2 片推拉玻璃在兩側板之間（櫃內開口 233.4、每片 caseDoorW 119.7，上下軌 3.5、重疊 6）；玻璃淨高 ≥ 10 才成立，否則以純玻璃帶畫；匯出 bed1.showcase（v 14） |
| living / LIVING_AXIS / PART_CENTER / TV.cx | 電視位置：壁掛隔間牆時電視、電視櫃、沙發、咖啡桌對齊 `GRILLE_CENTER` 680.6（走道轉角到格柵西緣；格柵關掉時用隔間牆客廳面中點 PART_CENTER 695.6），靠北牆時用客廳中軸 656.9；MILSBO 玻璃門櫃內定不放（living.vitrine） |
| GRILLE / grilleOn / grilleTop | 電視牆東端木格柵（2026-12-16，living.grille 預設 true、互換時不做）：x 793.1（東側大樑內緣）～客廳東外牆面，深色底板＋直條（條數由寬與目標縫推得、兩端齊邊），頂 = 臥室一北牆有頂部開口時 waistOf()、實牆時 BEAM_BOTTOM；匯出 v15 `tvWall.grille` |
| LAYOUTS / DINING / TV / SOFA / COFFEE / VITRINE | 家具配置與 IKEA 尺寸 |
| VIEWS / ELEV / elevView / setClip | 全屋視角（鳥瞰、俯視、餐廳看客廳，視野角 40）與六組區塊立面（每組 dir、wallFace、span、z、frontPlane、section 由平面常數推導；套用當下依畫面長寬比算相機位置，退到視野角剛好 ELEV_FOV_TARGET 35 的距離，可在房間外；`renderer.clippingPlanes` 放一個固定在世界座標的平面，把剖切線 section + 3 cm 相機側的東西全部切掉；fail-closed：未知 key 或算不出來就不動相機、規格不合法就不剪） |
| exportImage / EXPORT_SCALES / EXPORT_MAX_PIXELS | 高解析度輸出：倍率 2／3／4（存設定 shot），輸出尺寸 = CSS 尺寸 × 倍率，上限 = min(maxTextureSize, MAX_RENDERBUFFER_SIZE, MAX_VIEWPORT_DIMS) 與像素預算 3,200 萬（超過自動降倍、最低 2）；`setDrawingBufferSize(W, H, 1)` → `render` → `toBlob` → finally 還原；放大後緩衝尺寸不符或 context 遺失就不下載（fail-closed） |
| VAF / VAF2 | 客廳與廚房天花板靜流風機（DWG 位置）：機身、進風格柵、進氣與排風管路徑、嵌在陽台天花板的出風口格柵 |
| CEIL_PIPES | 天花板明管（DWG 風管圖層＋照片）：平面折線、管徑、高度、末端彎頭、較低的續接段、露台天花板出風格柵或弧形天花板立面的魚眼罩（tube 畫水平圓管、soffitGrille 畫格柵、cap 畫魚眼罩） |
| LIGHTS / PENDANT | 客戶單元圖的燈具位置與類型（平頂燈、崁燈、壁燈、景觀燈、出線口）；餐廳吊燈（IKEA VÄXJÖ）的吊點、尺寸、電線長度、吊法（掛鉤繞線或出線延伸）與原出線口 |
| LIVING_N_OUTLETS / SOUTH_OUTLETS / KITCHEN_WALL_DEVICES / B1_WALL_DEVICES / MB_WALL_DEVICES | 牆上原有的開關插座；依擺法判斷是否移位（原位上色、新位置綠色）；臥室一北牆只切割頂部、下方牆體保留，牆內插座原位不動（2.3.4 起不再有原位重新安裝的綠框） |
| CHECKS | 待確認數值清單（勾選狀態存 localStorage，鍵 CHECKS_KEY） |
| CARPCAB / ENTRY_CAB / ENTRY_BENCH / PEGBOARD / DIST_BOX | 木作吊櫃、玄關櫃（前段穿鞋椅或原鞋櫃，面板切換）、洞洞板、餐廳北牆配電箱（上電力分電箱＋下宅內配線箱，尺寸依照片換算）與木作包板 |
| DOORS / SLIDERS / DIN_DOOR | 平開門片（鉸鏈、開啟方向）與橫拉門片，室內漫遊時自動開關；後陽台鋁門的門檻與框頂高（照片換算） |
| IKEA_MODELS / placeModel | IKEA 3D 模型（base64 glb）與擺放函式：依牆面對齊、朝向、必要時縮放；讀不到時改畫方塊 |
| SETTINGS_KEY | localStorage 設定存檔的鍵（逐欄位驗證後套用） |
| sw.js CACHE / PRECACHE / CDN_HOSTS | service worker 的快取名稱（升版用）、預先快取的同網域檔案、採 cache-first 的 CDN 網域 |

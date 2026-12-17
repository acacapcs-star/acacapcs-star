
# 藍宥欣 Yu-Shin Lan

高中生。寫 C++ 與 Python，主要做遊戲 AI、強化學習、醫療影像測量，以及一個情緒健康App。

比起把東西做出來，我更在意能不能說清楚它哪裡不成立。所以每個 repo 都會記錄失敗的實驗、放棄的構想，以及與比賽版本之間的落差。

下方表格中的深色連結皆可直接點擊開啟（包含各專案程式碼、簡報、Demo 影片與 HackMD 技術筆記）。

## 一條貫穿的線

六個專案做的其實是同一件事：區分「我以為的」和「實際上的」。
- **坦克**：25 項單元測試全部針對獎勵函數。因為方向判斷寫錯不會報錯，訓練照跑、loss 照降，agent 卻永遠學不會瞄準
- **地牢 Dungeon**：自己的測試裡滿血通關，課程成績卻是 33 分。結業後用官方測資逐題比對，公開測資從 0/10 修到 10/10，找出 6 個「每一步單獨看都對，放進順序就錯」的 bug
- **lii**：web 版首次載入慢，附 7 天、n=66 的實測數據，而不是含糊帶過
- **拉密**：原本規劃遞迴窮舉找最佳解，但為了讓安全回滾鎖每一步可控，改成迭代貪心。`solveRummikub` 保留介面但未實作——這個決定被明確記錄下來，而不是悄悄消失
- **YTP**：場景偵測是對固定地圖調參，換地圖就退化。這個 trade-off 是刻意的，也寫在 README 裡
- **測顱影像AI**：角度算得出來不等於算得準。我用蒙地卡羅模擬（假設標記點誤差 1.5 px）發現，同樣的點誤差，傳到臂長較短的角度上會被放大好幾倍。所以我主張對每一項測量分別估計不確定度，而不是只報一個平均誤差。

## 專案

| 專案 | 一句話 | 我的角色 | 語言 |
| --- | --- | --- | --- |
| [rummikub-ai-agent](https://github.com/acacapcs-star/rummikub-ai-agent) | 拉密遊戲引擎與 AI Agent，含「大風吹」全域重組演算法。對 baseline 千場測試 82% 勝率 | 個人（資芽大作業二之延伸） | C++ |
| [lii](https://github.com/acacapcs-star/lii) | 分級式 AI 情緒健康應用。核心設計：風險越高，系統說得越少 | v1 四人團隊 → v2 起獨立迭代開發 | Dart / Flutter |
| [ytp-arena-agent](https://github.com/acacapcs-star/ytp-arena-agent) | 2026 YTP 競技場自主 agent。場景偵測 → 候選過濾 → beam search → MPC 控制 | 隊長，策略程式碼由我撰寫 | Python |
| [TankMan-RL-Agent](https://github.com/acacapcs-star/TankMan-RL-Agent) | 用 PPO 訓練坦克決策系統，拆成瞄準／追擊／補給三個子任務 | 三人團隊，我負責 RL 模組 | Python |
| [dungeon-agent](https://github.com/acacapcs-star/dungeon-agent) | 資訊之芽一階大作業：回合制地牢引擎與「區域壓力場」AI agent，附結業後的除錯檢討 | 個人 | C++ |
| [math-cpp-portfolio](https://github.com/acacapcs-star/math-cpp-portfolio) | 數理解題紀錄：預處理、BFS 連通性、三維枚舉、離散化誤差控制 | 個人 | C++ |
| [cephalometric-analysis](https://github.com/acacapcs-star/cephalometric-analysis) | 測顱 X 光頭影測量:從標記點座標計算 18 項臨床測量,含 Monte Carlo 誤差分析與 Tweed 幾何自檢 | 跨校牙醫×資工合作,負責量測與誤差分析（CS 測） | Python |

## 競賽與獎項

依規模分級：國際 → 全國 → 大學主辦營隊。

### 國際

| 年 | 賽事 | 成績 | 角色 |
| --- | --- | --- | --- |
| 2026 | 第七屆美國AII達文西國際發明展暨發明競賽 | 金牌（作品：lii v2） | 獨立 v2 迭代開發 |
| 2026 | IOAI 國際人工智慧奧林匹亞 台灣選拔 | 通過書面審查，進入複選筆試，差5分進選手營一階 | 個人 |

### 全國

| 年 | 賽事 | 成績 | 規模 | 角色 |
| --- | --- | --- | --- | --- |
| 2025 | PUPC Taiwan 私立大學程式競賽 | 銀獎 | 高中職新星組 | 個人，負責核心邏輯與思路拆解 |
| 2026 | 第 23 屆育秀盃創意獎 高中職 AI 應用類組（作品：PsyGuard AI，即 lii v1） | 苗豐強科技創新獎（不分類，714 件中僅 3 隊；師生共同獲頒）＋ 高中職 AI 應用類組佳作（60/714） | 全國 714 件 | 四人團隊，我負責技術問答、簡報與決賽答辯 |
| 2026 | YTP 少年圖靈計畫 AI Agent 對戰賽 | 初賽 23/99 → 複活挑戰賽 2/35 → 決賽 | 全國 | 隊長（3 人），策略程式碼由我撰寫 |
| 2026 | 資訊之芽 C++ 語法班 二階大作業（拉密 AI） | 49.8 / 50，該屆全台語法班最高分 | 全台語法班，二階結業 17 人 | 個人 |

### 語文類

| 賽事 | 成績 | 規模 |
| --- | --- | --- |
| 全國高級中等學校閱讀心得寫作比賽 | 特優 | 全台高一生參與 |
| 外交小尖兵英文種籽隊 | 優等 | 約 15 隊 |
| TOEIC | 藍++ 845 | 2026/9/20 場次全台考生 |

### 大學主辦營隊

| 年 | 賽事 | 成績 | 規模 | 角色 |
| --- | --- | --- | --- | --- |
| 2025 | FunAI Winter Camp 坦克大作戰 | 程式實作第一名 | 39 組；清大／成大／陽明交大／臺科大主辦 | 3 人團隊，我負責 RL 模組 |
| 2025 | 台灣半導體 IC 營（Synopsys Taiwan × 交大校友總會） | 邏輯實作傑出獎第二名、溝通與闡述表現獎第二名 | 最終成果發表；全國國高中生與國際學校 | 團隊，我負責 logic gate 電路與優化，並將抽象化的四子棋轉為具體應用 |
| 2026 | IONC 清大資奧研習營 結業小組挑戰賽 | 18/29 | 全國高中職 | 隊長（3 人），負責思維邏輯拆解與重組最佳解 |

## 研究與培訓

| 年 | 項目 | 主辦 | 內容 | 備註 |
| --- | --- | --- | --- | --- |
| 2026 起 | 測顱影像AI：頭影測量與誤差分析 | 醫學大學牙醫研究團隊 × 大學資工實驗室 | 頭影測量指標計算與蒙地卡羅誤差傳播；主持跨領域雙語會議 | CS 測負責人；詳見下節 |
| 2026 | TAICA 課程助教研習營：機器導航與探索 · 模仿式學習與機器人操縱 | TAICA 聯盟／清大·成大·陽明交大資工系／臺科大 AI 跨域所（教育部指導） | ROS、SLAM 與導航、物件辨識、模仿式學習訓練機器人取放任務 | 第二階段限額 30 人，唯一高中生 |
| 2026 | IONC 清大資奧研習營 | 清華大學 | 演算法：複雜度、資料結構、DP、圖論、數論與組合、賽局 | 受到審查智囊團的極度肯定——總召寄信證明 |
---


## 連結清單

PDF 版的學習資料表中，連結無法/不一定可直接點擊。以下整理所有作品與佐證資料的連結。

### 專案程式碼

| 內容 | 連結 |
| --- | --- |
| 拉密 AI Agent（資訊之芽二階大作業延伸） | [GitHub](https://github.com/acacapcs-star/rummikub-ai-agent) · [詳細資料](https://drive.google.com/drive/folders/17GiNeIeJsEVXAvE4xfGt_ykxi-KK-Dxg?usp=sharing) |
| 地牢英雄 Dungeon Agent（資訊之芽一階大作業） | [GitHub](https://github.com/acacapcs-star/dungeon-agent) · [詳細資料](https://drive.google.com/drive/folders/1CD0Ty97yHZuTU6rm9uw9k7bkT4KE6FRx?usp=sharing) |
| lii 情緒健康 App v2 | [GitHub](https://github.com/acacapcs-star/lii) |
| TankMan 坦克大作戰 RL Agent | [GitHub](https://github.com/acacapcs-star/TankMan-RL-Agent) · [FunAI 詳細說明](https://drive.google.com/file/d/1V3cckepyEaNcHFRyVfeu8Q8ItqYAy5xl/view?usp=sharing) |
| YTP 少年圖靈 AI Agent | [GitHub](https://github.com/acacapcs-star/ytp-arena-agent) |
| 數學解題作品集 | [GitHub](https://github.com/acacapcs-star/math-cpp-portfolio) |
| 作品總覽文件 | [Google Drive](https://drive.google.com/file/d/1c9UHSMRdabkAZ_H6xwbQ9E0demYQP567/view?usp=sharing) |

### 競賽簡報與海報

| 內容 | 連結 |
| --- | --- |
| lii– 情緒健康 App v2 達文西國際發明展暨發明競賽簡報 | [Google Drive](https://drive.google.com/file/d/1G6U1kBfwChgna-WFHcQ49T828gVUuk7j/view?usp=sharing) |
| lii– 情緒健康 App v2 達文西國際發明展暨發明競賽 Demo 影片 | [YouTube](https://youtu.be/5umRRZVvEvk) |
| 育秀盃備賽投入證明（指導老師出具） | [Google Drive](https://drive.google.com/file/d/1hD5otjYDsmEoZ7i5sLVh_2YgcdjZCxc7/view?usp=sharing) |
| 台中市教育局對 lii v2 的行政指導回函 | [Google Drive](https://drive.google.com/file/d/13GRgMr8VnZr1vB89l6Ojg_oBfOxVY6W9/view?usp=sharing) |
| 第 23 屆育秀盃創意賽決賽簡報（PsyGuard AI） | [Google Drive](https://drive.google.com/file/d/1XAXdHfhEDtQQUdKRPOKB_UIXeg15t_Fz/view?usp=sharing) |
| 第 23 屆育秀盃決賽入圍影片 | [YouTube](https://youtu.be/dcJJnQ3q3RE) |
| lii– 情緒健康app 海報 | [Google Drive](https://drive.google.com/file/d/1SnPYNqzwuASP9iCpTkHBjXJXU_GWII5m/view?usp=sharing) |
| 台灣半導體 IC 營：四子棋詳細說明 | [Google Drive](https://drive.google.com/file/d/1FKepWpDMLTwfZVywW1AMc6RnH8Jngem-/view?usp=sharing) · [營隊資料](https://drive.google.com/drive/folders/14hhr9SR_fk5rdMRpdHOL8SuospxMxPfJ?usp=sharing) |
| 外交小尖兵英語種籽隊選拔 | [Google Drive](https://drive.google.com/file/d/1apvVwHQ1VrndTryI4obzk26AgPD-Cg9o/view?usp=sharing) |

### 解題紀錄

| 內容 | 連結 |
| --- | --- |
| 解題帳號 `olivialan` 總覽 | [Google Drive](https://drive.google.com/file/d/1CYa5RudK47L5y6N_2iYhEo0imSCjW6zF/view?usp=sharing) |
| NTUCPC 精選解題紀錄 | [Google Drive](https://drive.google.com/file/d/1vaEdYv8NIrIzqF49nCD53BU_JaE23PGa/view?usp=drive_link) |

### 技術筆記與互動展示

| 內容 | 連結 |
| --- | --- |
| Flutter 框架基礎 | [HackMD](https://hackmd.io/@acacapcsStar/B1gjbe1QPfx) |
| Flutter（11 章節） | [HackMD](https://hackmd.io/@acacapcsStar/BysFlsROGl) |
| Dart 語言基礎（12 章節） | [HackMD](https://hackmd.io/@acacapcsStar/ByZJxQ4wGg) |
| Dart 語言進階 | [HackMD](https://hackmd.io/@acacapcsStar/HyiZx1mPfl) |
| 狀態管理互動演繹 | [線上展示](https://monumental-manatee-25d736.netlify.app/state-demo.html) |

### MISLAB NOTION自行整理之筆記
| 內容 | 連結 |
| --- | ---|
| 機器學習基礎 | [HackMD](https://hackmd.io/@acacapcsStar/r1Yerq2TGe) |
| 深度神經網絡 |[HackMD](https://hackmd.io/@acacapcsStar/rJ71WaCTMe)|
| RNN與注意力機制|[HackMD](https://hackmd.io/@acacapcsStar/SkHQ1a0Tzg)|
| Pose Estimation|[HackMD](https://hackmd.io/@acacapcsStar/HkeK2nATzx)|
| Reinforce Learning|[HackMD](https://hackmd.io/@acacapcsStar/rkHEirrx7x)|
| Reinforce Learning下|[HackMD](https://hackmd.io/@acacapcsStar/r17HnCqxXg)|

### 研究與研習

| 內容 | 連結 |
| --- | --- |
| 2026 TAICA 進階研習營紀錄 | [Google Drive](https://drive.google.com/drive/folders/1q73yGmF0GUD75-SJJISMVc3VvH_JXCls?usp=sharing) |
| 測顱影像AI 參考的開源程式碼（CL-Detection 2023） | [GitHub](https://github.com/5k5000/CLdetection2023) |
| 成功大學蘇文鈺教授貼文 | [Facebook](https://www.facebook.com/share/p/1Dbiz1FTzU/) |


## 解題紀錄

| 平台 | 帳號 | 進度 |
| --- | --- | --- |
| NTUCPC | [olivialan](https://oj.ntucpc.org/users/olivialan) | 76 題 AC（Loop／Array／String／多維陣列／Function 專題） |
| TIOJ（資訊之芽） | [olivialan](https://tioj.sprout.tw/users/olivialan) | 64 題 AC |
| CSES | [olivialan](https://cses.fi/user/347743) | Introductory Problems 6 題；另含 Stick Game（賽局）、Counting Divisors（數論） |
| AtCoder | [olivialan](https://atcoder.jp/users/olivialan) | Boot camp for Beginners：Easy 27/100 · Medium 40/100 |

NTUCPC 的題目中，我挑出 6 題數學性最強的整理成 [math-cpp-portfolio](https://github.com/acacapcs-star/math-cpp-portfolio)。

## 我怎麼練

一開始練 NTUCPC 是為了把語法練熟。家教給我的規定只有一條：不准查 AI——理由是會被 AI 的語法風格帶走，寫出自己不理解的程式碼。

前三分之一的題目，我一題要花 2–3 小時，而且大多是 WA。後來改成先慢下來，按固定順序做：

1. 先寫出大致架構（宣告／輸入／處理／輸出）
2. 註解標出極端值與可能踩的坑
3. 動筆前先分析時間與空間複雜度，避免寫完才發現 TLE

練到三分之一的時候，一題雙重陣列的 DP 讓我第一次做到「3 次以內自我 debug 就 AC」，總共 1.5 小時。之後我開始在每題之前先確認上一次同類型題目 WA 的原因。中段的題目穩定在 45 分鐘到 1.5 小時、3 次以內 AC。

現在的節奏大約是：前 15 分鐘理解題意並找規律、40 分鐘實作（先搭外框再填初始化／計算／轉移）、30 分鐘測試（常態測資與 edge case 分開跑）。

### 三種錯誤，三種處理

| 錯誤 | 我的做法 |
| --- | --- |
| WA | 重新審視邏輯，精簡註解重讀一次 |
| TLE | 換位思考，想辦法把 O(N²) 壓到 O(N log N) 或 O(N) |
| CE | 二分切開排查——把程式碼切一半確認問題在哪一區；檢查大括號是否對稱、分號、以及 float/double 的精度 |

### 一些習慣

- 不用 `<bits/stdc++.h>`，改成 `<iostream>` 加上實際需要的標頭檔。分開寫才知道自己在用什麼
- 大括號一定換行分區塊，不寫一路到底的程式碼
- 變數命名固定：迴圈用 `i, j, k`，累計用 `ans, sum, cnt`

這條「不查 AI」的規則，跟我在專案 README 裡揭露 AI 協助範圍是同一件事的兩面——要能說清楚哪些是自己想出來的，前提是真的有一段時間完全靠自己想。---
## 測顱影像AI：頭影測量與誤差分析

> 本專案統一稱為「**測顱影像AI**」。學習資料表中的「齒顎矯正 AI 專案」、三折頁上的「測顱影像AI」，指的都是這個專案。

**中國醫藥大學牙醫研究團隊 × 清大多媒體實驗室**
2026/9 起 · 進行中 · 預計列名為論文co-author

| 角色 | 負責 |
| --- | --- |
| 牙醫系余教授 | 臨床判讀、資料取用 |
| 資工系胡教授 | 模型設計與程式指導 |
| 牙醫系博士生 | 標記點標註、資料整理 |
| 我 | 量測計算與誤差分析（CS 測）；跨領域／跨語言協調 |

### 我的分工

**資料**：2D 測位頭影 X 光片。藍色為骨骼／解剖點，紅色為軟組織點，由人工標註。

**任務**：從標記點座標計算 18 項常規臨床頭影測量（SNA、SNB、ANB、FMA、Y-axis、Interincisal、FMIA 等），並分析標記誤差會讓每一項量測偏多少。

**資料治理**：資料有 IRB 核准，但限院內使用，所以我到醫院現場作業。這個 repo 裡的程式碼只用我自己編的座標測試，不含任何病人資料。

### 指導方式

這個專案由資工系教授指導，胡教授帶我的方式本身就是我學到最多的地方：

- **先定義問題，再寫程式。** 她要我用由上而下的方式重述專案：最終目標 → 數學式 → 各個元件。任何元件都要說得出它對應到目標的哪一層，說不出來就先不做。
- **討論用投影片，不用訊息。** 每次技術討論前要準備一份簡報，包含四件事：相關的圖、已經做過的方法、得到的結果、要問的具體問題。起因是一次訊息裡「parameter」這個詞可以指網路權重，也可以指頭影測量值，光是釐清它就耗掉了整串對話。
- **沒有規格就沒有實作。** 量測計算必須等臨床端把每一項寫成明確公式才開始，沒有清單就沒有東西可以對照。
- **提案先審，再訓練。** 資料增強不能自己挑了就用，要先整理成提案，經她確認不會破壞標籤正確性才進入訓練。
- **先手動調參，培養直覺。** 超參數搜尋可以交給 AI 工具，但她建議我這個階段先自己手調 learning rate 等參數，才知道哪個參數造成哪個效果。
- **補底層。** 指派我先把 Python／PyTorch 熟起來，我把它當成補「backward 到底在算什麼」這一層，而不是補工具。

### 我的產出

**頭影測量模組**——從標記點座標計算角度與距離。過程中記錄了三個會讓結果錯但不會報錯的陷阱：

| 陷阱 | 為什麼會錯 |
| --- | --- |
| ANB 必須用 `SNA - SNB` | 直接取 A–N–B 三點夾角得到的是無正負號的值，Class III 會被讀成 Class II |
| 角度是尺度無關的，距離不是 | 跨機器時角度可以比，mm 的距離沒有校正標記就不能比；片子上的尺規兩端相距 18 mm，用它把像素換算成毫米 |
| 影像的 y 軸向下 | 所有幾何推導要跟著翻，否則上下顛倒 |

**蒙地卡羅誤差傳播**——把每個標記點按自身的 σ 擾動兩千次重算，回報每一項測量的標準差與 95% 區間。

### 我的方法主張

> 標記點誤差傳播到角度是不均勻的。在模擬中（假設每點誤差 1.5 px），同樣的點誤差在臂長較長的角度上影響小，在臂長較短的角度上被明顯放大。所以「平均誤差幾 mm」說不出任何一項測量到底能不能用——醫師讀的是角度，需要誤差棒的就是角度。這是模擬下的推論，下一步要用人工修正過的真實標記資料驗證。
>
> 同樣的理由，我主張評估基準應該是 inter-observer variability 而不是絕對誤差。「模型與醫師的差距小於兩位醫師之間的差距」是比「誤差 1.3 mm」強得多的結論。

### 我的收穫：訓練標記點模型時的幾個原則

以下是指導討論中修正我觀念的幾個原則：

- **分階段精修可行，但限制在 output 端。** 只用某一個標記點的誤差算 loss 是合法的（loss masking）；但「只更新負責那個點的網路節點」不可行——中間層的特徵是所有輸出共用的分散表徵，那個節點集合並不存在。可以按**結構**凍結（層、backbone），不能按**語意**凍結。
- **Curriculum learning** 是這個想法已被驗證的形式：先整體訓練到粗略正確，再針對需要更準的點細修。
- **離群案例要拿出來看，不是排除。** 模型做最差的那幾個案例是唯一能診斷模型哪裡不行的資料。排除它們只會讓報告的誤差變好看，真實使用時的誤差沒有變。正確做法是找出失敗原因（例如曝光條件差異），再用對應的 data augmentation 處理。
- **資料增強不是把資料變多，是宣告不變性。** 每個 augmentation 都在告訴模型「這個變換不該改變答案」，所以用了一個不成立的不變性，就是在教模型一件假的事。

### 被修正的構想

我提過一個模組化架構：模組 A 快速掃出偏離最大的標記點，模組 B 只對那些跑 forward／backward 加 PPO。

在指導討論中被指出兩個問題：

1. 中間的 top-k 選擇**不可微**，梯度到那裡就斷了，模組 A 永遠收不到梯度
2. 更根本的是，選擇標準本身是**循環的**——要先算出誤差才知道哪些點偏離最大，而誤差要等模組 B 跑完才存在

後來查到的解法：

- **Curriculum learning** 把循環拆成前後相接的兩階段，而不是同時互相依賴。第一輪的誤差就是第二階段的選擇依據。
- **Mixture of Experts** 的 router 正是用 softmax 連續權重取代硬選擇來解不可微：取 top-k 之後按權重加權相加，梯度就流得回 router。另外需要 load-balancing loss，否則 router 會塌縮到單一專家（被選得多 → 訓練得好 → 更常被選）。

方向沒錯，缺的是「選擇不要真的斷開」這個技巧。原始構想與它失敗的理由都保留在紀錄裡。

**另一個教訓：** 我曾把一個關於偵測幾何的問題做進投影片，但沒有先檢查它對應到專案目標的哪一塊，釐清後確認它不是這個專案需要解決的問題。檢查成本是三十秒，我沒做。之後變成固定流程：任何主張上投影片之前，先問它指到專案目標的哪一層。

### 進行中

- **18 項量測的實作**——依臨床端確認的量測清單，用自己編的座標寫測試
- **資料增強方案的提案**——分類哪些變換會破壞標記點標籤的正確性。例如測位片有固定朝向，水平翻轉產生的是解剖上不存在的影像，而且會讓 ANB 的正負反轉；旋轉可用但座標必須同步旋轉；縮放對角度無害，但會讓 mm 的距離失真。提案須經審查確認後才進入訓練。
- **Python／PyTorch**——從 NumPy 到 autograd，用手算驗證 backward

---
## 補基礎：從呼叫 API 到知道裡面在做什麼

TankMan 那個專案我用 Stable Baselines3 跑 PPO，拿到了名次。但那是呼叫現成的實作——我不知道 backward 在做什麼、不知道 learning rate 調高為什麼會讓 loss 震盪、也不知道為什麼不能只更新網路的一部分。

2026/9 起，指導教授指派我先把 Python／PyTorch 熟起來。我把它當成補那一層，而不是補工具。

**順序**

1. **神經網路的運作**（已完成）
2. **NumPy**（進行中）—— shape、broadcasting、`*` 與 `@` 的差別、`axis`
3. **PyTorch** —— tensor 與 autograd

**檢驗方式是手算。** 設 x = 2、w = 3、b = 1、目標 10、lr = 0.01：

| 步驟 | 結果 |
| --- | --- |
| forward | y = 7，L = (7 − 10)² = 9 |
| backward | ∂L/∂y = −6，∂L/∂w = −12，∂L/∂b = −6 |
| 更新 | w = 3 − 0.01 × (−12) = 3.12 |
| 驗算 | 新的 L = 7.29，確實下降 |

然後把每一步對應到哪一行 PyTorch 程式碼列出來。如果對不上，就是只看懂了符號而沒看懂流程。

這跟我練 NTUCPC 時「不准查 AI」是同一條規則的延伸。

## 技術

| 領域 | 內容 |
| --- | --- |
| C++ | 遊戲引擎、演算法、競程 |
| Python | 強化學習、agent 策略 |
| Dart | Flutter 跨平台應用 |
| 醫療影像 | 18 項頭影測量指標計算（SNA／SNB／ANB／FMA 等）· 蒙地卡羅誤差傳播 |
| 機器人 | ROS · SLAM 與導航 · 模仿式學習 |
| 工具 | CMake · Docker · Git · Stable Baselines3 · Gymnasium |

## 關於 AI 協助

我的專案 README 會揭露開發過程中使用 AI 協助的範圍，並明確區分哪些部分完全由我設計與撰寫。我對每一行提交的程式碼負責，如需 code review 可隨時安排。

# 第22AR講 Memory

## 教學資源：
- [11010黃婷婷教授計算機結構_第22AR講 Memory(48:11)](https://www.youtube.com/watch?v=fs6n2Yjt3X4&list=PLpXfHEl2fzl47WOaypHoOWxBIhG42_Vlq&index=31)
  - [計算機結構課程](https://hackmd.io/@sysprog/cpu-arch-lecture)
- [11010黃婷婷教授計算機結構_第22BR講 Memory(44:48)](https://www.youtube.com/watch?v=zL_lH79t-h0&list=PLpXfHEl2fzl47WOaypHoOWxBIhG42_Vlq&index=32)
- [CH5 Memory Hierarchy](https://medium.com/@thk1106/%E4%B8%80%E7%94%9F%E7%A7%91%E7%A7%91%E6%BA%96%E5%82%99%E8%B3%87%E5%B7%A5%E5%9C%A8%E8%81%B7%E5%B0%88%E7%8F%AD%E8%AE%80%E6%9B%B8%E7%AD%86%E8%A8%98-%E8%A8%88%E7%AE%97%E6%A9%9F%E7%B5%84%E7%B9%94-ch5-memory-hierarchy-40c89eb1a9dd)
- Prompt：
  - 請將本教學內容英/中翻譯比對<br>請說明本slide教學重點內容及你的看法，最後以250字內總結
  - 請將聲音檔轉換為課堂逐字稿
- 教學內容
  - [Outline](#outline)
  - [Memory hierarchy（記憶體階層）](#memory-hierarchy記憶體階層)
    - [Memory Technology](#memory-technology)
    - [Comparisons of Various Technologies](#comparisons-of-various-technologies)
  - [The basics of caches（快取憶記體基礎）]()
  - [Measuring and improving cache performance（量測與改進快取效能）：]()
  - Virtual memory（虛擬記憶體）：
  - A common framework for memory hierarchy（記憶體階層的通用框架）：
  - Using a Finite State Machine to Control a Simple Cache（使用有限狀態機控制簡易快取）：
  - Parallelism and Memory Hierarchies: Cache Coherence（平行化與記憶體階層：快取一致性）：





## Outline 
<div align="left" >
  <img src="./Images/22AR_Memory-0001.png" width="49%">
</div>

# Memory hierarchy（記憶體階層）

Hierarchy   [ˈhaɪərɑːki]海.而.起    n.等級制度；統治集團；等級體系

教學內容英/中翻譯比對：[[Top]](#教學資源)
  <br>關於記憶體階層（Memory Hierarchy）單元的大綱（Outline），內容主要對應經典教科書《Computer Organization and Design》（David A. Patterson 與 John L. Hennessy 著）的第五章結構。

  投影片中列出的七個核心主題：
  - Memory hierarchy（記憶體階層）：介紹區域性原理（Principle of Locality，包含時間與空間區域性），以及如何利用不同速度、容量與成本的儲存媒體（暫存器、快取、主記憶體、磁碟）打造兼顧大容量與高速度的記憶體系統。
  - The basics of caches（快取記憶體基礎）：探討快取的基本運作機制，包含區塊放置（Direct Mapped、Set Associative、Fully Associative）、位址標籤（Tag）比對、讀取命中/失誤（Hit/Miss）處理，以及寫入策略（Write-Through 與 Write-Back）。
  - Measuring and improving cache performance（量測與改進快取效能）：學習如何計算平均記憶體存取時間（AMAT）與 CPU 停頓時間，並透過調整區塊大小、提高關聯度（Associativity）及導入多層級快取（Multi-level Caches）來降低失誤率與失誤代價（Miss Penalty）。
  - Virtual memory（虛擬記憶體）：說明作業系統與硬體如何協同管理主記憶體與磁碟之間的資料交換，涵蓋分頁（Paging）、分頁表（Page Table）、轉譯後備緩衝區（TLB）以及記憶體保護機制。
  - A common framework for memory hierarchy（記憶體階層的通用框架）：將快取與虛擬記憶體歸納為統一的設計框架，探討「區塊放置、尋找、替換策略（如 LRU）與寫入策略」這四個核心問題，並介紹快取失誤的「3Cs 模型」（Compulsory、Capacity、Conflict）。
  - Using a Finite State Machine to Control a Simple Cache（使用有限狀態機控制簡易快取）：從硬體實作角度出發，示範如何透過有限狀態機（FSM）設計快取控制器（Cache Controller），處理讀寫請求與主記憶體之間的資料傳輸狀態轉換。
  - Parallelism and Memory Hierarchies: Cache Coherence（平行化與記憶體階層：快取一致性）：探討多核心處理器架構下，各核心擁有獨立快取時可能發生的資料不一致問題，以及硬體如何透過偵聽協定（Snooping Protocols，如 Write Invalidate）來維持快取一致性。


## Memory Technology
<div align="left" >
  <img src="./Images/22AR_Memory-0002.png" width="49%">
</div>

教學內容英/中翻譯比對：[[Top]](#教學資源)
<br>Memory Technology | 記憶體技術
- Random access: | 隨機存取：
  - Access time same for all locations | 所有記憶體位置的存取時間皆相同
  - SRAM: Static Random Access Memory | SRAM：靜態隨機存取記憶體
    - Low density, high power, expensive, fast | 密度低、功耗高、價格昂貴、速度快
    - Address not divided | 位址不分割（一次輸入完整位址）
    - Use for caches | 用於快取記憶體（Cache）
  - DRAM: Dynamic Random Access Memory | DRAM：動態隨機存取記憶體
    - High density, low power, cheap, slow | 密度高、功耗低、價格便宜、速度慢
    - Dynamic: need to be refreshed regularly | 動態特性：需要定期刷新（Refresh）以維持資料
    - Addresses in 2 halves (memory as a 2D matrix): 位址分為兩半（將記憶體視為二維矩陣）：
      - RAS/CAS (Row/Column Access Strobe) | 列位址選通 / 行位址選通（RAS/CAS）
  - Use for main memory | 用於主記憶體（Main Memory）
- Magnetic disk | 磁碟（傳統硬碟）

教學重點內容：
<br>本頁投影片在建立 記憶體階層（Memory Hierarchy） 的硬體基礎，核心重點如下：
- 隨機存取（Random Access）定義：點出 SRAM 與 DRAM 共同的核心特性。無論資料存放在哪個實體位置，存取延遲（Access Time）都相同（這也是它們與序列存取裝置如磁帶、或受機械尋道影響的磁碟最大的不同）。
- SRAM 與 DRAM 的特性對比：
  - SRAM（靜態）：利用正反器（Flip-Flop）結構儲存，只要供電資料就不會遺失，速度快但電晶體數量多導致密度低、功耗與成本高，因此專門用來打造容量小但極需速度的 快取（Cache）。
  - DRAM（動態）：利用電容儲存電荷，結構極簡因此密度高、成本低，但電容會漏電必須定期刷新（Refresh）；為了減少晶片接腳數，將記憶體排成二維陣列並透過 RAS/CAS 分兩次傳送列與行位址，適合當作大容量的 主記憶體（Main Memory）。
- 非隨機存取對照（Magnetic disk）：在最下方列出磁碟，作為接下來探討「區塊存取、機械延遲與大容量非揮發性儲存」的銜接伏筆。

我的看法與補充
- 完美的「工程權衡（Trade-off）」教材：這張投影片非常精準地解釋了為什麼現代電腦不全部使用最快的 SRAM，也不全部使用最便宜的 DRAM——因為沒有任何單一技術能同時滿足「極速、大容量、低成本」，這正是推動記憶體階層架構誕生的根本原因。
- 從硬體物理連貫到架構設計：投影片中特別點出 DRAM 的 RAS/CAS 位址分割，這在電腦架構中非常重要。它直接解釋了為什麼 DRAM 連續讀取同一列（Row Buffer Hit）會比跨列讀取快上許多，進而影響到記憶體控制器（Memory Controller）的排程演算法與程式的空間局部性（Spatial Locality）優化。

內容總結：
<br>本投影片介紹電腦系統中的核心記憶體技術，重點對比兩種隨機存取記憶體（存取時間不隨位置改變）：<br>SRAM（靜態）無需刷新即可維持資料，具備極高速度但密度低、成本與功耗高，適合用於快取（Cache）；<br>DRAM（動態）結構簡單、密度高且便宜，但需定期刷新，並透過 RAS/CAS 將位址分為兩半以二維矩陣存取，適合做為主記憶體。<br>最後帶出磁碟做為大容量儲存的銜接。整體清楚展現了速度、容量與成本間的硬體權衡，為記憶體階層架構奠定基礎。

## Comparisons of Various Technologies
<div align="left" >
  <img src="./Images/22AR_Memory-0003.png" width="49%">
</div>

教學內容英/中翻譯比對：
<br>Comparisons of Various Technologies | 各種記憶體技術之比較
- Memory technology / Typical access time / $ per GB in 2008 <br> 記憶體技術 / 典型存取時間 / 2008年每 GB 價格（美元）
- SRAM | 0.5 – 2.5 ns | $2000 – $5,000 <br>SRAM（靜態隨機存取記憶體） | 0.5 – 2.5 奈秒 | $2,000 – $5,000 美元
- DRAM | 50 – 70 ns | $20 – $75 <br>DRAM（動態隨機存取記憶體） | 50 – 70 奈秒 | $20 – $75 美元
- Magnetic disk | 5,000,000 – 20,000,000 ns | $0.20 – $2<br>磁碟（傳統硬碟） | 5,000,000 – 20,000,000 奈秒（即 5–20 毫秒） | $0.20 – $2 美元
- Ideal memory | 理想的記憶體（目標）
  - Access time of SRAM | 擁有像 SRAM 一樣的極快存取速度
  - Capacity and cost/GB of disk | 擁有像磁碟一樣的大容量與低廉的每 GB 成本

教學重點內容：
<br>「理想記憶體（Ideal Memory）」的矛盾：點出系統設計者的終極夢想。既要 SRAM 的速度，又要磁碟的容量與價格。由於單一物理元件無法同時達成這兩點，**因此必須透過記憶體階層（Memory Hierarchy）搭配局部性原理（Principle of Locality），用架構設計來「模擬」出理想記憶體的假象**。

我的看法與時代演進補充
- 極具說服力的量化教學：把磁碟的存取時間刻意寫成 5,000,000 – 20,000,000 ns 而不是 5 – 20 ms，是教學上非常高明的設計，統一用「奈秒（ns）」為單位，能讓學生在視覺上直觀感受到 CPU 等待硬碟讀取時那種「天文數字」般的漫長停頓。
- 填補鴻溝的現代技術（Flash / SSD）：這份投影片採用 2008 年的經典教材數據（出自 Hennessy & Patterson《計算機結構》），當時 DRAM 與磁碟之間存在著高達 10 萬倍的「存取時間鴻溝（Access Time Gap）」。在現代電腦架構中，NAND Flash（固態硬碟 SSD） 已經強勢填補了這個中間地帶——其存取時間落在數萬奈秒（數十微秒）等級，每 GB 成本也大幅下降，成為現代儲存系統不可或缺的一層。

內容總結：
<br>本投影片透過具體數據量化比較 SRAM、DRAM 與傳統磁碟的效能與成本。三者在存取時間與每 GB 價格上呈現劇烈的反向數量級落差：SRAM 極快（約 1 ns）但極貴；DRAM 居中（50–70 ns）；磁碟雖最便宜，但存取延遲高達數百萬奈秒，與 DRAM 相差十萬倍。為實現「兼具 SRAM 速度與磁碟大容量、低成本」的理想記憶體目標，電腦架構師必須利用局部性原理，將這些不同特性的元件整合成記憶體階層，以發揮最大系統效益。

## Processor Memory Latency Gap
<div align="left" >
  <img src="./Images/22AR_Memory-0004.png" width="49%">
</div>

教學內容英/中翻譯比對：
<br>Processor Memory Latency Gap | 處理器與記憶體的延遲鴻溝
- Performance (Y-axis: 1, 10, 100, 1000)<br>效能（縱軸為對數刻度：1, 10, 100, 1000）
- Year (X-axis: 1980 – 2000)<br>年份（橫軸：1980 年至 2000 年）
- Moore's Law | 摩爾定律
- Proc: 60%/yr. (2X/1.5 yr)<br>處理器效能：每年成長 60%（每 1.5 年翻倍）
- DRAM: 9%/yr. (2X/10 yrs)<br>DRAM 效能（存取速度）：每年僅成長 9%（每 10 年才翻倍）
- Processor-memory performance gap: (grows 50% / year)<br>處理器與記憶體的效能差距：（每年擴大 50%）

教學重點內容：
<br>這張圖表是電腦架構領域最經典的「記憶體牆（Memory Wall）」起源圖，核心重點如下：
- 不對等的演進速度（對數座標的視覺衝擊）：
  - 縱軸採用對數刻度（Logarithmic Scale）。自 1980 年起算，處理器（Proc）受惠於摩爾定律與微架構創新，效能以每年 60%（約每 1.5 年翻倍）的驚人斜率攀升，20 年間成長了近 1000 倍。
  - 反觀 DRAM 的製造工藝雖然也受惠於摩爾定律，但產業研發重心放在「增加容量密度與降低成本」，而非「降低存取延遲」，導致其速度每年僅進步約 9%（需 10 年才翻倍）。
- 每年擴大 50% 的效能鴻溝：<br>兩條曲線的垂直距離代表 CPU 等待記憶體讀取資料的時間成本。由於這道鴻溝以每年 50% 的速度急劇擴大，若沒有架構上的補救措施，再快的 CPU 也會因為「等不到資料」而處於閒置狀態（Memory Stall）。

我的看法與現代技術演進補充：
- 「記憶體階層」誕生的歷史必然性：在 1980 年代初期（圖表最左側），CPU 時脈與 DRAM 存取時間相當接近，當時的電腦幾乎不需要快取（Cache）。這張圖完美解釋了為什麼到了 1990 年代後，多層級快取（L1/L2/L3 Cache）、亂序執行（Out-of-Order Execution）與硬體預取（Prefetching）會成為現代 CPU 的標準配備——它們全都是為了掩蓋這道致命的延遲鴻溝。
- 2026 年的現況延伸（從「延遲牆」走向「頻寬牆」與 AI 瓶頸）：2004 年後單核時脈受限於功耗牆（Power Wall）而趨緩，處理器轉向多核心與 GPU/AI 加速器發展。到了現代大型語言模型（LLM）與高效能運算時代，這道鴻溝不僅依然存在，更演變為嚴峻的記憶體頻寬瓶頸，直接催生了 HBM（高頻寬記憶體）、3D 晶片堆疊（如教材中提到的 2.5D/3D Die Stacking）以及存算一體（Processing-in-Memory, PIM）等前沿技術。

內容總結：
<br>本投影片以 1980 至 2000 年的對數圖表，揭示著名的處理器與記憶體延遲鴻溝（記憶體牆）。受惠於摩爾定律，處理器效能以每年 60%（1.5 年翻倍）的速度飛躍成長；然而 DRAM 研發偏重容量而非速度，存取效能每年僅提升 9%（10 年翻倍）。兩者差距以每年 50% 的速度劇烈擴大，使 CPU 頻繁陷入等待資料的閒置狀態。這項物理與產業趨勢迫使電腦架構師必須導入多層級快取與平行存取等技術，來彌補主記憶體速度跟不上運算核心的困境。

## Solution: Memory Hierarchy
<div align="left" >
  <img src="./Images/22AR_Memory-0005.png" width="49%">
</div>

教學內容英/中翻譯比對：
<br>Solution: Memory Hierarchy | 解決方案：記憶體階層
- An Illusion of a large, fast, cheap memory | 營造「大容量、高速度、低成本記憶體」的假象
  - Fact: Large memories slow, fast memories small<br>物理現實：大容量的記憶體速度慢，高速度的記憶體容量小
  - How to achieve: hierarchy, parallelism<br>實現方式：階層化（Hierarchy）與平行化（Parallelism）
- An expanded view of memory system: | 記憶體系統的展開視圖：
  - Processor (Control / Datapath) | 處理器（控制單元 / 資料路徑）
    <br>Memory (從左側處理器內部向右展開至外部多層方塊)<br>記憶體（由內而外依序為：暫存器、快取、主記憶體、輔助儲存裝置）
  - Speed: Fastest $\longrightarrow$ Slowest | 速度：最快（最左側靠近運算單元） $\longrightarrow$ 最慢（最右側）
  - Size: Smallest $\longrightarrow$ Biggest | 容量：最小 $\longrightarrow$ 最大
  - Cost: Highest $\longrightarrow$ Lowest | 單位成本：最高 $\longrightarrow$ 最低

教學重點內容：
<br>這張投影片正式提出了電腦架構中最核心的設計哲學，核心重點如下：
- 「假象（Illusion）」的系統設計藝術：面對「大容量必慢、高速度必小且貴」的物理鐵律，架構師不試圖尋找單一完美的儲存元件，而是透過記憶體階層（Memory Hierarchy）與平行化（Parallelism），讓程式設計師與作業系統感覺彷彿擁有一個「既像暫存器/快取一樣快、又像硬碟一樣大且便宜」的理想記憶體。
- 由內而外的系統展開視圖：圖示清楚描繪了記憶體與處理器（Processor）的空間位置關係。最左側緊貼 Datapath（資料路徑） 的是容量最小、速度最快、單位成本最高的儲存層（暫存器與 L1/L2 Cache）；越往右側遠離處理器核心，容量越龐大、成本越低廉，但存取速度也隨之遞減（L3 Cache $\rightarrow$ 主記憶體 DRAM $\rightarrow$ SSD/磁碟）。 

我的看法與教材連結：
- 「階層」背後的隱形推手——局部性原理（Principle of Locality）：投影片點出了「hierarchy（階層）」這個架構，而這個架構之所以能成功騙過使用者、創造出「高速且大容量」的假象，全賴軟體程式執行時具備的時間局部性（Temporal Locality）與空間局部性（Spatial Locality）（正如經典教科書《Computer Architecture》第 2.1 節所述）。因為 CPU 大多數時間只會反覆存取一小塊熱點資料，所以只要把這小塊資料留在最左側的小容量高速記憶體中，整體系統就能跑出接近最快層級的速度。
- 平行化（Parallelism）的關鍵角色：投影片中特別與 hierarchy 並列提及的 parallelism 非常精闢——包含多通道記憶體（Multi-channel DRAM）、交錯記憶體（Memory Interleaving）以及快取與主記憶體之間的區塊平行傳輸（Block Transfer），這些平行化設計大幅提升了資料搬運的頻寬，是現代多核心 CPU 與 GPU 餵飽運算單元的關鍵。

內容總結：
<br>面對「大容量記憶體速度慢、高速度記憶體容量小」的物理現實，本投影片提出記憶體階層（Memory Hierarchy）作為解決方案。系統透過階層化與平行化設計，在處理器資料路徑（Datapath）旁配置最小、最快、最貴的記憶體，並向外逐層擴展至容量最大、速度最慢、成本最低的儲存裝置。藉由將常用資料保留在靠近核心的高速層級，記憶體階層成功為系統營造出「同時具備大容量、高速度與低成本」的理想記憶體假象。

#### 說明L1/L2/L3 Cache
在現代 CPU 中，Cache（快取記憶體） 是位於 CPU 與主記憶體（DRAM）之間 的高速記憶體，用來減少 CPU 等待資料的時間。<br>由於 CPU 的運算速度遠快於 DRAM，如果每次都直接存取主記憶體，CPU 大部分時間都在等待資料，因此發展出多層快取架構。

L1、L2、L3 Cache 是 CPU 與 DRAM 之間的多層高速緩衝區，其中 L1 最快但最小，L3 最大但較慢；其目的是提高 Cache Hit Rate，減少存取 DRAM 的延遲，進而提升整體系統效能。

為何需要 L1/L2/L3 Cache？
CPU Register ↓ L1 Cache ↓ L2 Cache ↓ L3 Cache ↓ DRAM ↓ SSD
越往下：容量越大、價格越便宜、存取速度越慢
```
          CPU Core
              │
        ┌─────┴─────┐
        │  L1 Cache │
        └─────┬─────┘
              │
        ┌─────┴─────┐
        │  L2 Cache │
        └─────┬─────┘
              │
        ┌─────┴─────┐
        │  L3 Cache │
        └─────┬─────┘
              │
           DRAM
```
- L1 Cache：特性
  - 最接近 CPU、速度最快、容量最小：32KB ~ 128KB
  - 每個核心通常有自己的 L1：互不共享。
    - Core 0 → L1
    - Core 1 → L1
    - Core 2 → L1
- L2 Cache 特性：
  - 介於：L1 - L2 -L3 之間。容量較大：256KB ~ 2MB

## Memory Hierarchy: Principle
<div align="left" >
  <img src="./Images/22AR_Memory-0006.png" width="49%"> (16:13)
</div>

Principle [ˈprɪnsəpl]坤.死.坡    n.原則；行為準則；原理

教學內容英/中翻譯比對：
<br>Memory Hierarchy: Principle | 記憶體階層：運作原理
- At any given time, data is copied between only two adjacent levels:<br>在任何給定時間，資料只會在「相鄰的兩個層級」之間進行複製傳輸：
  - Upper level: the one closer to the processor | 上層（Upper level）： 較靠近處理器的那一層
    - Smaller, faster, uses more expensive technology | 容量較小、速度較快、採用成本較昂貴的技術
  - Lower level: the one away from the processor | 下層（Lower level）： 較遠離處理器的那一層
    - Bigger, slower, uses less expensive technology | 容量較大、速度較慢、採用成本較低廉的技術
- Block: basic unit of information transfer | 區塊（Block）：資訊傳輸的基本單位
  - Minimum unit of information that can either be present or not present in a level of the hierarchy<br>在記憶體階層的某一層中，資訊「存在（Hit）」或「不存在（Miss）」的最小單位

Diagram Labels | 圖示標註
- To Processor / From Processor | 傳送至處理器 / 來自處理器
- Upper Level Memory (Block X) / Lower Level Memory (Block Y) | 上層記憶體（區塊 X） / 下層記憶體（區塊 Y）

教學重點內容：
<br>這張投影片定義了記憶體階層在實際運作時的標準抽象模型與核心術語，重點如下：
- 相鄰層級傳輸原則（Adjacent-Level Transfer）：無論系統共有多少層（如暫存器、L1/L2/L3 Cache、主記憶體、SSD/磁碟），資料搬運永遠只發生在「緊鄰的兩層」之間（例如 L2 與 L1 之間，或主記憶體與 L3 之間），不會跨層直接傳輸，這簡化了硬體控制與資料一致性的設計。
- 上層（Upper）與下層（Lower）的相對概念：這是一組相對的稱呼（例如對主記憶體而言，L3 Cache 是上層；但對 L2 Cache 而言，L3 Cache 則是下層）。越往「上層」越靠近 CPU，速度越快但容量小且昂貴；越往「下層」則相反。
- 區塊（Block / Cache Line）的核心定義：資料不是以單一「位元組（Byte）」為單位在層級間搬運，而是打包成固定大小的區塊（Block）。CPU 每次只向最上層請求資料，若該區塊存在即為 Hit（命中）；若不存在則為 Miss（失誤），此時必須從下層把整個區塊複製上來。

我的看法與系統設計連結：
- 「Block」是空間局部性（Spatial Locality）的硬體落實：為什麼每次 Miss 時要大費周章搬運整個 Block（現代 CPU 常見為 64 Bytes）而不是只拿 CPU 當下要的那 4 Bytes？因為這能順便把相鄰位址的資料一起帶進上層，只要程式接下來循序讀取陣列或指令，就能直接 Hit。這讓一次高昂的跨層讀取延遲，分攤（Amortize）到多次後續存取上。
- Block 大小的雙面刃（Trade-off）：在系統設計中，Block 並不是越大越好。過大的 Block 雖然能提升空間局部性的命中率，但會增加單次搬運的傳輸時間（Miss Penalty），同時也會減少上層記憶體能容納的總區塊數，反而可能引發更頻繁的區塊替換（Conflict / Capacity Miss）。

內容總結：
<br>本投影片闡述記憶體階層的運作原理與核心定義。系統運作時，資料永遠只在相鄰的兩個層級間複製傳輸：靠近處理器的上層容量小、速度快且昂貴；遠離處理器的下層則容量大、速度慢且便宜。階層間資訊傳輸與判斷存在（Hit）或不存在（Miss）的最小基本單位稱為區塊（Block）。透過以區塊為單位的相鄰層級搬運機制，硬體能有效利用空間局部性，將相鄰資料預先載入高速上層，藉此分攤下層記憶體的存取延遲並提升整體效能。

## Why Hierarchy Works?
<div align="left" >
  <img src="./Images/22AR_Memory-0007.png" width="49%"> (18:51)
</div>

教學內容英/中翻譯比對：
<br>Why Hierarchy Works? | 為什麼記憶體階層能夠有效運作？
- Principle of Locality: | 局部性原理（Principle of Locality）：
  - Program access a relatively small portion of the address space at any instant of time <br>程式在任何一個瞬間，只會存取整個記憶體位址空間中相對很小的一部分
  - 90/10 rule: 10% of code executed 90% of time <br>90/10 法則：程式中 10% 的程式碼佔據了 90% 的執行時間
- Two types of locality: | 兩種局部性：
  - Temporal locality: if an item is referenced, it will tend to be referenced again soon <br>時間局部性： 如果某個資料項目被存取過，它在不久的將來很可能再次被存取
  - Spatial locality: if an item is referenced, items whose addresses are close by tend to be referenced soon<br>空間局部性： 如果某個資料項目被存取過，位址與它相近的其他項目在不久的將來也很可能被存取

圖表標註 (Graph Labels):
- Probability of reference (Y-axis) | 存取機率（縱軸）
- address space: $0$ to $2^n - 1$ (X-axis) | 記憶體位址空間：$0$ 到 $2^n - 1$（橫軸）

教學重點內容
<br>這張投影片揭示了記憶體階層之所以能成功創造「高速且大容量」假象的軟體行為基石，核心重點如下：
- 局部性原理與 90/10 法則：程式並非均勻隨機地存取所有記憶體，而是在特定時間內高度集中在少數熱點區域（即 10% 的核心程式碼如迴圈，消耗了 90% 的執行時間）。底部的「存取機率 vs. 位址空間」分布圖，形象化地展示了在龐大的 $0 \sim 2^n-1$ 位址空間中，只有少數幾個窄區間擁有極高的存取機率。
- 時間局部性（Temporal Locality）與空間局部性（Spatial Locality）：
  - 時間局部性（例如迴圈計數器、重複呼叫的函式）解釋了「為什麼把剛用過的資料留在上層快取（Cache）是有價值的」。
  - 空間局部性（例如陣列的連續元素、循序執行的指令）解釋了「為什麼上一張投影片要以整個 Block（區塊） 為單位把相鄰資料一併搬入上層」。

我的看法與系統設計連結：
- 「軟體特性」決定「硬體架構」的典範：記憶體階層本身並不具備任何魔法，如果一個程式完全違反局部性原理（例如在數 GB 的陣列中做完全隨機的跳躍讀取），快取命中率（Hit Rate）會趨近於零，整個系統效能反而會因為頻繁的 Cache Miss 搬運而暴跌。這提醒了工程師：寫出「對快取友善（Cache-Friendly）」的程式碼（如 Row-major 走訪二維陣列）與升級硬體同樣重要。
- 從快取一路延伸至虛擬記憶體（Virtual Memory）：局部性原理不僅支撐了硬體快取的運作，也同樣是作業系統中虛擬記憶體分頁（Paging）與 TLB（轉譯後備緩衝區） 能夠避免每次記憶體存取都多花一倍時間查表的核心理論基礎（如教材第 2.4 節與附錄 B 所述）。

內容總結：
<br>本投影片解釋記憶體階層得以奏效的核心理論—局部性原理。根據 90/10 法則，程式在任何時間點僅集中存取極小範圍的位址空間（約 10% 的程式碼佔 90% 執行時間）。局部性分為兩種：時間局部性（剛被存取的資料很快會再用，支撐將資料保留在快取的設計）與空間局部性（相鄰位址的資料很快會被存取，支撐以「區塊」為單位預先搬運的機制）。正因程式具備這項行為規律，小容量的高速快取才能滿足絕大多數的存取需求。

## Levels of Memory Hierarchy（記憶體階層的各個層級）
<div align="left" >
  <img src="./Images/22AR_Memory-0008.png" width="80%"> (29:37)
</div>

教學內容英/中翻譯比對
<br>Levels of Memory Hierarchy | 記憶體階層的各個層級
- 記憶體層級（由上至下）：
  - Registers $\leftrightarrow$ Cache $\leftrightarrow$ Memory $\leftrightarrow$ Disk $\leftrightarrow$ Tape<br>暫存器 $\leftrightarrow$ 快取記憶體 $\leftrightarrow$ 主記憶體 $\leftrightarrow$ 磁碟 $\leftrightarrow$ 磁帶
- 傳輸單位 (Transfer Unit)：層級間的資料傳輸單位
  - Instruction Operands (Registers $\leftrightarrow$ Cache)<br>指令運算元（暫存器與快取之間）<br>Operands（運算元）是指令要操作的資料或資料來源<br>Instruction = Opcode（操作碼） + Operands（運算元）
  - Blocks (Cache $\leftrightarrow$ Memory)<br>區塊（快取與主記憶體之間）
  - Pages (Memory $\leftrightarrow$ Disk)<br>分頁（主記憶體與磁碟之間）
  - Files (Disk $\leftrightarrow$ Tape)<br>檔案（磁碟與磁帶之間）
- 管理者 (Staging / Control)：資料調度管理者
  - prog. / compiler <br>程式設計師 / 編譯器（負責暫存器配置）
  - cache controller <br>快取控制器（由純硬體自動管理）
  - OS <br>作業系統（負責虛擬記憶體分頁調度）
  - user / operator <br>使用者 / 系統操作員（負責檔案備份與歸檔）
- 趨勢標示 (Trends)：效能與容量變化趨勢
  - Upper Level $\longleftrightarrow$ Lower Level <br>上層（靠近處理器） $\longleftrightarrow$ 下層（遠離處理器）
  - faster $\uparrow$ / Larger $\downarrow$ <br>越往上速度越快 $\uparrow$ ／ 越往下容量越大 $\downarrow$

教學重點內容
<br>這張金字塔架構圖是整個記憶體階層單元的核心總覽，重點在於呈現「不同層級之間的垂直分工」：
- 完整的五層金字塔結構：從最頂端容量最小、速度最快的 Registers（暫存器），往下依序為 Cache（快取）、Memory（主記憶體）、Disk（磁碟），直到最底端容量最大、速度最慢的 Tape（磁帶）。
- 層級對應的傳輸單位與「管理者」演變：這張投影片最精髓的地方在於右側兩欄<br>它清楚指出每一層的資料傳輸粒度（Instr. Operands $\rightarrow$ Blocks $\rightarrow$ Pages $\rightarrow$ Files）以及背後的調度主體。越靠近頂端，因為存取速度要求在奈秒等級，必須交由編譯器（靜態排程）或硬體電路（Cache Controller）全自動管理；越往底端，單次存取延遲高達數毫秒甚至數秒，因此有充裕的時間交由作業系統（OS）甚至人類使用者來軟體介入與排程。

我的看法與系統設計連結：
- 「軟硬體協同設計（Hardware/Software Co-design）」的完美縮影：這張圖貫穿了整個計算機系統堆疊（Computer Systems Stack）。
  - 上兩層（Registers 與 Cache）是編譯器與微架構工程師（Microarchitecture）的主戰場；
  - 中間層（Memory 與 Disk）是作業系統（OS）虛擬記憶體子系統的核心職責；
  - 最底層則是應用程式與儲存系統管理員的範疇。
  <br>理解這張圖，就能看懂為何資料庫（Database）與高效能運算程式常需要繞過 OS 快取（例如使用 Direct I/O）或手動調整資料結構來迎合 Cache Block 的大小。
- 現代硬體架構的演進補充：<br>隨著技術發展，現代系統在金字塔的每一層內部又細分出更多子層級。例如 Cache 拆分為 L1/L2/L3（甚至封裝內的 L4/HBM），而 Disk 層級則被高速的 NVMe SSD（快閃記憶體） 取代為日常主力，傳統磁碟（HDD）與磁帶（Tape）則退居冷資料儲存與雲端資料中心歸檔的最後防線。

內容總結：<br>
本投影片以金字塔結構總覽**記憶體階層的五個核心層級**，由上至下依序為暫存器、快取、主記憶體、磁碟與磁帶，展現越往上速度越快、越往下容量越大的趨勢。投影片清楚對照了各相鄰層級間的資料傳輸單位與調度管理者：<br>暫存器與快取間以「指令運算元（Instruction Operands）」傳輸，由程式與編譯器管理；<br>快取與主記憶體間以「區塊（Blocks）」傳輸，由硬體快取控制器負責；<br>主記憶體與磁碟間以「分頁（Pages）」傳輸，由作業系統調度；<br>磁碟與磁帶間則以「檔案（Files）」為單位，由使用者管理。

## How Is the Hierarchy Managed?（記憶體階層是如何被管理的？）
<div align="left" >
  <img src="./Images/22AR_Memory-0009.png" width="80%"> (33:31)
</div>

教學內容英/中翻譯比對：
<br>How Is the Hierarchy Managed? | 記憶體階層是如何被管理的？
- Registers <-> Memory | 暫存器（Registers） $\leftrightarrow$ 主記憶體（Memory）
  - by compiler (programmer?) <br>由編譯器管理（或是由寫組合語言的程式設計師負責？）
- cache <-> memory | 快取記憶體（Cache） $\leftrightarrow$ 主記憶體（Memory）
  - by the hardware<br>完全由硬體自動管理（快取控制器）
- memory <-> disks | 主記憶體（Memory） $\leftrightarrow$ 磁碟（Disks）
  - by the hardware and operating system (virtual memory)<br>由硬體與作業系統共同管理（即「虛擬記憶體」機制）
  - by the programmer (files)<br>或是由程式設計師透過檔案系統（Files）明確讀寫管理   

教學重點內容：
<br>這張投影片將上一張金字塔架構中的「調度管理者」獨立出來做深度拆解，核心重點在於呈現不同層級間管理主體（硬體 vs. 軟體）的權責劃分：
- 越上層越依賴「靜態分析」與「純硬體即時反應」：
  - Registers $\leftrightarrow$ Memory：因為暫存器數量極少且直接參與每一道指令的運算，必須由編譯器（Compiler）在編譯時期透過暫存器配置（Register Allocation）演算法決定哪些變數該留在暫存器（早期則由組合語言程式設計師手動指定，因此投影片幽默地加上了 programmer?）。
  - Cache $\leftrightarrow$ Memory：速度要求在奈秒（ns）等級，沒有時間執行任何軟體程式碼，因此百分之百由硬體電路（Cache Controller）全自動處理資料的搬移與替換，對軟體完全透明。
- 越下層越需要「作業系統」與「應用程式」介入：
  - Memory $\leftrightarrow$ Disks：磁碟存取延遲高達毫秒（ms）等級，這段漫長的時間足夠讓作業系統（OS） 執行複雜的頁面替換演算法（如 LRU 近似演算法）與分頁表（Page Table）管理，並搭配硬體（如 MMU 與 TLB）加速位址轉換，共同實現虛擬記憶體（Virtual Memory）。此外，程式設計師也可以透過檔案 I/O（read() / write()）主動控制檔案在磁碟與記憶體間的讀寫。

我的看法與系統設計連結：
- 「延遲時間」決定「誰來當管理者」的黃金法則：這張投影片背後隱含一個極為深刻的系統設計邏輯——管理者的聰明程度（演算法複雜度），取決於它有多少反應時間。Cache Controller 只有不到 1 奈秒的時間做決定，所以它的硬體邏輯必須極度簡單快速；<br>而 OS 處理 Page Fault 時有幾百萬個 CPU 時脈週期的時間可以思考，因此 OS 值得花時間執行精細的排程與替換策略，來換取更高的命中率。
- 對現代程式開發的啟示：雖然「Cache 由硬體全自動管理」看似讓程式設計師省心，但正因為硬體不理解程式的高階語意，當程式的資料結構設計不良（例如 Linked List 指標跳躍）時，硬體也無能為力。因此，現代高效能程式設計講求「Mechanical Sympathy（機械同理心）」——程式設計師雖然不直接控制 Cache，但必須懂硬體的管理規則，才能寫出順應硬體脾氣的高速程式碼。

內容總結：<br>
本投影片說明記憶體階層中各相鄰層級的管理主體與分工機制。<br>在最頂層，暫存器與記憶體間的資料調度主要由編譯器（或早期組合語言程式設計師）負責配置；快取與記憶體之間因速度要求極高，完全交由硬體電路自動控制，對軟體透明；而在記憶體與磁碟之間，則分為兩種模式：一是由硬體與作業系統協同運作實現的「虛擬記憶體」自動分頁管理，二是由程式設計師透過「檔案系統」介面主動進行讀寫控制。這套分工完美體現了軟硬體依反應時間所做的架構權衡。

## Memory Hierarchy: Terminology（記憶體階層：核心專有名詞）
<div align="left" >
  <img src="./Images/22AR_Memory-0010.png" width="80%"> (34:22)
</div>

教學內容英/中翻譯比對：
<br>Memory Hierarchy: Terminology | 記憶體階層：核心專有名詞
- Hit: data appears in upper level (Block X) <br>命中（Hit）： 所需資料出現在上層記憶體中（例如區塊 X）
  - Hit rate: fraction of memory access found in the upper level<br>命中率（Hit rate）： 在上層記憶體中找到所需資料的存取次數比例
  - Hit time: time to access the upper level<br>命中時間（Hit time）： 存取上層記憶體所需的時間
    - RAM access time + time to determine hit/miss<br>上層 RAM 實際存取時間 ＋ 判斷是否命中／失誤的時間
- Miss: data needs to be retrieved from a block in the lower level (Block Y)<br>失誤（Miss）： 所需資料不在上層，必須從下層記憶體的區塊中擷取（例如區塊 Y）
  - Miss Rate = 1 - (Hit Rate)<br>失誤率（Miss Rate） ＝ 1 －（命中率）
  - Miss Penalty: time to replace a block in the upper level + time to deliver the block to the processor (latency + transmit time)<br>失誤懲罰（Miss Penalty）： 替換上層記憶體區塊的時間 ＋ 將該區塊傳送給處理器的時間（包含延遲時間 latency ＋ 傳輸時間 transmit time）
- Hit Time << Miss Penalty<br>命中時間遠小於失誤懲罰（Hit Time ≪ Miss Penalty）

教學重點內容：
<br>這張投影片建立了量化評估記憶體階層效能的標準語言與關鍵指標，核心重點如下：
- 「機率」與「時間」的雙維度定義：
  - 發生 Hit（命中） 時，代表上層記憶體（如快取）已經有資料了，我們關注的是 Hit Rate（命中率） 與 Hit Time（命中時間）。特別值得注意的是，Hit Time 不僅包含資料讀取，還包含「比對標籤（Tag）以確認是否命中」的硬體判斷時間。
  - 發生 Miss（失誤） 時，代表必須往下層（如主記憶體）搬運整個區塊，我們關注的是 Miss Rate（失誤率） 與代價高昂的 Miss Penalty（失誤懲罰）。
- 效能不對稱的核心不等式（$\text{Hit Time} \ll \text{Miss Penalty}$）：投影片最後特別強調命中時間「遠小於」失誤懲罰（往往相差數十倍甚至上百倍）。這意味著，即使 Miss Rate 看起來很低（例如只有 5%），只要 Miss Penalty 夠大，這 5% 的失誤就會吃掉絕大部分的系統執行時間。

我的看法與系統設計連結：
- 通往「平均記憶體存取時間（AMAT，Average Memory Access Time）」的鑰匙：這張投影片定義的四個核心變數（Hit Time、Miss Rate、Miss Penalty），正是計算機結構中最重要的效能評估公式——AMAT（Average Memory Access Time） 的全部組成元件：
  $$\text{AMAT} = \text{Hit Time} + (\text{Miss Rate} \times \text{Miss Penalty})$$
  這條公式清楚指引了後續所有快取與記憶體優化的三大方向（即教科書第 2.3 節的十大進階優化法）：降低 Hit Time、降低 Miss Rate、或降低 Miss Penalty。
- 微架構設計中的經典權衡（Trade-off）：這三個目標之間往往互相牽制。例如：想要把快取容量做大以降低 Miss Rate，通常會導致搜尋與電路延遲變長，進而拉高 Hit Time（這也是為何現代處理器的 L1 Cache 大小多年來幾乎維持不變、受限於時脈週期的原因）；而想要加大 Block Size 來減少 Miss Rate，又可能會因為單次搬運變慢而惡化 Miss Penalty。理解這張投影片的術語，就掌握了分析所有記憶體設計優劣的量尺。

內容總結：
<br>本投影片定義量化評估記憶體階層效能的核心術語。當資料存在於上層時稱為命中（Hit），其指標包含命中率與命中時間（含存取與判斷時間）；當資料不在上層而需從下層擷取區塊時稱為失誤（Miss），其指標為失誤率（$1 - \text{命中率}$）與失誤懲罰（含替換區塊及延遲、傳輸時間）。投影片最後強調「命中時間遠小於失誤懲罰」，點出即使失誤率極低，高昂的失誤懲罰仍會嚴重拖累整體效能，為後續平均記憶體存取時間（AMAT）的分析奠定基礎。

## 4 Questions for Hierarchy Design（記憶體階層設計的四大核心問題）
<div align="left" >
  <img src="./Images/22AR_Memory-0011.png" width="80%"> (37:08)
</div>

教學內容英/中翻譯比對：
<br>4 Questions for Hierarchy Design | 記憶體階層設計的四大核心問題
- Q1: Where can a block be placed in the upper level? => block placement
  <br>問題一：一個區塊（Block）可以放置在上層記憶體的哪些位置？ => 區塊配置策略（Block Placement）
- Q2: How is a block found if it is in the upper level? => block finding
  <br>問題二：如果該區塊已經在上層記憶體中，要如何找到它？ => 區塊搜尋機制（Block Finding / Identification）
- Q3: Which block should be replaced on a miss? => block replacement
  <br>問題三：當發生失誤（Miss）且空間已滿時，應該替換掉哪一個舊區塊？ => 區塊替換演算法（Block Replacement）
- Q4: What happens on a write? => write strategy
  <br>問題四：當發生「寫入（Write）」操作時會發生什麼事？ => 寫入策略（Write Strategy）

教學重點內容：
<br>這張投影片是整個記憶體階層（包含 Cache 與虛擬記憶體 Virtual Memory）設計的最高指導架構（Framework），核心重點在於用四個結構化的問題，涵蓋了所有設計決策：
- Q1 區塊配置（Block Placement）與 Q2 區塊搜尋（Block Finding）的緊密連動：這兩個問題是一體兩面的。放得越自由（例如全關聯式 Fully Associative，任何位置都能放），雖然衝突越少，但找起來就越費力（必須同時比對所有標籤 Tag，硬體成本與功耗高）；反之，放得越死板（例如直接映射 Direct Mapped，每個區塊只有唯一指定位置），找起來最快，但容易發生位置衝突（Conflict Miss）。常見的折衷方案則是「集合關聯式（Set-Associative）」。
- Q3 區塊替換（Replacement）：當上層空間已滿又發生 Cache Miss 時，必須決定犧牲哪一塊舊資料（Victim Block）。常見策略包含隨機（Random）、先進先出（FIFO）與最近最少使用（LRU）。
- Q4 寫入策略（Write Strategy）：讀取不會改變資料，但「寫入」會導致上層（Cache）與下層（Main Memory）的資料出現版本不一致。因此必須決定寫入時要「同步更新下層（Write-Through）」還是「先只改上層、等被替換時再寫回（Write-Back）」，以及寫入失誤（Write Miss）時是否要先將區塊載入上層（Write Allocate vs. No-Write Allocate）。

我的看法與系統設計連結：
- 在 Computer Architecture（計算機結構） 中，記憶體階層（Memory Hierarchy）設計通常圍繞著四個核心問題（Four Questions for Memory Hierarchy）：
  - Where can a block be placed? （資料可以放在哪裡？）
    - 這是 Block Placement（區塊放置） 問題。當資料進入 Cache 時，要決定：主記憶體的某個 Block -> 可以放到 Cache 哪裡？
  - How is a block found?（如何找到資料？）
    - 這是 Block Identification（區塊識別） 問題。<br>CPU 存取位址時：0x12345678 Cache 如何知道資料是否存在？<br>利用：Tag 、 Index 、 Offset。透過 Tag Compare：Tag Match、Cache Hit。否則：Cache Miss
  - Which block should be replaced?（Cache滿了要換掉誰？）
    - 這是 Block Replacement（區塊替換） 問題。<br>當 Cache 已滿：新資料進來 -> 必須踢掉舊資料。
    - 常見演算法：
      - LRU（Least Recently Used）最近最少使用者先淘汰。
      - FIFO（First In First Out）最早進來者先淘汰。
      - Random 隨機淘汰，硬體實作簡單。
  - What happens on a write?（寫入時怎麼辦？）
    - 這是 Write Strategy（寫入策略） 問題。
    - 假設：sw x1,0(x2) CPU 修改資料時：Cache、Memory 如何同步？
      - Write Through：Cache更新 + Memory同步更新
        - 優點：資料一致
        - 缺點：Memory Traffic增加
      - Write Back：先更新 Cache 只有 Cache Block 被換出時：再寫回Memory
        - 優點：效能較高
        - 缺點：控制較複雜
- 一套框架打通「硬體快取」與「作業系統虛擬記憶體」：這四個問題（出自 Hennessy & Patterson 經典教科書）之所以偉大，在於它們不僅適用於 L1/L2/L3 Cache，也完全適用於 OS 的分頁管理（Paging） 與 TLB。只是因為不同層級的硬體限制與延遲不同，這四個問題的「最佳解答」會完全不同——例如 Cache 為了追求極致速度多採用 Set-Associative 與硬體近似 LRU；而虛擬記憶體因為 Page Fault 代價極高，通常採用 Fully Associative 搭配 OS 執行精細的替換演算法與 Write-Back 策略。
- 從單核走向多核的延伸（第五個隱形問題）：這張經典投影片奠定了單一處理器視角下的四大設計維度；而在現代多核心（Multicore）架構下，當多個核心各自擁有獨立的 L1/L2 Cache 時，Q4 的「寫入策略」會進一步延伸出核心之間如何保持資料同步的關鍵課題——也就是快取一致性（Cache Coherence，如 MESI 協定）。

內容總結：
<br>本投影片提出記憶體階層設計的四大核心問題，建立評估與設計快取及虛擬記憶體的標準框架：Q1 區塊配置決定資料可存放於上層的哪些位置；Q2 區塊搜尋探討如何快速定位已存在的區塊（兩者直接牽動關聯度與硬體搜尋成本的權衡）；Q3 區塊替換決定在發生失誤且空間已滿時應淘汰哪個舊區塊（如 LRU、隨機）；Q4 寫入策略則規範寫入資料時如何維持上下層級的資料一致性（如 Write-Through 與 Write-Back）。掌握這四個維度，便能系統化地分析所有記憶體階層架構的優劣。

四大核心問題總表：
|問題	|主題	|典型技術|
|--|--|--|
|Where can a block be placed?	|Placement	|Direct-Mapped、Set Associative|
|How is a block found?	|Identification	|Tag、Index、Offset|
|Which block should be replaced?	|Replacement	|LRU、FIFO、Random|
|What happens on a write?	|Write Policy	|Write Through、Write Back|

## Summary of Memory Hierarchy（記憶體階層總結）
<div align="left" >
  <img src="./Images/22AR_Memory-0012.png" width="80%"> (39:32)
</div>

教學內容英/中翻譯比對：
<br>Summary of Memory Hierarchy |	記憶體階層總結
- Two different types of locality: | 兩種不同類型的局部性：
  - Temporal Locality (Locality in Time)<br>時間局部性（時間上的集中性）
  - Spatial Locality (Locality in Space)<br>空間局部性（空間位址上的集中性）
- Using the principle of locality: | 運用局部性原理的目標：
  - Present the user with as much memory as is available in the cheapest technology.<br>為使用者提供等同於「最便宜儲存技術」所能達到的最大記憶體容量
  - Provide access at the speed offered by the fastest technology.<br>同時提供等同於「最快速儲存技術」所能達到的存取速度
- DRAM is slow but cheap and dense:	| DRAM 速度較慢，但價格便宜且密度高：
  - Good for presenting users with a BIG memory system<br>適合用來為使用者建構「大容量」的記憶體系統
- SRAM is fast but expensive, not very dense: | SRAM 速度快，但價格昂貴且密度不高：
  - Good choice for providing users FAST accesses<br>是為使用者提供「高速存取」的最佳選擇

教學重點內容：
<br>這張投影片為整個「記憶體階層基礎概念」單元做了一個首尾呼應的完美收束，核心重點如下：
- 理論與硬體的黃金結合：重新點出時間局部性與空間局部性是整個架構得以運作的靈魂。正因為程式具備這兩種特性，系統才能把「極速但昂貴」的 SRAM（作為 Cache）與「大容量但較慢」的 DRAM（作為 Main Memory）結合起來，同時滿足使用者對「速度」與「容量」的雙重渴望。
- 各司其職的硬體定位：清楚總結了兩種核心半導體記憶體的任務分工——SRAM 負責衝刺速度，DRAM 負責撐起容量，兩者缺一不可。

我的看法與現代架構延伸：
- 極佳的教學閉環（Pedagogical Closure）：回顧這一系列投影片，從最初的技術物理特性對比（SRAM vs. DRAM vs. Disk），到延遲鴻溝（Memory Wall）、階層原理、局部性解釋、管理機制與四大設計問題，最後收斂回這張精煉的總結，邏輯層層遞進、毫無贅字，非常適合用來檢視自己是否真正打通了整章的脈絡。
- 現代計算機架構的延伸視野：這套以 SRAM 與 DRAM 構築的經典兩層（或三層）核心，在現代高效能運算與 AI 時代依然是基本盤，但在兩端都延伸出了更豐富的光譜——在最上層，晶片內部透過 3D 封裝與 HBM（高頻寬記憶體） 拉近了運算單元與大容量記憶體的距離；在最下層，NAND Flash（SSD） 則成了 DRAM 與傳統硬碟之間的重要緩衝。不過無論技術如何演進，背後「利用局部性原理、以階層化彌補單一元件物理極限」的核心思想始終不變。

內容總結：
<br>本投影片為記憶體階層單元的核心總結，串聯起軟體行為與硬體架構的協同設計。透過運用時間局部性與空間局部性兩大原理，系統得以將不同物理特性的元件整合成階層架構，為使用者同時營造出「具備最便宜技術的大容量」與「具備最快速技術的高速度」之理想記憶體體驗。在實際硬體分工上，速度快但密度低、成本高的 SRAM 專責提供高速存取（快取）；而速度較慢但高密度、低成本的 DRAM 則負責建構龐大的記憶體空間（主記憶體）。



# The basics of caches（快取憶記體基礎）
- [Levels of Memory Hierarchy（記憶體階層的各個層級）](#levels-of-memory-hierarchy記憶體階層的各個層級4146)


## Levels of Memory Hierarchy（記憶體階層的各個層級）(41:46)
<div align="left" >
  <img src="./Images/22AR_Memory-0013.png" width="80%"> (41:46)
</div>

教學內容英/中翻譯比對：
<br>Levels of Memory Hierarchy | 記憶體階層的各個層級
- 紅色圈選核心焦點：
  - Cache $\leftrightarrow$ Blocks $\leftrightarrow$ Memory (managed by cache controller)<br>快取記憶體（Cache） $\leftrightarrow$ 區塊（Blocks） $\leftrightarrow$ 主記憶體（Memory）（由快取控制器管理）

教學重點內容：
<br>這張投影片與前面第 8 張架構圖相同，但講者特別用紅色圓圈將「Cache $\leftrightarrow$ Blocks $\leftrightarrow$ Memory（cache controller）」框選出來，具有明確的課程轉折意義：
- 鎖定接下來的教學主戰場（Cache 設計）：整座記憶體階層金字塔橫跨了編譯器、硬體電路與作業系統三大領域；透過這個紅圈，課程正式把焦點從「宏觀的記憶體階層概念」收斂到微架構最核心的硬體層級——快取記憶體（Cache）與主記憶體（Main Memory）之間的互動。
- 點出硬體快取的三個關鍵要素：
  - 互動雙方：速度極快的 SRAM（Cache）與容量較大的 DRAM（Memory）。
  - 最小搬運與判定單位：固定大小的 Blocks（區塊，又稱 Cache Line）。
  - 唯一管理者：完全不依賴作業系統或編譯器介入，而是由純硬體邏輯的 Cache Controller（快取控制器） 在奈秒(ns)級時間內全自動完成資料搜尋、命中判斷與區塊替換。

我的看法與課程脈絡連結：
- 承上啟下的「章節路標（Signpost）」：在教學節奏上，先展示完整全貌、再用紅圈局部放大，能幫助學習者在腦中建立清晰的空間定位——知道接下來要探討的「直接映射（Direct Mapped）、集合關聯（Set-Associative）、LRU 替換與 Write-Back 寫入策略」等複雜硬體機制，全都是發生在這個紅圈內部的故事。
- 從單層擴展至多層現代架構：雖然圖中只畫出一個 Cache 方塊，但在現代處理器中，這個紅圈內部通常被進一步拆分為 L1（指令/資料分離）、L2（核心私有）與 L3（多核心共享） 三層快取，且各層之間同樣遵循以 Blocks 為單位、由硬體快取控制器自動管理的運作原則。

內容總結：
- 本投影片在完整的記憶體階層金字塔中，特別以紅圈標註出 Cache（快取）與 Memory（主記憶體）之間的互動層級，正式宣告課程重心聚焦於硬體快取設計。在此關鍵層級中，資料以固定大小的 Blocks（區塊） 為基本單位進行傳輸，並完全交由高速硬體電路——快取控制器（Cache Controller） 全自動調度，無需軟體介入。透過鎖定這個高頻率資料交換的核心樞紐，為接下來深入探討快取映射、搜尋、替換與寫入策略建立明確的架構定位。

## Cache Memory（快取記憶體）(42:44)
<div align="left" >
  <img src="./Images/22AR_Memory-0014.png" width="80%"> (41:46)
</div>

教學內容英/中翻譯比對：
<br>Cache Memory | 快取記憶體
- Cache memory | 快取記憶體
  - The level of the memory hierarchy closest to the CPU
- Given accesses $X_1, \dots, X_{n-1}, X_n$  | 假設有一連串的記憶體存取序列：$X_1, \dots, X_{n-1}, X_n$
  - a. Before the reference to $X_n$（格內依序包含：$X_4, X_1, X_{n-2}, \text{空位}, X_{n-1}, X_2, \text{空位}, X_3$）<br>a. 在存取資料 $X_n$ 之前（快取內已存放先前存取過的 $X_1, X_2, X_3, X_4, \dots, X_{n-1}$ 等區塊）
  - b. After the reference to $X_n$（下方空位填入加粗框線的 $X_n$）|<br>b. 在存取資料 $X_n$ 之後（發生失誤後，將 $X_n$ 從下層主記憶體載入並填入快取的空位中）
- How do we know if the data is present? <br>我們如何知道所需的資料是否已經存在於快取中？
- Where do we look?<br>我們應該去快取的哪個位置尋找該資料？

教學重點內容：
<br>這張投影片正式揭開「快取記憶體內部運作機制」的序幕，核心重點如下：
- 快取的系統定位與狀態演變：定義快取為最貼近 CPU 的記憶體層級（暫存器除外），並透過左右兩張狀態圖（a 與 b）具體展示一次 Cache Miss（快取失誤） 的動態過程：當 CPU 依序存取 $X_1$ 到 $X_{n-1}$ 後，這些資料已留在快取中；接著當 CPU 請求尚未在快取內的 $X_n$ 時，系統會將 $X_n$ 從主記憶體複製進快取的空槽中，以備未來再次存取（時間局部性）。
- 引出硬體設計的兩大核心難題：在圖示右側拋出兩個直指硬體電路實作的靈魂拷問——「去哪裡找（Where do we look?）」與「怎麼確認找到了（How do we know if the data is present?）」。這兩個問題直接對應到快取硬體結構中最關鍵的兩個欄位：Index（索引，決定尋找位置） 與 Tag／Valid Bit（標籤與有效位元，用來核對資料身分與有效性）。

我的看法與課程脈絡連結：
- 從「概念」落地到「硬體位址拆解」的絕佳引子：在前面幾張投影片中，我們一直在談宏觀的原理與設計問題；而這張投影片用一張極簡的狀態前後對比圖，把抽象的「Hit / Miss」具象化為硬體設計問題。因為快取的容量遠小於主記憶體（多個主記憶體位址必須共用有限的快取槽位），硬體不能只靠「看一眼」就知道 $X_n$ 在不在裡面——必須建立一套「位址映射（Mapping）」規則來回答 Where do we look，並透過儲存高位元位址作為「標籤（Tag）」來回答 How do we know it's present。
- 緊接而來的教學主軸（Direct-Mapped Cache）：投影片中故意把 $X_1, X_2, X_3, X_4$ 分散放在快取的不同格子裡（而非從上到下依序填滿），其實已經悄悄埋下了伏筆——暗示資料在快取中的擺放位置並不是隨便找個空位塞進去，而是由其記憶體位址透過特定規則（如取餘數 Modulo）決定位置，這正是下一張投影片將要介紹的「直接映射（Direct-Mapped）」核心概念。

內容總結：
- 本投影片正式進入快取記憶體（Cache Memory）的內部機制探討，定義其為記憶體階層中最靠近 CPU 的層級。透過存取序列 $X_1$ 至 $X_n$ 的前後狀態對比圖，展示了當新請求的資料 $X_n$ 不在快取中（發生失誤）時，系統會將其從主記憶體載入並填入快取空位。針對這項運作，投影片在右側提出兩個決定硬體電路設計的核心問題：「如何知道資料是否存在？」以及「該去哪裡尋找？」，藉此引出後續快取位址映射（Index）與標籤比對（Tag）的關鍵架構。

## Basics of Cache（快取記憶體基礎）(43:23)
<div align="left" >
  <img src="./Images/22AR_Memory-0015.png" width="80%"> (43:23)
</div>

教學內容英/中翻譯比對
<br>Basics of Cache | 快取記憶體基礎
- Our first example: **direct-mapped cache** | 我們的第一個範例：直接映射快取（Direct-Mapped Cache）
- Block Placement : | 區塊配置策略（Block Placement）
  - For each item of data at the lower level, there is exactly one location in cache where it might be<br>對於下層（主記憶體）中的每一個資料項目，在快取中都「只有唯一一個」可以存放的位置
  - Address mapping: modulo number of blocks<br>位址映射規則：對快取中的區塊總數取餘數（Modulo，即 $\text{Block Address} \pmod{\text{Number of Cache Blocks}}$）

圖示說明 (Diagram Illustration):
- 上方 8 格方塊（Index 000 至 111，標示灰色為 001、橘色為 101）：上層快取（共 8 個區塊位置，索引為 3 位元二進位 000～111）
- 下方 32 格方塊（位址 00001, 00101, 01001, 01101, 10001, 10101, 11001, 11101 連線至上方）：下層主記憶體（所有尾數為 001 的灰色區塊皆只能映射到快取的第 001 格；所有尾數為 101 的橘色區塊皆只能映射到快取的第 101 格）

教學重點內容：
<br>這張投影片正式回答了上一張投影片提出的第一個問題（Where do we look?，我們該去哪裡尋找？），並透過最基礎的 Direct-Mapped Cache（直接映射快取） 展示硬體如何用極簡電路完成位址對應，核心重點如下：
- 「一對一（多對一）」的嚴格位置限制：主記憶體容量遠大於快取（圖中下方有 32 個區塊，上方快取只有 8 個位置），因此多個主記憶體區塊必須共用同一個快取位置。在直接映射設計中，每個主記憶體區塊沒有選擇權，只能被放在唯一指定的快取格子裡。
- 取餘數（Modulo）與二進位位元擷取的硬體巧思：計算公式為 $(\text{區塊位址}) \bmod (\text{快取區塊總數})$。圖中刻意將快取區塊數設為 $8$（$2^3$），此時取餘數在二進位硬體電路中完全不需要任何除法器——只要直接截取記憶體區塊位址的最低 3 個位元（LSB）即可！例如圖中下方所有結尾為 001 的灰色區塊（00001、01001、10001、11001）全都指向快取的 001 號位置；結尾為 101 的橘色區塊則全都指向 101 號位置。

我的看法與系統設計連結：
- 速度極致化與「衝突失誤（Conflict Miss）」的代價：Direct-Mapped Cache 是硬體複雜度最低、查詢速度最快（Hit Time 最短）的設計，因為硬體只需根據位址低位元（Index）直接跳到唯一格子檢查即可。然而，這張圖也直接暴露了它最大的致命傷——空間利用率低與衝突失誤（Conflict Miss / Thrashing）：即使快取裡還有其他 6 個空格完全閒置，只要程式剛好交替存取 00001 與 01001 這兩個同樣映射到 001 的區塊，它們就會不斷把對方踢出快取，導致命中率暴跌。
- 從「Index」自然過渡到「Tag（標籤）」的必要性：看著圖中四條灰色連線同時匯聚到快取的 001 格，學習者立刻就能明白下一張投影片要講什麼——既然 00001、01001、10001、11001 都會住進同一間房間，快取必須把前面沒用到的高位元（如 00、01、10、11）記錄下來當作門牌號碼，這就是 Tag（標籤） 欄位的由來。

內容總結：
- 本投影片以直接映射快取（Direct-Mapped Cache）為例，說明快取的區塊配置與位址映射基礎。在此架構下，下層主記憶體的每個資料區塊在快取中僅有唯一一個對應的存放位置，其位置由「區塊位址對快取總區塊數取餘數（Modulo）」決定。當快取區塊數為 $2$ 的次方（如圖中的 $8$ 格）時，硬體只需直接擷取位址的最低幾位元（如 001 或 101）作為索引，無需複雜運算即可瞬間定位，但也因此容易在多個區塊爭搶同一位置時引發衝突失誤。




# 第22BR講 Memory
## Tags and Valid Bits: Block Finding（標籤（Tags）與有效位元（Valid Bits）：區塊搜尋機制）(05:16)
<div align="left" >
  <img src="./Images/22AR_Memory-0016.png" width="80%"> (05:16)
</div>

教學內容英/中翻譯比對：
<br>Tags and Valid Bits: Block Finding | 標籤（Tags）與有效位元（Valid Bits）：區塊搜尋機制
- How do we know which particular block is stored in a cache location?<br>我們如何知道某個快取位置中目前存放的是哪一個特定的主記憶體區塊？
  - Store block address as well as the data<br>在儲存資料（Data）的同時，也一併儲存該區塊的記憶體位址
  - Actually, only need the high-order bits<br>實際上，只需要儲存位址中的「高位元（High-order bits）」部分即可
  - Called the tag<br>這段高位元被稱為 標籤（Tag）
- What if there is no data in a location?<br>如果某個快取位置裡面根本還沒有存放任何有效資料，該怎麼辦？
  - Valid bit: 1 = present, 0 = not present<br>有效位元（Valid bit）：1 代表資料存在且有效，0 代表資料不存在（無效）
  - Initially 0<br>系統啟動（開機）時，所有有效位元皆初始化為 0

教學重點內容：
<br>這張投影片精準回應了記憶體階層設計四大問題中的 Q2（Block Finding：如何確認找到正確資料），核心重點在於引出硬體快取中不可或缺的兩個中繼資料（Metadata）欄位：
- 問題一的解答 $\rightarrow$ 標籤（Tag）：在直接映射（Direct-Mapped）快取中，多個主記憶體區塊會共用同一個快取索引位置（Index）。為了分辨目前住在該位置的究竟是哪一個區塊，硬體必須額外儲存該記憶體位址的高位元部分作為「身分證」，這就是 Tag（標籤）。存取時，只有當「快取內存的 Tag」與「CPU 請求位址的 Tag」完全相符，才算真正找到目標區塊。
- 問題二的解答 $\rightarrow$ 有效位元（Valid Bit）：電腦剛開機或程式剛啟動時，快取裡其實是空的（或殘留著隨機的垃圾電位信號，剛好可能與某個 Tag 吻合）。因此每個快取區塊都必須配有一個 Valid Bit（有效位元）（1 代表資料有效、0 代表無效/無資料）。開機時硬體會將所有 Valid Bit 歸零，只有當 Valid Bit == 1 且 Tag 吻合 時，才算是一次真正的 Cache Hit（快取命中）。
- 為什麼「只需要高位元（High-order bits）」作為 Tag？：在直接映射（Direct-Mapped）快取中，位址的低位元已經被拿來當作尋找位置的 Index（索引） 了（例如前兩張投影片中，所有尾數為 001 的區塊都固定放在快取的第 001 格）。既然住在第 001 格的所有區塊，它們位址的尾數一定都是 001，硬體根本不需要重複儲存這段已知的低位元，只需把前面用來區分彼此的「高位元」存下來當作 Tag 即可，大幅節省了珍貴的 SRAM 空間。
- 

我的看法與課程脈絡連結：
- 「留白提問式」的極佳互動設計：這張投影片的版面刻意留白，只放上兩個核心問句，非常適合課堂上引導學生思考——在講者揭曉答案（加上 Tag 欄位與 Valid Bit 欄位）之前，先讓學習者意識到「單靠 Index 定位是不夠的」。
- 從理論走向硬體位址切分的橋樑：理解了這兩個問題後，就能完全看懂下一階段的記憶體位址切分結構（Address Breakdown）：CPU 發出的一個 32-bit 或 64-bit 記憶體位址，在快取控制器眼中會被精準切為三段——**Tag（用於身分核對）、Index（用於定位格子） 與 Byte Offset（用於在區塊內挑選特定位元組）**。同時，這也揭示了快取晶片除了存放真實資料（Data）外，還必須付出額外的 SRAM 空間（Storage Overhead）來儲存 Tag 與 Valid Bit。

內容總結：
<br>本投影片透過兩個關鍵提問，引出快取記憶體中「區塊搜尋（Block Finding）」的核心硬體機制。首先，由於多個主記憶體區塊會映射到同一個快取位置，系統必須在快取中額外儲存位址高位元作為標籤（Tag），藉此比對並確認目前存放的是哪一個特定區塊。其次，為避免剛開機或未載入資料時誤判殘留的無效電位，每個位置皆需配置一個有效位元（Valid Bit）來標記資料是否存在且有效。唯有當有效位元為 1 且標籤完全吻合時，才構成真正的快取命中（Hit）。

## Cache Example（快取記憶體實作範例）(10:11)
<div align="left" >
  <img src="./Images/22AR_Memory-0017.png" width="80%"> (10:11)
</div>
<div align="left" >
  <img src="./Images/22AR_Memory-0017-1.png" width="49%">
  <img src="./Images/22AR_Memory-0017-2.png" width="49%">
  <img src="./Images/22AR_Memory-0017-3.png" width="49%">
  <img src="./Images/22AR_Memory-0017-4.png" width="49%">
  <img src="./Images/22AR_Memory-0017-5.png" width="49%">
</div>

教學內容英/中翻譯比對：
<br>Cache Example | 快取記憶體實作範例
- 8-blocks, 1 word/block, direct mapped <br>規格設定：8 個區塊（Blocks）、每個區塊 1 個字組（Word）、直接映射（Direct Mapped）
- Initial state<br>初始狀態（系統剛啟動時）

表格欄位 (Table Headers):
- Index (000 ~ 111) | 索引（Index）（共 8 列，由 000 至 111）
- V (N for all rows) | 有效位元（Valid bit）（所有列皆初始化為 N，代表 No / 無效）
- Tag (blank) | 標籤（Tag）（空白，尚未載入任何位址標籤）
- Data (blank) | 資料（Data）（空白，尚未載入任何記憶體內容）

教學重點內容：
<br>這張投影片正式把前面所學的抽象概念（Direct-Mapped、Index、Valid Bit、Tag）組裝成一張具體的硬體狀態追蹤表，為接下來的連續記憶體存取演練（Trace）做好準備，核心重點如下：
- Step 1
  - Word addr: 22 | Binary addr: 10 110
  - Hit/miss: Miss | Cache block: 110
  - 第 1 筆存取（位址 22）： 二進位為 10 110，低 3 位元 Index 為 110。初始有效位元 V=N 故判定為 Miss（強制性失誤）。系統將 V 設為 Y、寫入 Tag = 10、並載入 Mem[10110]。
- Step 2：
  - Word addr: 26 | Binary addr: 11 010
  - Hit/miss: Miss | Cache block: 010
  - 第 2 筆存取（位址 26）： 二進位為 11 010，低 3 位元 Index 為 010。該格目前 V=N 故為 Miss（強制性失誤）。系統將 010 列設為 V=Y、Tag = 11、載入 Mem[11010]（原 110 列的資料保留）。
- Step 3：
  - Word addr: 22 | Binary addr: 10 110 $$\rightarro$ Hit (110)
  - Word addr: 26 | Binary addr: 11 010 $ $\rightarr$ Hit (010)
  - 第 3、4 筆存取（再次讀取 22 與 26）： 查詢 110 與 010 列時，皆符合 V=Y 且 Tag 完全吻合（10 與 11），雙雙判定為 Hit（命中），直接由快取供數（體現時間局部性）。
- Step 4：
  - Word addr: 16 | Binary addr: 10 000 $$\rightarro$ Miss (000)
  - Word addr: 3 | Binary addr: 00 011 $ $\rightarr$ Miss (011)
  - Word addr: 16 | Binary addr: 10 000 $` $\rightar$ Hit (000)
  - 第 5～7 筆存取（讀取 16 $\rightarrow$ 3 $\rightarrow$ 16）：• 首次存取 16（10 000）與 3（00 011）因對應位置為空（V=N）皆為 Miss，分別填入 000（Tag=10）與 011（Tag=00）。
  - 緊接著再次存取 16，000 列已有效且 Tag=10 吻合，判定為 Hit。
- Step 5：
  - Word addr: 18 | Binary addr: 10 010
  - Hit/miss: Miss | Cache block: 010
  - 變更欄位（紅字標示）： Index 010 的 Tag 由 11 -> 10，Data 覆蓋為 Mem[10010]
  - 第 8 筆存取（位址 18，關鍵衝突）： 二進位為 10 010，Index 指向 010。雖然該格 V=Y，但既有 Tag 為 11（原位址 26），與新請求的 Tag = 10 不符，判定為 Miss（衝突失誤）。因直接映射無其他位置可放，硬體直接將 Tag 改寫為 10 並覆蓋資料為 Mem[10010]。

教學重點內容：
<br>這五張投影片透過完整的狀態演進，具體展示了硬體電路的運作邏輯與三種快取失誤（3Cs）中的前兩種：
- 強制性失誤（Compulsory Miss / Cold Miss）：前四次不重複的存取（22, 26, 16, 3）發生 Miss，是因為快取剛啟動時內部為空（V=N），資料從未被載入過。
- 時間局部性的實際驗證：當程式重複存取 22、26 與 16 時，直接觸發 Hit，免去了存取主記憶體的漫長延遲。
- 直接映射的致命傷——衝突失誤（Conflict Miss）：最後一頁（Slide 17-5）是整組範例的高潮。此時快取中明明還有 001、100、101、111 四個空格閒置，但因為位址 18（10 010）與先前的位址 26（11 010）低 3 位元相同（Index 皆為 010），位址 18 只能無情地將位址 26 逐出快取。如果程式接下來又想讀取 26，就會再次發生 Miss。

我的看法與系統設計連結：
- 「3Cs 模型」的完美視覺化：在計算機結構中，快取失誤分為 Compulsory（強制性）、Capacity（容量性）、Conflict（衝突性） 三類。這組投影片用短短 8 個存取步驟，不靠任何數學公式就讓學習者親眼看見「明明快取還有一半是空的，卻被迫踢掉舊資料」的荒謬感（Conflict Miss），這正是促成後續導入 Set-Associative Cache（集合關聯式快取） 的最強動機。
- 色彩視覺引導的設計巧思：講者在每一頁中都用藍色字體標示當次新載入的資料，在最後一頁發生衝突覆蓋時更特地改用紅色字體（11->10）警示資料遭到替換，讓動態演變一目了然。

內容總結：
本組投影片逐步演示 8 區塊直接映射快取在處理存取序列（22, 26, 22, 26, 16, 3, 16, 18）時的內部狀態演變。初期存取 22、26、16、3 時，因對應索引的 Valid Bit 為 N 而產生強制性失誤，系統隨即填入資料並更新 Tag；隨後重複存取 22、26、16 時，因 V=Y 且 Tag 吻合而順利命中（Hit）。然而最後存取 18（10 010）時，雖快取仍有空位，但因索引 010 已被位址 26（11 010）佔用且 Tag 不符，引發衝突失誤（Conflict Miss）並覆蓋舊資料，具體揭示了直接映射架構的局限性。

## Address Subdivision（快取記憶體實作範例）(15:11)
### 教學資源：[CH5 Memory Hierarchy](https://medium.com/@thk1106/%E4%B8%80%E7%94%9F%E7%A7%91%E7%A7%91%E6%BA%96%E5%82%99%E8%B3%87%E5%B7%A5%E5%9C%A8%E8%81%B7%E5%B0%88%E7%8F%AD%E8%AE%80%E6%9B%B8%E7%AD%86%E8%A8%98-%E8%A8%88%E7%AE%97%E6%A9%9F%E7%B5%84%E7%B9%94-ch5-memory-hierarchy-40c89eb1a9dd)
<div align="left" >
  <img src="./Images/22AR_Memory-0018.png" width="80%"> (15:11)
  <img src="./Images/22AR_Memory-0018-1.webp" width="80%">
</div>

教學內容英/中翻譯比對：
<br>Address Subdivision | 記憶體位址切分
- 1K words, 1-word block: <br>規格設定：總容量 1K（1024）個字組，每個區塊 1 個字組（Direct-Mapped）
  - Cache index: lower 10 bits <br>快取索引（Cache index）：位址中較低的 10 個位元（bits 11 到 2）
  - Cache tag: upper 20 bits<br>快取標籤（Cache tag）：位址中較高的 20 個位元（bits 31 到 12）
  - Valid bit (When start up, valid is 0)<br>有效位元（Valid bit）：系統剛啟動時，所有有效位元皆初始化為 0

硬體電路圖標註 (Hardware Diagram):
- Address (showing bit positions): 31 30 ... 13 12 | 11 ... 2 | 1 0 (Byte offset)<br>32 位元記憶體位址切分：Tag（20 bits）| Index（10 bits）| Byte offset（2 bits）
- Index (0, 1, 2 ... 1021, 1022, 1023), Valid, Tag, Data (32 bits)<br>快取陣列（共 1024 列）：索引、有效位元（1 bit）、標籤（20 bits）、資料（32 bits）
- 比較器（=）與及閘（AND） $\longrightarrow$ Hit / Data <br>標籤比對結果與 Valid bit 經 AND 閘輸出 Hit 訊號，同時輸出 32-bit Data

教學重點內容：
<br>這張投影片將前面抽象的位址概念正式轉化為真實的數位邏輯電路圖，展示了一個標準 32-bit 位址（Byte-addressable）在硬體中如何被拆解並完成比對，核心重點如下：
- 32-bit 位址的三段式精準切分：
  - Byte Offset（位元 1~0，共 2 bits）：因為記憶體是以「位元組（Byte）」為編址單位，而 1 個 Word 等於 4 Bytes（$2^2$），所以最低的 2 個位元用來指定該 Word 內的哪一個 Byte；在這個 1-word block 的範例中，資料是以整個 32-bit Word 讀取，因此這 2 bits 直接被忽略不用。
  - Cache Index（位元 11~2，共 10 bits）：快取共有 $1\text{K} = 1024 = 2^{10}$ 個區塊，因此需要 $\log_2(1024) = 10$ 個位元作為索引，用來從 0 到 1023 列中選出唯一對應的那一列。
  - Cache Tag（位元 31~12，共 20 bits）：扣掉右邊的 10 bits Index 與 2 bits Byte Offset 後，剩下的高 20 位元（$32 - 10 - 2 = 20$）全部用來當作門牌標籤（Tag）。
- 快取命中的硬體邏輯電路（Comparator + AND Gate）：圖下方清楚畫出了判斷 Hit 的組合邏輯電路——硬體根據 Index 讀出該列的 Tag 與 Valid bit，將讀出的 20-bit Tag 與位址高 20 位元送入相等比較器（=），再將比較結果與 Valid bit 一起送入 AND 閘；唯有兩者皆為 1，才會輸出 Hit = 1 通知 CPU 資料有效。

我的看法與系統設計連結：
- 「零延遲的位元連線（Hardwired Routing）」之美：注意看電路圖中從 Address 到 Index 與 Tag 的連線，中間完全沒有經過任何加減乘除運算器！在硬體設計中，所謂的「切分位址」其實只是在電路佈線（Wiring）時，把匯流排的第 2~11 條銅線直接接到解碼器（Index）、把第 12~31 條銅線直接接到比較器（Tag）。這正是硬體快取速度能達到奈秒級的關鍵原因。
- 從這張圖直接推算「真實 SRAM 總容量（Total Bits）」的經典考題：這張圖是計算機結構必考題的標準原型——雖然這個快取只存了 $1\text{K words} = 32\text{ Kbits}$ 的有效資料（Data），但從圖中可以清楚看見每一列還必須額外儲存 1-bit Valid 與 20-bit Tag。因此這顆快取實際消耗的總 SRAM 位元數為 $1024 \times (32 + 20 + 1) = 54,272\text{ bits}$（高達標稱資料量的 1.65 倍！）。

內容總結：
<br>本投影片以容量 1K words、每區塊 1 word 的直接映射快取為例，展示 32 位元記憶體位址在硬體電路中的切分與比對架構。位址由右至左依序切分為 2 bits 的 Byte Offset（Word 內位元組偏移）、10 bits 的 Cache Index（定位 1024 個快取列之一），以及高 20 bits 的 Cache Tag（辨識區塊身分）。讀取時，硬體依 Index 取出該列的 Tag 與 Valid bit，透過比較器核對 Tag 是否相符，並與 Valid bit 經由 AND 閘運算，最終產生判定資料有效的 Hit 訊號。

## Example: Larger Block Size | 較大的區塊大小（Larger Block Size）
<div align="left" >
  <img src="./Images/22AR_Memory-0019.png" width="80%"> (24:11)
</div>

教學內容英/中翻譯比對
<br>Example: Larger Block Size | 範例：較大的區塊大小（Larger Block Size）
- 64 blocks, 16 bytes/block | 假如：規格設定：我有快取共有 64 個區塊（Blocks），每個區塊大小為 16 位元組（Bytes）
  - To what block number does address 1200 map? <br>問題：記憶體位址 1200（Byte address）會映射到快取中的哪一個區塊編號？
- Block address = $\lfloor 1200 / 16 \rfloor = 75$<br>計算區塊位址： $\lfloor 1200 / 16 \rfloor = 75$（先除以區塊大小 16，求出它是主記憶體的第 75 個區塊）
- Block number = $75 \text{ modulo } 64 = 11$<br>計算快取區塊編號（Index）： $75 \bmod 64 = 11$（對快取總區塊數 64 取餘數，得出映射到第 11 號位置）
- $1200 = 10010110000_2 / 10000_2 \Rightarrow 1001011_2$<br>二進位硬體視角（除法）： $1200_{10} = 10010110000_2$，除以 $16$（$10000_2$）相當於右移並捨棄最低 4 個位元（Offset），得到區塊位址 $1001011_2$（即 75）
- $1001011_2 \Rightarrow 001011_2$<br>二進位硬體視角（取餘數）： $1001011_2$ 對 $64$（$2^6$）取餘數，相當於直接保留最低的 6 個位元，得到 001011（即十進位 11）

位址切分圖示 (Address Format): | 32 位元記憶體位址切分：
<br>31 ... 10 (Tag: 22 bits) | 9 ... 4 (Index: 6 bits) | 3 ... 0 (Offset: 4 bits)<br>高 22 位元為 Tag（位元 31～10）| 中間 6 位元為 Index（位元 9～4）| 最低 4 位元為 Offset（位元 3～0）

教學重點內容：
<br>這張投影片將先前「1 word/block」的簡化模型推進到真實的多位元組區塊（Multi-byte Block）設計，核心重點在於呈現區塊變大後，位址偏移量（Offset）的演變與二進位硬體運算的本質：
- 兩階段算術與二進位位元擷取的完美對應：
  - 第一步（決定區塊位址）：因為每個 Block 包含 $16\text{ Bytes}$（$2^4$），位址 1200 必須先除以 16（無條件捨去取整數 $\lfloor 1200 / 16 \rfloor = 75$），才能知道它屬於哪一個主記憶體區塊。在二進位電路中，除以 $2^4$ 就是直接砍掉最右邊的 4 個位元（0000），這 4 個位元正是用來在 16 Bytes 區塊內部挑選特定位元組的 Byte Offset（位元 3～0）。
  - 第二步（決定快取位置 Index）：快取共有 $64$ 個區塊（$2^6$），因此將區塊位址 75 對 64 取餘數得到 11。在二進位電路中，對 $2^6$ 取餘數就是直接截取接下來的 6 個位元（001011）作為 Index（位元 9～4），剩下的最高 22 個位元（1 補滿高位至 32 bits）則成為 Tag（位元 31～10）。

我的看法與系統設計連結：
- 「空間局部性（Spatial Locality）」的完整體現：當區塊大小從先前的 4 Bytes（1 word）擴大為 16 Bytes（4 words）時，只要 CPU 發生一次 Cache Miss 讀取位址 1200（二進位 1001011 0000），快取控制器就會一口氣把 1200 到 1215（Offset 從 0000 到 1111）這連續 16 個位元組全部搬進快取的第 11 號區塊中。接下來程式只要依序存取 1201、1204、1208 等相鄰位址，它們的 Tag 與 Index 完全相同，全部都會直接 Hit！
- 總容量固定下的位元消長規律：在快取總資料容量（本例為 $64 \times 16 = 1024\text{ Bytes} = 1\text{ KB}$）維持不變的前提下，把 Block Size 加大，會讓 Offset 變寬、同時讓總區塊數減少（Index 變窄），而兩者相加（$\text{Index} + \text{Offset} = 10\text{ bits}$）剛好等於總容量的對數值（$\log_2(1024) = 10$），因此 Tag 的長度（22 bits）其實維持不變。這是系統設計中非常漂亮的數學不變量（Invariant）。

Tag - Index - Offset
<br>Tag（22 bits，位元 31～10）： 0000000000000000000001（即十進位 1，補齊高 22 位元）
<br>Index（6 bits，位元 9～4）： 001011（即十進位 11）
<br>Offset（4 bits，位元 3～0）： 0000（即十進位 0）   
```
       Tage             index   offset
31                   10|9    4|3  0|
|0000000000000000000001|001011|0000|
```



內容總結：
- 本投影片以「64 個區塊、每區塊 16 Bytes」的快取為例，說明當區塊擴大後，硬體如何將位址 1200 映射到快取位置。計算分為兩步：先將位址除以區塊大小 $16$ 求出主記憶體區塊位址（$\lfloor 1200/16 \rfloor = 75$），再對快取總區塊數 $64$ 取餘數得出快取索引（$75 \bmod 64 = 11$）。對應到 32 位元二進位架構，硬體無需除法器，只需直接將位址由右至左切分為 4 bits 的 Offset（區塊內位元組偏移）、6 bits 的 Index（定位 64 個區塊之一）與 22 bits 的 Tag。

### 請列出常見2^n
| \(n\) | \(2^n\) | \(n\) | \(2^n\) |
|---:|---:|---:|---:|
| 0 | 1 | 9 | 512 |
| 1 | 2 | 10 | 1,024 |
| 2 | 4 | 11 | 2,048 |
| 3 | 8 | 12 | 4,096 |
| 4 | 16 | 13 | 8,192 |
| 5 | 32 | 14 | 16,384 |
| 6 | 64 | 15 | 32,768 |
| 7 | 128 | 16 | 65,536 |
| 8 | 256 | | |

當數值代表 位元組（B） 時，常見容量如下。
| 次方 | 位元組數 | 二進位容量 |
|---|---:|---:|
| \(2^{10}\) | 1,024 B | 1 KiB |
| \(2^{20}\) | 1,048,576 B | 1 MiB |
| \(2^{30}\) | 1,073,741,824 B | 1 GiB |
| \(2^{32}\) | 4,294,967,296 B | 4 GiB |
| \(2^{40}\) | 1,099,511,627,776 B | 1 TiB |

## Block Size Considerations | 區塊大小（Block Size）的設計考量(30:35)
<div align="left" >
  <img src="./Images/22AR_Memory-0020.png" width="80%"> (30:35)
</div>

教學內容英/中翻譯比對
<br>Block Size Considerations | 區塊大小（Block Size）的設計考量
- Larger blocks should reduce miss rate | 較大的區塊照理應能降低失誤率（Miss Rate）
  - Due to spatial locality<br>因為能更充分地利用「空間局部性（Spatial Locality）」
- But in a fixed-sized cache | 但在「固定總容量」的快取記憶體中：
  - Larger blocks $\Rightarrow$ fewer of them <br>單一區塊變大 $\Rightarrow$ 快取能容納的「區塊總數」就會變少
    - More competition $\Rightarrow$ increased miss rate<br>彼此競爭加劇（衝突增加） $\Rightarrow$ 反而導致失誤率上升
- Larger miss penalty | 同時會帶來「更大的失誤懲罰（Miss Penalty）」
  - Larger blocks $\Rightarrow$ pollution<br>區塊過大 $\Rightarrow$ 容易造成「快取污染（Cache Pollution）」
  - Can override benefit of reduced miss rate<br>失誤懲罰增加的代價，可能會抵銷甚至超過「失誤率降低」所帶來的好處
  - Early restart and critical-word-first can help<br>可透過「提早重啟（Early Restart）」與「關鍵字組優先（Critical-Word-First）」技術來緩解此問題

教學重點內容：
<br>這張投影片深入剖析了計算機結構中最經典的效能權衡（Trade-off）之一：快取區塊（Block / Cache Line）是不是越大越好？ 核心重點包含三個層面：
- 空間局部性 vs. 衝突競爭的拔河（Miss Rate 的 U 型曲線）：放大 Block Size 雖然能一口氣預先載入更多相鄰資料、降低強制性失誤（Compulsory Miss）；但因為快取晶片面積（總容量）固定，區塊變大意味著「格子數變少」，不同資料搶同一格的機率大增（Conflict Miss 上升）。當區塊超過某個臨界點後，總失誤率反而會觸底反彈。
- 快取污染（Cache Pollution）與失誤懲罰惡化：區塊越大，每次發生 Miss 時從 DRAM 搬運整塊資料的傳輸時間（Transmit Time）就越長，直接拉高 Miss Penalty；而且如果程式根本用不到區塊裡順便載入的其他資料，這些無用資料不僅浪費頻寬，還把原本有用的資料擠出快取，這就是所謂的「快取污染（Pollution）」。
- 降低大區塊失誤懲罰的兩大硬體優化技巧：
  - Early Restart（提早重啟）：記憶體仍依序傳輸整個區塊，但只要 CPU 真正要的那個 Word 一傳到，就立刻解除 CPU 停頓（Stall）讓它繼續執行，不必傻等整個區塊全部傳完。
  - Critical-Word-First（關鍵字組優先）：更進一步直接要求主記憶體「調整傳送順序」，優先把 CPU 急需的那個 Word 排在第一個傳送，收到後立刻交給 CPU，其餘部分再慢慢在背景補齊。

我的看法與系統設計連結：
- 用 AMAT 公式一眼看穿設計的黃金平衡點：這張投影片完美呼應了我們先前建立的公式 $\text{AMAT} = \text{Hit Time} + (\text{Miss Rate} \times \text{Miss Penalty})$。許多初學者誤以為只要把 Miss Rate 壓到最低就是好設計，卻忽略了右邊乘上的 Miss Penalty 也會隨之膨脹。在現代處理器（如 x86 與 ARM）中，經過數十年的量化實驗權衡，L1/L2/L3 Cache 的 Cache Line 大小幾乎都收斂在 64 Bytes 左右，正是這條 AMAT 曲線在現代記憶體頻寬與延遲條件下的最佳甜蜜點。
- 從硬體設計到軟體資料結構的啟發：理解了「快取污染（Pollution）」後，就能明白為什麼在高效能系統開發（如資料庫或遊戲引擎）中，會將經常一起讀取的熱資料（Hot Data）集中打包成緊湊的陣列（SoA, Structure of Arrays），而把極少讀取的冷欄位（Cold Data）拆開存放——目的就是避免讓冷資料佔據同一個 64-Byte Block，白白浪費珍貴的快取空間與傳輸頻寬。

內容總結：
- 本投影片探討調整快取區塊大小（Block Size）的效能權衡。雖然加大區塊能藉由空間局部性降低失誤率，但在固定總容量的快取中，區塊變大意謂著區塊總數減少，反而會加劇位置競爭並推升失誤率。此外，大區塊不僅會延長單次搬運時間、拉高失誤懲罰（Miss Penalty），還可能載入大量無用資料造成快取污染（Pollution），抵銷失誤率下降的效益。為緩解大區塊的傳輸延遲，硬體常導入提早重啟（Early Restart）與關鍵字組優先（Critical-Word-First）技術，讓 CPU 收到所需字組後即刻恢復運作。

## Block Size Considerations | 區塊大小（Block Size）的設計考量(35:42)
<div align="left" >
  <img src="./Images/22AR_Memory-0021.png" width="80%"> (35:42)
  <img src="./Images/22AR_Memory-0021-1.webp" width="80%">
</div>

教學內容英/中翻譯比對
<br>Block Size on Performance | 區塊大小（Block Size）對效能的影響
- Increase block size tends to decrease miss rate <br>增加區塊大小通常有降低失誤率（Miss Rate）的趨勢

數據圖表標註 (Chart Labels):
- Y 軸：Miss rate (0%, 5%, 10%) | 縱軸：失誤率（Miss rate）（範圍 0% 至 10%）
- X 軸：Block size (16, 32, 64, 128, 256) | 橫軸：區塊大小（Block size）（單位為 Bytes，從 16 到 256）
- 四條曲線標示：4K, 16K, 64K, 256K<br>代表四種不同「快取總容量（Cache Size）」的實驗曲線（4 KB、16 KB、64 KB、256 KB）

教學重點內容
<br>這張經典數據圖（出自 Hennessy & Patterson 教科書）精準驗證了上一張投影片所講的物理與架構法則，核心重點包含三個觀察維度：
- block size 大 → 一次能載入更多鄰近資料 → hit rate 可能上升。
- 但如果 block size 過大，接近整個 cache 的大小，實際能存放的 block 變少，反而會降低 hit rate。
- 整體趨勢（空間局部性的威力）：無論快取總容量多大，當 Block Size 從 16 Bytes 適度增加到 32 或 64 Bytes 時，所有曲線的 Miss Rate 都會明顯下降，證明加大區塊確實能有效發揮空間局部性（Spatial Locality）。
- 小容量快取的「U 型反彈現象」（4K 與 16K 曲線）：觀察最上方的 4K 快取曲線（以及較不明顯的 16K 曲線），當 Block Size 超過 64 Bytes 繼續放大到 128 甚至 256 Bytes 時，失誤率不僅不再下降，反而觸底反彈、大幅飆升（4K 快取在 256 Bytes 時的失誤率甚至比 16 Bytes 時還高！）。原因正是上一張投影片提到的：總容量只有 4K 時，把單一區塊切到 256 Bytes 導致整個快取只剩下區區 16 個格子，劇烈的衝突競爭（Conflict Miss）與快取污染（Pollution）徹底壓垮了空間局部性的好處。
- 大容量快取的緩衝能力（64K 與 256K 曲線）：當快取總容量夠大（如 64K 或 256K）時，即使單一區塊放大到 256 Bytes，總區塊數依然充足，因此衝突惡化的現象大幅減緩，曲線趨於平緩。

我的看法與系統設計連結：
- **「64 Bytes Cache Line」成為業界黃金標準的鐵證**：把視線聚焦在圖表橫軸中央的 64 刻度——在 4K、16K、64K 甚至 256K 這四條不同容量的曲線上，64 Bytes 幾乎都是失誤率曲線的最低點（或轉折平緩點）！而且別忘了這張圖只畫出了 Miss Rate，如果再把隨區塊變大而線性上升的 Miss Penalty 乘進去計算總時間（AMAT），超過 64 Bytes 的效能懲罰會更加顯著。這張圖完美解釋了為何從 Intel x86 到 Apple Silicon／ARM 架構，現代 CPU 的 Cache Line 大小幾乎清一色定案為 64 Bytes。
- 從圖表讀取「建築師思維」：在計算機結構的學習中，看懂這張圖的關鍵在於學會「控制變因與邊界條件分析」——沒有任何一個參數調整是線性無限變好的（No Silver Bullet）；當你看到 4K 曲線在右半邊往上翹時，腦中就要能立刻浮現「Block 變大 $\rightarrow$ Block 數量變少 $\rightarrow$ Conflict Miss 暴增」的因果鏈。

內容總結：
- 本投影片以實際實驗數據圖表，呈現區塊大小（16 至 256 Bytes）與快取總容量（4K 至 256K）對失誤率的綜合影響。初期適度增加區塊大小確實能藉由空間局部性降低失誤率；然而在小容量快取（如 4K 與 16K）中，當區塊超過 64 Bytes 繼續放大時，因總區塊數急劇減少引發嚴重衝突與污染，失誤率反而出現明顯反彈上升。相對地，大容量快取（64K、256K）因格子數充足較不受影響。圖表數據印證了 64 Bytes 作為現代快取區塊大小的黃金平衡點。

## Cache Misses | 快取失誤處理機制
<div align="left" >
  <img src="./Images/22AR_Memory-0022.png" width="80%"> (37:40)
</div>

教學內容英/中翻譯比對
<br>Cache Misses | 快取失誤處理機制
<br>Read Hit and Miss: | 讀取命中（Read Hit）與讀取失誤（Read Miss）：
- On cache hit, CPU proceeds normally | 當發生快取命中（Cache Hit）時，CPU 正常繼續執行指令
- On cache miss | 當發生快取失誤（Cache Miss）時：
  - Stall the CPU pipeline | 暫停（Stall / 凍結）CPU 管線執行
  - Fetch block from next level of hierarchy | 從記憶體階層的下一層（如 L2 Cache 或主記憶體 DRAM）擷取目標資料區塊
  - Instruction cache miss | 若為「指令快取失誤（Instruction Cache Miss）」：
    - Restart instruction fetch<br>待指令區塊載入後，重新啟動（Restart）該指令的擷取階段（IF Stage）
  - Data cache miss | 若為「資料快取失誤（Data Cache Miss）」：
    - Complete data access <br>待資料區塊載入後，完成該筆資料的記憶體存取（MEM Stage）並繼續後續管線階段

教學重點內容：
<br>這張投影片將「記憶體系統」與先前所學的「CPU 管線（Pipeline）」正式串聯起來，揭示了快取失誤在處理器內部引發的連鎖反應，核心重點包含三個層面：
- 「停頓（Stall）」是快取失誤的直接代價：在理想的管線化處理器中，每個時脈週期（Clock Cycle）都能推進一條指令；但一旦發生 Cache Miss，因為後續指令需要依賴這條指令抓回來的指令碼或運算元，控制單元必須發出訊號 Stall（凍結）整個 CPU 管線（通常透過將管線暫存器設為不寫入、維持 PC 不變來實現），直到下層記憶體把整塊 Block 搬進快取為止。這段被迫凍結的時脈週期，正是我們前面計算的 Miss Penalty（失誤懲罰）。
- 指令快取（I-Cache）與資料快取（D-Cache）的復原差異：現代處理器普遍採用哈佛架構（Modified Harvard Architecture），將 L1 Cache 拆分為指令快取與資料快取。兩者發生 Miss 時，管線恢復執行的切入點不同：
  - I-Cache Miss（發生在管線第 1 級 IF 階段）：指令本身根本還沒抓到，所以資料回來後必須重新執行指令擷取（Restart instruction fetch）。
  - D-Cache Miss（通常發生在管線第 4 級 MEM 階段，如執行 lw 指令時）：指令早已解碼並算好記憶體位址了，只是卡在記憶體讀寫階段等資料，因此資料載入快取後只需直接完成該次資料存取（Complete data access）即可交給下一級寫回（WB）。

我的看法與系統設計連結：
- 「凍結管線（In-Order Stall）」vs. 現代亂序執行（Out-of-Order Execution）的演進：這張投影片展示的是經典五級循序管線（In-Order Pipeline）最直覺的處理方式——「一個人卡住，整條產線全部停下來等（Stall the CPU pipeline）」。而在現代高效能處理器（如 Apple M 系列、Intel Core 或 AMD Ryzen）中，為了避免一次動輒數百個週期的 DRAM 存取讓整顆 CPU 閒置，工程師導入了 Non-blocking Cache（非阻塞式快取） 搭配 Out-of-Order Execution（亂序執行）：當某條 load 指令發生 D-Cache Miss 時，CPU 不會全線凍結，而是把它放進保留站（Reservation Station）等待，先搶先執行後面不依賴該資料的獨立指令，藉此把 Miss Penalty 隱藏起來（Latency Hiding）。
- 承上啟下的課程邏輯（從 Read 走向 Write）：注意這張投影片左上角的第一行小標題寫著 Read Hit and Miss:（讀取命中與失誤）。講者刻意把範圍限定在「讀取（Read）」，因為讀取不會改變記憶體內容，處理相對單純；這也精準預告了下一張投影片的主題——Write Hit and Miss（寫入命中與失誤策略，如 Write-Through 與 Write-Back），也就是四大設計問題中的 Q4！

內容總結：
- 本投影片說明當讀取操作（Read）發生快取命中或失誤時，CPU 管線的處理流程。若為快取命中（Hit），CPU 依正常節奏繼續執行；一旦發生失誤（Miss），控制單元必須立即暫停（Stall）CPU 管線，並從記憶體階層的下一層擷取目標區塊。待區塊載入快取後，依失誤類型採取不同復原動作：若為指令快取失誤，需重新啟動指令擷取（Restart instruction fetch）；若為資料快取失誤，則直接完成該筆資料存取（Complete data access）並解除管線停頓。




## Challenge 01 & 02：Order Book / Multi-Symbol Order Book

**背景**：你有一筆繼承的錢，想買某支股票。你可以掛一個 limit order：「以最高 $30 的價格買入 100 股」。所有掛在市場上的買賣委託集合，稱為 limit order book（委託簿）。市場會即時通知你委託簿的變動，每則訊息要嘛新增一筆委託，要嘛減少某筆委託的量（可能移除）。

**核心操作**：

委託簿有三個主要操作：Add（新增委託）、Cancel（取消委託）、Execute（撮合成交）。目標是讓這三個操作都達到 O(1) 時間複雜度，同時能快速回答「最佳買賣價是多少？」「A 到 B 價位之間有多少量？」等問題。

**推薦資料結構**：

核心概念：用一棵 binary tree 儲存 Limit 物件（依價格排序），每個 Limit 節點是一個雙向 linked list（儲存該價位的所有委託）。買賣兩側各一棵樹。同時用 hash map 以 `orderId` 為 key 儲存每筆委託，另一個 hash map 以 `limitPrice` 為 key 儲存每個價位。

**效能參考**：

在 Intel i5-12450H 上，平均每筆委託延遲約 713 ns，每秒可處理 140 萬筆以上。其中 Cancel 最快（平均 400 ns），新增與修改委託約 700 ns。

---

## Challenge 03：Event Scheduler

**背景**：在 HFT 系統中，需要在精確的未來時間點觸發事件（如訂單超時、報價重整等）。

一個高效的 timer queue 允許事件被排程在未來某個 tick 執行。設計重點：針對高佔用率（high occupancy）優化，假設系統忙碌時 timer 也最忙；最小化事件取消或重排的成本，因為大量事件在觸發前就會被取消。

**常見實作方式**：

**Timing Wheel** 是最常見的高效方法——將時間分成 N 個 bucket，每個 bucket 是一個 list，`per-tick` 時只需 O(1) 工作量。比起 heap（O(log n) 插入），timing wheel 的插入/刪除都是 O(1)，非常適合 HFT 的 timer callback 場景。

---

## Challenge 05：Ring Buffer

**背景**：在 HFT 系統中，網路執行緒和策略執行緒之間需要傳遞行情資料，但不能用 mutex（太慢）。

**SPSC（Single Producer Single Consumer）** ring buffer 使用 `std::atomic` 搭配 acquire-release 語意消除鎖，同時透過 cache line 對齊、power-of-two 大小設計來最小化 cache miss。結果：超過 1.11 億次操作/秒，平均延遲低於 10 ns，尾延遲（tail latency）降低 94%。

**最關鍵的優化細節**：

透過在 writer 和 reader 端分別 cache 對方的 index，可以大幅減少 cache coherency traffic。原因：若 writer 每次寫入都去讀 reader 的 tail index，會造成頻繁的 cache line 爭奪（MESI protocol 下需要 invalidate 對方的 cache line）。

---

## Challenge 06：Seqlock

**背景**：HFT 中常見「一個 writer，多個 reader」的場景（如行情更新廣播），需要 writer 絕不被 reader 阻塞。

Seqlock 的工作原理：writer 更新前將 sequence number +1（變為奇數），完成後再 +1（變為偶數）。Reader 在讀取前後各讀一次 sequence number，若兩次值相同且為偶數，代表讀取期間沒有 write 發生，資料有效；否則重試。它不需要任何 memory bus lock，writer 永遠不會被 reader 阻塞。

**C++11 的實作挑戰**：

在 portable C++11 中實作 seqlock 相當棘手——編譯器可能將 protected data 的 load 移動到 sequence number 的 load 前後，破壞正確性。需要謹慎使用 memory fence 或 atomic 操作。

---

## Challenge 07 & 08：String Map / Ticker Lookup

**背景**：將股票代碼（如 `"AAPL"`）對應到內部資料結構，每筆行情都需要做一次 lookup，必須極快。

**為什麼不用 `std::unordered_map`**：

大部分 open addressing 的 hash map，在 load factor 超過 0.5 時效能會急遽下降。`std::unordered_map` 使用 chaining（separate chaining），指標追蹤造成 cache miss，在 HFT 場景中是主要效能殺手。

**推薦做法**：

使用 open addressing + linear probing 的自訂 HashMap，支援以相關型別（如 `std::string`）查找 `int` key，並提供完整的 `emplace`、`erase`、iteration 介面。這類設計比標準庫實作快很多。

對於 Ticker Lookup（固定 key set），更激進的做法是在編譯期或啟動時建立 **perfect hash**，讓所有 lookup 都是真正的 O(1) 且沒有碰撞。

---

## Challenge 09 & 10：FIX Parser / FIX Encoder

**背景**：FIX（Financial Information eXchange）是金融機構間通訊的標準協議，格式為 `tag=value\x01tag=value\x01...`。

High Frequency FIX Parser 的設計準則：直接在 I/O buffer 上做 parsing，不產生任何中間物件。使用 STL-style 的 forward iterator 介面來讀取欄位，serial access 即可（不需要 random access），寫入 message 時也直接序列化到 buffer。

**效能目標**：

業界開源實作（Fix8）的參考數字：client 端 NewOrderSingle encode 延遲約 1.38 µs，ExecutionReport decode 約 3.75 µs。HFT University 的 baseline 為 9,134 cycles/msg（encode）和 18,495 cycles/KB（parse），有相當大的優化空間。

**常見優化方向**：避免 `memcpy`、使用 SIMD 掃描 delimiter（`\x01`）、預先計算 checksum、unroll field 解析 loop。

---

## Challenge 11：Rolling Counter

**背景**：在 HFT 中常需要統計「過去 N 微秒內發生了多少次事件」（如 order rate limiting、tick frequency 監控）。

**Sliding Window Counter** 結合了固定視窗計數器和滾動 log 兩種方法的優點：同時維護「當前視窗計數」與「前一視窗計數」，根據時間比例加權計算當前滑動視窗內的事件數量，記憶體用量固定（O(1)），且不需要記錄每個 timestamp。

**HFT 的特殊要求**：需要用 `rdtsc` 或 `std::chrono::steady_clock` 取時間戳；環形陣列（ring array of buckets）是常見實作，每個 bucket 記錄某個時間片段的計數，`query` 時 O(1) 掃描所有有效 bucket 求和，`advance` 時清除過期 bucket。

---

讓我用一張圖總結這 10 道題目的核心技術關係：---

<img width="80%" viewBox="0 0 680 520" alt="image" src="https://github.com/user-attachments/assets/df01400a-c4db-4f5c-88f2-0312a97d63c7" />


**學習建議**（難度遞增順序）：

1. **從 01 開始**，先用 `std::map` + `std::unordered_map` 暴力解，再逐步換成 binary tree + doubly linked list
2. **05 Ring Buffer** 是理解 lock-free 程式設計的最佳入門，推薦先讀 [[rigtorp/SPSCQueue](https://github.com/rigtorp/SPSCQueue)](https://github.com/rigtorp/SPSCQueue)
3. **06 Seqlock** 概念簡單但 C++ 實作細節（memory ordering）非常容易出錯
4. **07/08 HashMap** 建議從 open addressing + linear probing 開始自己實作，再和 `absl::flat_hash_map` 比較
5. **09/10 FIX** 需要先了解 FIX 協議格式，推薦看 [[hffix](https://github.com/jamesdbrock/hffix)](https://github.com/jamesdbrock/hffix) 的原始碼
6. **03 Event Scheduler** 和 **11 Rolling Counter** 是最考驗系統設計功力的題目

**參考資料**
- [Implementing a C-level Orderbook in Python](https://www.research.hangukquant.com/p/implementing-a-c-level-orderbook)
- [orderbook - Order Book Programming Problem](https://github.com/panaali/orderbook)
- [Sliding Window Rate Limiting - Design and Implementation](https://arpitbhayani.me/blogs/sliding-window-ratelimiter/)
- [Diagramming System Design: Rate Limiters](https://www.codesmith.io/blog/diagramming-system-design-rate-limiters)
- [Optimizing a ring buffer for throughput](https://rigtorp.se/ringbuffer/)
- [Limit Order Book Implementation for Low Latency Trading (in C++)](https://alexabosi.wordpress.com/2014/08/28/limit-order-book-implementation-for-low-latency-trading-in-c/)
- [Limit Order Book (LOB) Engine — C++20](https://github.com/mansoor-mamnoon/limit-order-book)
- [Ratas - A hierarchical timer wheel](https://github.com/jsnell/ratas)
- [Lock Free Data Structures](https://github.com/BagritsevichStepan/lock-free-data-structures)
- [Seqlock.h](https://github.com/rigtorp/Seqlock)

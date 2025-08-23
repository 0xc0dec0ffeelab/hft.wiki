## 1️⃣ 入門級：理解基本交易邏輯

### **專案建議**

* **簡易限價單簿（Limit Order Book）**

  * 功能：支援限價單、簡單撮合、市價單
  * 重點學習：資料結構（heap、map）、OOP 設計、單執行緒效能
* **簡單交易策略模擬器**

  * 功能：模擬市場價格、簡單交易策略回測
  * 重點學習：數據結構、C++ STL、基本算法

### **參考資源**

* [zyli5313/matching](https://github.com/zyli5313/matching)
* [How I created an Order Matching Engine](https://medium.com/@nishant19072003/how-i-created-an-order-matching-engine-33e0669be77a)
* [order book](https://serious-lynx-a67.notion.site/Order-Book-38158d30a1f8415f9823f2c7d7e5d5a1)
---

## 2️⃣ 進階級：效能優化 + 多執行緒

### **專案建議**

* **多執行緒撮合引擎**

  * 功能：使用多線程處理訂單，benchmark latency
  * 技術重點：`std::thread`, `std::atomic`, lock-free queue
* **高效能 TCP Market Data Handler**

  * 功能：接收模擬市場資料、更新訂單簿
  * 技術重點：Socket programming, epoll / IOCP, memory pooling

### **參考資源**

* [ranjan2829/Live-High-Frequency-Trading-Exchange-Engine](https://github.com/ranjan2829/Live-High-Frequency-Trading-Exchange-Engine)
* [brprojects/Limit-Order-Book](https://github.com/brprojects/Limit-Order-Book)

---

## 3️⃣ 專業級：完整 HFT 系統

### **專案建議**

* **模擬低延遲交易所撮合系統**

  * 功能：

    * 支援限價單、市價單、部分成交、取消訂單
    * 整合模擬市場資料流（Market Data Feed）
    * Benchmark latency (p50, p99)
  * 技術重點：

    * lock-free data structures
    * memory pre-allocation / memory pool
    * NUMA-aware programming / cache optimization
* **策略回測 + 高性能數據分析**

  * 功能：模擬策略在歷史市場資料上的表現
  * 技術重點：高性能數組、並行運算、STL + Eigen / Boost

### **參考資源**

* [chronoxor/CppTrader](https://github.com/chronoxor/CppTrader)
* [omerhalid/Real-Time-Market-Data-Feed-Handler-and-Order-Matching-Engine](https://github.com/omerhalid/Real-Time-Market-Data-Feed-Handler-and-Order-Matching-Engine)
* [QuickFIX (C++ FIX protocol engine)](https://github.com/quickfix/quickfix)

---

## 4️⃣ 補充專案：學習金融知識

* **行情資料解析器**

  * 從 CSV / JSON 解析歷史價格
  * 練習資料處理與統計
* **簡單策略模擬器**

  * Moving Average Crossover、Momentum 策略
  * 可以用小型訂單簿測試策略

---

💡 **建議策略**：

1. **先從單線程 LOB 開始** → 理解資料結構 + 撮合邏輯
2. **加入多執行緒 / lock-free queue** → 學習低延遲
3. **整合 Market Data Feed + 回測系統** → 做成完整作品集
4. **benchmark & profiling** → 可以在面試展示效能數據




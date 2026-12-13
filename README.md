# 快取淘汰策略競賽 Cache Policies

LRU、LFU、FIFO、Random、Clock、ARC 與 OPT/Belady 上限在同一條存取軌跡上比命中率，全部真實實作、逐次精確計數。

## 功能
- 工作負載：Zipf（可調 α）、掃描抗性（熱集+一次性大掃描）、時間局部性（熱集漂移）、cap+1 循環、自訂序列
- 可調容量、軌跡長度、鍵空間、種子；累積命中率曲線、結果表、逐步模式逐格看各策略內容（ARC 顯示 T1/T2/B1/B2/p，Clock 顯示指標與 ref 位元）
- ARC 為 Megiddo & Modha 2003 標準演算法（ghost 清單 + p 適應）；OPT 淘汰未來最久未用者，僅作理論上限

## 注意（簡化）
單位大小物件、無寫入/失效成本、LFU 頻率不衰減、Random 為種子 PRNG。教育用途。

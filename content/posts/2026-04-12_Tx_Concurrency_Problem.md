---
title: "交易隔離等級"
date: 2026-04-12T01:23:51+08:00
tags: ["知識"]
categories: ["程式"]
series: ["Sql"]
draft: false
---

# What we talk this ?
在不同的商業模式下，注重的核心不同，有些要速度，可接受不準確，有些要資料精準，可接受慢一點，有些則絕對不能錯，
所以可透過隔離等級調整資料庫行為，並加上sql語法的調整來做到目標

# Isolation Level 交易隔離等級

併發性能&資料一致性成反比

| **隔離級別** | **Dirty Read** | **Non-Rep. Read** | **Phantom Read**              | **Write Skew** | **實作機制 / 特性** | **適用情境** |  |
| --- | --- | --- |-------------------------------| --- | --- | --- | --- |
| **Read Uncommitted** | ✅ 可能 | ✅ 可能 | ✅ 可能                          | ✅ 可能 (ai fix) | 幾乎不加鎖，直接讀取記憶體中的變動 | 極端效能需求 (極少用) |  |
| **Read Committed** | ❌ 不會 | ✅ 可能 | ✅ 可能                          | ✅ 可能 (ai fix) | 每次**Statement**執行時取得新快照 | PostgreSQL, SQL Server預設 |  |
| **Repeatable Read** | ❌ 不會 | ❌ 不會 | **PostgreSQL**❌ ,MySQL❗**可能** | ❗**可能** | **Transaction**時固定快照 | MySQL 預設 | **PostgreSQL (RR)**與**SQL Server (SI)**透過快照機制已經**完全解決**幻讀。**MySQL (RR)**則是在快照讀下解決，但當前讀（如`UPDATE`）仍可能觸發幻讀。 |
| **Serializable** | ❌ 不會 | ❌ 不會 | ❌ 不會                          | ❌**不會** | SSI (Serializable Snapshot Isolation，可序列化快照隔離) (ai fix) 或兩階段鎖定 (2PL) | 財務清算、嚴格一致性要求 |  |
| **Snapshot Isolation**(非標準) | ❌ 不會 | ❌ 不會 | ❌**不會**                       | ❗**可能** | 以快照為準，**PostgreSQL 的 RR 實質為此級別** | 高併發且需避免幻讀，但要注意寫入衝突 |  |
| **Linearizable**(分散式) | - | - | -                          | - | 不是交易隔離等級，而是針對單一物件讀寫的一致性模型：讀一定看到最新的寫入，不需要時鐘同步(etcd 靠 Raft 共識達成)；Serializable + Linearizable 合起來稱為 Strict Serializability (Spanner 用 TrueTime 做到) (ai fix) | 分散式鎖 (etcd)、全域資料庫 (Spanner) |  |

## 1.Read Uncommitted (RU)

**問題:髒讀 Dirty Read**

還沒commit的東西，就可以讀到

適用:效能第一



| Transaction A                                                                                 | Transaction B                                                                        |
|:----------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------|
| `BEGIN;`<br>`SELECT money FROM customer WHERE id = 1;`<br>`/* money = 100 */`                 |                                                                                      |
|                                                                                               | `BEGIN;`<br>`UPDATE customer SET money = 2000 WHERE id = 1;`<br>`/* money = 2000 */` |
| `SELECT money FROM customer WHERE id = 1;`<br>`/* money = 2000 */`                            |                                                                                      |
| **髒讀 (Dirty Read)**<br>`/* money = 2000 */`<br>`/* money 實際為 100，但 Transaction A 以為是 2000 */` | `ROLLBACK;`<br>`/* money = 100 */`                                                   |


下個級別有改善:  交易要做commit才會被其他交易看到

## 2.Read Committed(RC) (Oracle,PostgreSQL,SQL Server預設)

**問題:不可重複讀 Non-repeatable read**

一個交易內可能兩次無法讀到一樣的東西

A交易時間較長，讀取後，B交易快速完成，導致Ａ交易再次讀取會讀到不一樣的東西(資料的即時性)

適用:高流量

如果前面的檢查邏輯過了，後面再次查詢，邏輯上沒有連貫性


| Transaction A                                                                    | Transaction B                                                                        |
|:---------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------|
| `BEGIN;`<br>`SELECT money FROM customer WHERE id = 1;`<br>`/* money = 500 */`    |                                                                                      |
|                                                                                  | `BEGIN;`<br>`UPDATE customer SET money = 2000 WHERE id = 1;`<br>`/* money = 2000 */` |
|                                                                                  | `COMMIT;`<br>`/* money = 2000 */`                                                    |
| `SELECT money FROM customer WHERE id = 1;`<br>`/* money = 2000 */`               |                                                                                      |
| **無法重覆讀取到相同結果 (non-repeatable read)**<br>第一次讀到 money = 500<br>第二次讀到 money = 2000 |                                                                                      |


下個級別改善: 讀取過的列，其他交易來做變更，我一樣還會讀到同樣的資料

## 3.Repeatable Read(RR)  (MySQL的預設)

**問題:幻讀 Phantom Read** 

因為交易做快照，來保證看到同樣的東西(MVCC)，但實際上是有變更，資料庫內有多版本

| Transaction A | Transaction B |
| :--- | :--- |
| `BEGIN;`<br>`SELECT * FROM product ;`<br>`/* id=1 , price= 300 */` | |
| | `BEGIN;`<br>`INSERT INTO product VALUES (2, 500);`<br>`COMMIT;` |
| `SELECT * FROM product ;`<br>`/* id=1 , price= 300 */`<br>`/* id=2 , price= 500 */` | |
| **幻讀 (Phantom Read)**<br>兩次取得的筆數不相同 | |

註：上表是 SQL 標準(ANSI)定義下、以鎖實作 RR 的資料庫(如 SQL Server 的 RR)才會發生的情況。在 MySQL 與 PostgreSQL 的 RR 下，普通 `SELECT` 讀的是快照，第二次 `SELECT` **不會**看到 id=2。MySQL 實際會發生的幻讀，是先快照讀、再用 `UPDATE` 等當前讀碰到新行後才現身，範例見 [Mysql 的 Repeatable Read & 幻讀](../2026-04-12_tx_mysql_rr/) 的案例 3 (ai fix)


**Phantom Read (幻讀)**：

    - **PostgreSQL RR**：採用 Snapshot Isolation。事務中第一條語句(非 BEGIN)執行的那一刻 (ai fix)，整個資料庫的狀態就固定了，**絕對讀不到**後來插入的行。所以 PG 的 RR 是**不會**有幻讀的。
    - **MySQL RR**：雖然有 Gap Lock，但它是為了保護「寫入」和「強致讀取」。如果你只用普通的`SELECT`（快照讀），雖然不會看到新行，但如果你接著執行`UPDATE`或`INSERT`碰到新行，就會產生衝突或讓新行現身。因此 MySQL 的 RR**並未百分之百**解決幻讀。


## 4.Serializable 序列化:

讓併發的交易結果等同於「一個接一個」執行，但並不是交易期間不給讀取 (ai fix)：
- PostgreSQL 用 SSI 實作，讀寫不互相阻塞，偵測到衝突時其中一個交易會收到 serialization failure，必須重試 (ai fix)
- MySQL 把普通 `SELECT` 轉成加共享鎖的讀取 (`FOR SHARE`)，其他交易仍可讀，但不能寫入被讀過的資料，容易出現鎖等待與死鎖 (ai fix)

代價是重試或鎖等待變多，高流量時效能下降明顯 (ai fix)

適用:精准度第一
---
title: "Mysql 的 Repeatable Read & 幻讀"
date: 2026-04-12T03:23:51+08:00
tags: ["知識"]
categories: ["程式"]
series: ["Sql"]
draft: false
---
## 此篇討論Mysql RR下，預設解決了哪些幻讀，哪些沒解決?如何處理剩下的幻讀問題

# 定義
快照讀 :

- select

當前讀 :

- select xxx lock in share mode
- select xxx for update
- insert (先select 當前)
- update (先select 當前)
- delete  (先select 當前)

# Mysql RR 的實現= MVCC + Next-Key Lock
## 幻讀可能性
### 1.交易都是快照讀=>不會幻讀
| Transaction A | Transaction B |
| :--- | :--- |
| | **初始狀態 (V0):** `user { Ian, 21 }` |
| `Start` | `Start` |
| | `Select user Where age > 20 (A);`<br>/* 結果只有 Ian */ |
| `Insert user { Mark, 30 } (V1);`<br>`Commit;` | |
| | `Select user Where age > 20 (B);`<br>/* 結果只有 Ian */ |
| | `Commit;` |
| | **核心邏輯：**<br>因為 Select 只被允許讀取事務 B 開始時的版號，也就是只會讀取到『V0』的資料狀態。 |

### 2. 交易一開始就當前讀，所以next-key lock=>不會幻讀
| Transaction A | Transaction B |
| :--- | :--- |
| | **初始狀態：** `user { Mark, 2 }` |
| `Start` | `Start` |
| | `Select user Where age < 5 For update (A);`<br>→ **觸發鎖範圍 (-∞, 5)** |
| `Insert user { CC, 8 }`<br>**Ok** (8 不在鎖範圍內) | |
| `Insert user { AA, 4 }`<br>❌ **卡住！** (4 在鎖範圍內) | |
| `Insert user { BB, 3 }`<br>❌ **卡住！** (3 在鎖範圍內) | |
| `Commit` | |
| | `Select user Where age < 5 For update (B)` |
| | `Commit` |
| | **最終結果：**<br>(A) 查詢結果只有 Mark<br>(B) 查詢結果只有 Mark |
### 3. 幻讀(先用快照讀，後用隱性當前讀破壞版本，又用快照讀發現資料改變

| Transaction A | Transaction B |
| :--- | :--- |
| | **初始狀態 (V0):** `user { Ian, 21 }` |
| `Start` | `Start` |
| | `Select user Where age > 20 (A);`<br>/* 讀取 V0：只有 Ian */ |
| `Insert user { Mark, 30 } (V1);`<br>`Commit;` | |
| | `Select user Where age > 20 (B);`<br>/* 讀取 V0：只有 Ian */ |
| | `Update user set name = 'MarK' Where age = 30;`<br>/* **關鍵：** 成功更新了本來「看不見」的 V1 資料 */ |
| | `Select user Where age > 20 (C);`<br>/* 讀取 V1：出現了 Ian 與 Mark */ |
| | `Commit;` |

**查詢結果摘要：**
* **(A) select**：結果只有 Ian
* **(B) select**：結果只有 Ian
* **(C) select**：結果有 Ian, Mark



# **總結**

### 開啟交易後
```go
if 快照讀select的後面，有使用當前讀語句
    一開始select就必須用 select...For update
else
    才可用快照讀select
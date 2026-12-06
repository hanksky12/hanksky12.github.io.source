---
title: "MySQL和PostgreSQL交易快照比較"
date: 2026-04-12T04:23:51+08:00
tags: ["知識"]
categories: ["程式"]
series: ["Sql"]
draft: false
---
## 此篇討論Mysql和PostgreSQL的快照機制

# MVCC (Multi-Version Concurrency Control)
多版本併發控制，核心在於使用版本讓「讀」與「寫」不互相阻塞，但「寫」與「寫」之間仍然需要鎖 (ai fix)

## 快照定義
- **PostgreSQL**：**Snapshot Isolation (SI)**(真快照)
- **MySQL (InnoDB)**：在官方術語中叫**「快照讀」(Snapshot Read)**。 (假快照)


| **特性** | **MySQL (RR)** | **PostgreSQL (RR)** |
| --- | --- | --- |
| **快照建立時機** | 事務中**第一條**快照讀(普通`SELECT`)執行時建立；若用`START TRANSACTION WITH CONSISTENT SNAPSHOT`則開始時立即建立。 | 事務中**第一條非交易控制語句**(如第一條`SELECT`)執行時建立，不是`BEGIN`那一刻，與 MySQL 時機相近。 (ai fix) |
| **快照的穿透性** | **會被「寫入」穿透**。如果你`UPDATE`了一筆你原本看不見的行，那筆行會立刻出現在你的快照裡（幻讀破綻）。 | **絕對不被穿透**。不管你怎麼`UPDATE`，快照永遠不變。如果衝突，直接報錯（Serialization Error）。 |
| **術語對應** | **快照讀 (Snapshot Read)** | **快照隔離 (Snapshot Isolation)** |

**總結**
MySQL 的確有快照機制，只是比較「軟弱」。允許你在同一個事務中，透過`UPDATE`操作去「看見」別人新插入的資料，從而破壞快照的一致性。而 PostgreSQL 快照則像是「防彈玻璃」，一旦生成，外面的變動絕對進不來。
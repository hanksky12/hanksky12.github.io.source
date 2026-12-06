---
title: "縮減機器實戰：分散式圖片服務的記憶體優化心得"
date: 2026-12-06T10:00:00+08:00
tags: ["知識", "python", "記憶體", "uwsgi", "mongo", "memray"]
categories: ["程式"]
draft: false
---

此篇從個人工作筆記 with ai整理輸出

# 緣起
工作上自己的圖片相關專案，架構是爬蟲抓資料、製圖服務產圖、再上傳到各處，原本分散在兩台雲端機器上，
因為想嘗試省下一台機器成本，簡單說就是評估兩台能不能合併


# 前言
兩台機器上跑的服務：
- 機器A(管理)：後台、mongo、製圖server(uwsgi)、celery worker、flower監控
- 機器B(爬蟲)：爬蟲相關服務

目標，找出記憶體、CPU、IO的可能瓶頸，讓所有服務塞得進同一台機器


# 問題
## 先看監控
跟運維調了雲端機器的監控資料，CPU和IO都有週期性的尖峰，但真正卡住的是記憶體：

**兩台常駐用量 40% + 80% = 120% > 100%**，直接合併一定塞不下

## 再從內部追
用 `free -h` 看整體，再用 `ps` 依 RSS 排名，加上 `pidstat` 追蹤各服務幾天的表現，抓出吃記憶體的兇手：
1. mongo 佔了約 30%
2. 製圖server 平均 700~800MB，高峰到 1.7GB，而且用完不會降回來
3. 一些沒在用的監控程式、備用的worker


# 解決
## 1. 從設定端，先拿簡單的
- 砍掉沒在用的 flower 監控，釋放約 700MB
- mongo 的 WiredTiger cache 預設會吃掉大量記憶體，根據實際資料量把 `cacheSizeGB` 調到 0.5，RSS 從 2.6GB 降到 700MB 左右
- 爬蟲備用worker 從 3 個降到 1 個，釋放約 220MB

這些都是改設定就有效果，但真正麻煩的是製圖server

## 2. 製圖server：為什麼記憶體不會降?
一開始以為是 python 沒回收，主動呼叫 gc，結果完全沒用，後來才理解問題不在 python 這一層：

```
[Python GC] → [pymalloc 記憶體池] → [glibc malloc] → [OS 看到的 RSS]
```

- 製圖會用到 Matplotlib、Pillow、OpenCV、NumPy 這類底層是 C 的套件，會頻繁建立大量的矩陣、Pixel Buffer
- Python 物件被 GC 回收了，但記憶體會留在 pymalloc 和 glibc 的池子裡等待重複使用，加上記憶體碎片化，整頁湊不滿就無法還給 OS
- 部分 C 套件還有自己的全域快取，已經超出 python GC 的控制範圍

所以從 OS 的角度看，process 就是一直佔著這些記憶體

## 3. 用 memray 火焰圖，找出程式碼裡的記憶體大戶
知道底層會留住記憶體後，還是要回頭看自己的程式碼是不是用太多，這邊用 Bloomberg 開源的 [memray](https://github.com/bloomberg/memray)，
可以直接 attach 到正在跑的 uwsgi worker，錄一段時間後產生火焰圖：

```bash
pip install memray

# attach 到 worker 的 pid，錄 3 分鐘
memray attach <pid> --duration 180 -o uwsgi_mem.bin

# 產生火焰圖 html
memray flamegraph uwsgi_mem.bin -o memory_report.html

# 也可以看文字版統計(總配置量、峰值、配置最多的位置與模組)
memray stats uwsgi_mem.bin
```

memray 看的是程式「配置」了多少記憶體、在哪裡配置，跟 glibc 有沒有把記憶體還給 OS 無關，所以在 mac 本機或 docker 裡量測，結果都一樣

### 火焰圖看到什麼
- 峰值時最大的元兇，是處理廣告圖時「把圖片壓縮存到記憶體」這一段，一次就吃掉 680MB 左右
- 從頭到尾配置最多的，是 PIL 讀圖、檢查黑圖、scipy 濾波、resize 縮圖這幾個步驟

**優化前**：火焰圖由上往下是呼叫堆疊，越寬代表配置的記憶體越多，中間最寬的一大塊，就是廣告圖比對前先 `image.save(buffer, format='JPEG')` 壓縮存到記憶體，再 `copy` 一份圖片

![memray 火焰圖-優化前](/images/reduce_server_memory/memray_before.png)

**優化後**：壓縮存記憶體那一大塊消失了，廣告圖比對直接轉灰階、resize 後做 ssim，剩下的寬度分散在解壓縮圖片資料和比對本身，已經沒有特別突出的地方

![memray 火焰圖-優化後](/images/reduce_server_memory/memray_after.png)

### 根據火焰圖逐步修正
| 修正 | 峰值 (Peak memory usage) |
| --- | --- |
| 初始 | 904MB |
| 降低併發數 + 使用後主動關閉圖片資源 | 141MB |
| 拿掉廣告圖比對多做的一步 | 121MB |
| mongo 取出的圖片 raw data 用完主動刪除 | 118MB |

- **降低併發數**：CPU 密集型任務受 GIL 限制，一次開很多併發，記憶體先全部佔下來，實際上還是要一張一張處理，效果最明顯
- **廣告圖比對多一步**：當初 hotfix 為了趕上線，沿用「先壓縮成 jpg 再讀回來，轉灰階、調整形狀再比對」的流程，但真正有用的只有後半段，拿掉前半段後，這段從 83.3MB 降到 49.1MB
- 修到最後，火焰圖已經沒有特別突出的地方，再修效益就不大了

用可觀察的結果，才知道要優化哪一段，不用整份程式碼亂猜

## 4. 壓測找參數，一步一步試
建模擬正式的 linux docker 環境，固定每輪送 310 張圖做壓測，嘗試過程：

1. **uwsgi cheaper 動態伸縮**：流量低時縮掉worker，但縮的當下請求會忽然 time out，不可用
2. **調整 processes / threads 組合**：只能讓上升速度變慢，最後還是 2~3GB 不釋放
3. **替換記憶體分配器(jemalloc)**：峰值有下降，但還是超過 1GB
4. **降低同時間的併發數**：峰值一口氣縮掉很多，連帶減少停止後的留存。製圖是 CPU 密集型任務，又受 GIL 限制，高併發帶來的記憶體副作用遠大於速度的好處
5. **加上 reload 機制**：`reload-on-rss` + `max-requests`，worker 超過門檻就重啟，這才真正把記憶體控制住，加了之後換回原本的 glibc 也沒差了
6. **程式碼修正**：套用上一段 memray 找到的修正

### 結果
- 最大峰值：從初始值的 7.8 倍(318MB → 2.49GB)，降到 1.5 倍(265MB → 399MB)
- 請求過後的留存：從 400~800MB 不等，變成穩定在 400MB 內
- 長時間穩定測試：連續跑了約 1100 萬張圖，高峰 770MB，穩定在 500MB

## 5. 整體成果
| 項目 | 釋放記憶體 |
| --- | --- |
| 關閉 flower | 約 700MB |
| mongo 參數+程式調整 | 約 1.9GB |
| 爬蟲備用worker縮減 | 約 220MB |
| 製圖server 高峰 1.7GB → 600MB | 約 1.1GB |

**兩台常駐用量從 120% 降到 30% + 32% = 62%**，合併到一台有足夠的空間了

部署後觀察一週，mongo 穩定在 720MB，製圖server 穩定在 605MB


# 後記
1. **先量測，再優化**：機器層級靠監控和 pidstat 找出哪個服務吃記憶體，程式層級靠 memray 火焰圖找出哪段程式碼吃記憶體，比憑感覺改程式有效太多
2. **python 的記憶體問題不一定在 python**：用到底層 C 套件時，GC 幫不上忙，與其跟碎片化硬碰硬，不如接受它，用uwsgi固定 reload 讓 worker 定期重生，簡單又有效
3. **CPU 密集型任務不要盲目加併發**：在 python 裡，併發數加上去速度沒快多少，記憶體卻是倍數成長
4. **合併機器不是只看平均值**：兩台的 CPU、IO 尖峰如果同時發生，合併後就可能出事，所以合併前要確認尖峰是否重疊，並保留可以回退的方案
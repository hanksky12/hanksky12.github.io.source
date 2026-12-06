# 專案介紹（給 AI 閱讀）

## 概要
- 個人技術部落格「Sky Blog」，使用 **Hugo** 靜態網站產生器，主題為 `themes/NewBee`。
- 網址：https://hanksky12.github.io （GitHub Pages）
- 文章語言：繁體中文為主（`hasCJKLanguage = true`），內容以程式技術筆記與讀書心得為主。

## 兩個 Git 倉庫
| 目錄 | 遠端 | 用途 |
|---|---|---|
| 根目錄 `/` | `hanksky12/hanksky12.github.io.source` | 原始碼（設定、文章、靜態資源） |
| `public/` | `hanksky12/hanksky12.github.io` | Hugo 產出的網站，實際部署用 |

- `public/` 是獨立的 git 倉庫（雖列在 `.gitignore`，根目錄仍以 gitlink 方式追蹤它）。
- **不要手動編輯 `public/` 內的檔案**，它由 `hugo` 指令產生。

## 目錄結構
```
config.toml          # Hugo 網站設定（主題參數、taxonomies、評論 valine、aplayer 等）
content/
  about/_index.md    # 關於頁
  posts/             # 所有文章（Markdown）
archetypes/default.md# `hugo new` 的文章模板
layouts/shortcodes/  # 自訂 shortcode（booklist.html：列出 static/e_books 的書摘）
static/
  images/            # 網站與文章圖片
  e_books/           # 讀書劃線/書摘 HTML，由 booklist shortcode 連結
  web_img/           # 其他圖片
themes/NewBee/       # 主題（盡量不要改）
public/              # 產生的網站（獨立 repo，勿手改）
resources/           # Hugo 快取
```

## 文章撰寫慣例
- 檔名：`YYYY-MM-DD_主題.md` 或 `YYYY_MM_DD_主題.md`（兩種都存在，新文章建議用 `YYYY-MM-DD_`），主題可用英文或中文。
- Front matter 格式：
```yaml
---
title: "設計模式-工廠模式"
date: 2026-04-12T14:06:36+08:00
tags: ["知識", "資料庫"]
categories: ["程式"]        # 目前使用：程式、手札
series: ["設計模式"]         # 選填；系列文用
draft: false
---
```
- 常用 categories：`程式`（技術）、`手札`（心得/生活）。
- 既有 series：設計模式、Sql、Queue、Cors、Storage、PoEAA、DDD、計算機基礎、Computer Science、讀書心得。新增系列文時盡量沿用既有名稱。
- 時區使用 `+08:00`。
- 圖片放 `static/images/`，文章中以 `/images/xxx.png` 引用。
- 新增書摘：把 HTML 放到 `static/e_books/`，並在 `layouts/shortcodes/booklist.html` 的 `$books` 清單加上書名。

## 常用指令
```bash
hugo new posts/2026-01-01_Title.md   # 新增文章（預設 draft: true）
hugo server -D                        # 本機預覽（含草稿）
hugo                                  # 產生網站到 public/

# 部署
cd public && git add . && git commit -m "..." && git push

# 原始碼備份（根目錄）
git add . && git commit -m "..." && git push
```

## 給 AI 的注意事項
- 修改文章時保留原有的寫作語氣與繁體中文用字。
- 不要修改 `themes/`、`public/`、`resources/`，除非明確要求。
- `config.toml` 的 valine `appid`/`appkey` 是公開的前端 key（本來就會出現在網站 HTML），不需要當機密處理；但不要在任何檔案中加入 LeanCloud 的 Master Key。
- commit 訊息慣例為簡短中文，例如「新增2篇」、「修正文章時間和部分文字」。

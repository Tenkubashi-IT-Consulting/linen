+++
title = "用 Zola 架站的幾個眉角"
date = 2024-04-10
description = "從設定到部署，整理幾個讓 Zola 網站跑得更順的小技巧。"
[taxonomies]
tags = ["技術", "Zola"]
[extra]
category = "技術"
+++

用 Zola 快一年了，踩過幾個坑，也找到一些讓開發更順手的方式。整理在這裡備忘。

## 讓 SCSS 保持單一入口

`zola.toml` 設定 `compile_sass = true` 之後，Zola 會自動編譯 `sass/` 目錄底下的所有 `.scss` 檔。但建議只保留一個 `main.scss` 作為入口，其他的用 `@use` 或 `@forward` 引入，這樣比較好管理 cascade。

## 善用 taxonomy 省模板

很多人以為分類頁要另外寫模板。其實在 `zola.toml` 加一行：

```toml
[[taxonomies]]
name = "tags"
```

Zola 就會自動生成 `/tags/` 和 `/tags/某個標籤/` 兩層頁面，對應 `taxonomy_list.html` 和 `taxonomy_single.html` 兩個模板。一次設定，全部搞定。

## 搜尋索引的取捨

`build_search_index = true` 會產生一個 JSON 索引檔。如果文章多，這個檔案會很大。可以在 `[search]` 底下把 `include_content = false`，只索引標題和描述，大小立刻掉一半。

## Tera 的 `is defined` 很重要

Zola 不同頁面類型（頁面、章節、404）傳入模板的 context 不一樣。`current_url`、`current_path` 在 404 頁面裡是 undefined，直接存取會報錯。養成習慣用 `{% if foo is defined %}` 包起來。

## 部署前先跑 `zola check`

`zola check` 會檢查所有內部連結是否有效，避免部署後才發現有斷鏈。搭配 CI 用更保險。

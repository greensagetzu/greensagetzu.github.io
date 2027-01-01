# Sage 網站維護

## 發表一篇手記

1. 登入 greensagetzu，進入 [新增文章](https://github.com/greensagetzu/greensagetzu.github.io/new/main/_posts)。
2. 用發表日期和英文短名作為檔名，例如 `2027-01-05-slow-morning.md`。每篇的英文短名都要不同。
3. 貼上下方範本，修改標題、分類、圖片、摘要與內文。兩行三個短橫線都要保留。
4. 按 Commit changes，提交到 main。到 [Actions](https://github.com/greensagetzu/greensagetzu.github.io/actions) 確認部署結果。首頁顯示最新三篇，拾光手記列出全部文章。

```markdown
---
layout: post
title: "慢一點的早晨"
topic: 日常觀察
cover: sea.webp
summary: "一句讓讀者知道這篇文章在寫什麼的話。"
---
第一段。

第二段。

## 小標題

接下來的段落。
```

封面可選 paper.webp、sea.webp、leaves.webp、chair.webp 或 light.webp，也可以先把新照片上傳到儲存庫根目錄，再填檔名。

GitHub Pages 在提交時建置，不會定時檢查未來日期。請在發表當天提交。這是公開儲存庫，草稿與私人資料請留在別處。

## 開放聯繫

在 [編輯設定](https://github.com/greensagetzu/greensagetzu.github.io/edit/main/_config.yml) 把 email 的空引號內填上願意公開的信箱，提交後「與我同行」就會顯示可複製的信箱及寄信連結。點按會開啟訪客的郵件程式，網站不收集訊息。清空信箱會恢復準備中的說明。

## 修改頁面

首頁 index.html，關於 about.html，TAT 介紹 tat.html，陪伴方式及問答 work.html。樣式在 sage.css。若同時在 GitHub 和本機編輯，先執行 git pull --ff-only 取得最新版本。

本機預覽需要 Jekyll，在已安裝 Jekyll 的環境執行 jekyll serve，打開 http://localhost:4000/ 。請勿將 _site 目錄提交到 GitHub。

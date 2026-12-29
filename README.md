# azusakawa｜作品

個人作品彙整入口頁，收錄我所有的作品（網站、工具、應用程式），並連結至各作品的網站或原始碼。

🔗 **線上查看：<a href="https://azusakawa.github.io/" target="_blank" rel="noopener">https://azusakawa.github.io/</a>**

## 設計

- **極簡目錄／索引風**：純文字、強調 typography，作品是一條條橫列（名稱＋介紹＋連結），沒有圖片或卡片框線
- **淺／深色自動適應**：跟隨系統主題（`prefers-color-scheme`）
- **資料驅動**：作品清單定義在 `index.html` 的 `WORKS` 陣列，新增作品只需多加一項

## 新增作品

編輯 `index.html` 中的 `WORKS` 陣列，加入一項：

```js
{
  title: '作品名稱',
  desc: '一句話介紹。',
  url: 'https://example.com',
},
```

推送後 GitHub Pages 約 1 分鐘內自動更新。

## 部署

GitHub Pages（user site），推送至 `main` 分支後自動發布於根網域 <a href="https://azusakawa.github.io/" target="_blank" rel="noopener">https://azusakawa.github.io/</a>。
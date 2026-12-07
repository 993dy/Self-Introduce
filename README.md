# 錢冠宇｜個人介紹網頁

純 HTML + CSS，不需要建置工具，可直接部署到 GitHub Pages。

## 部署到 GitHub Pages

1. 在 GitHub 建立 repository。
   - 若命名為 `<你的帳號>.github.io`，網址會是 `https://<你的帳號>.github.io/`
   - 其他名稱則為 `https://<你的帳號>.github.io/<repo 名稱>/`
2. 推上檔案：
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/<repo>.git
   git push -u origin main
   ```
3. 到 repository 的 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main` / `(root)`，按 Save。
4. 約一分鐘後網站就會上線。

## 檔案

- `index.html`：頁面內容
- `style.css`：樣式（手機版會自動調整版面，也支援深色模式）
- `assets/avatar.jpg`：大頭照

`refrence/` 是 Cake 頁面的存檔，裡面有私人訊息與他人聯絡方式，已經寫進 `.gitignore`，不會被上傳。

## 想公開 Email 或 GitHub

在 `index.html` 的「聯絡我」區塊，取消註解並換成你的資料。

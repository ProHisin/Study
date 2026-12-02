# 期末暴衝 🔥 讀書進度網站

全部免費，大約 15 分鐘就能架好。網站放在 GitHub Pages，進度存在 repo 的 `data.json`，留言區用 giscus（GitHub Discussions）。

## 1. 建 repo、上傳檔案
1. 登入 GitHub → 右上角 **+** → **New repository**
2. 名稱例如 `study`，選 **Public**，按 Create
3. 點 **uploading an existing file**，把 `index.html`、`data.json`、`README.md` 拖進去 → Commit

## 2. 開啟網站
1. repo 的 **Settings → Pages**
2. Source 選 **Deploy from a branch**，Branch 選 `main`、`/ (root)` → Save
3. 等 1～2 分鐘，網址會是 `https://你的帳號.github.io/study/`

## 3. 改名字
在 GitHub 上點 `index.html` → 鉛筆圖示，把最上面 `CONFIG` 裡的 `name: '我'` 改成你的名字。

## 4. 開留言區（giscus）
1. repo 的 **Settings → General → Features**，勾選 **Discussions**
2. 安裝 giscus app：https://github.com/apps/giscus → Install → 只選這個 repo
3. 打開 https://giscus.app/zh-TW ，在「存放庫」填 `你的帳號/study`
4. 「Discussion 分類」選 **Announcements**（只有你和 giscus 能開新討論串，比較乾淨）
5. 頁面下方會產生一段 `<script>`，把裡面的四個值複製到 `index.html` 的 `CONFIG.giscus`：
   ```js
   giscus: {
     repo: '你的帳號/study',        // data-repo
     repoId: 'R_kgDO....',          // data-repo-id
     category: 'Announcements',     // data-category
     categoryId: 'DIC_kwDO....',    // data-category-id
   },
   ```

> 留言的人需要用 GitHub 帳號登入（免費，註冊一分鐘）。

## 5. 讓自己能在網站上更新進度
1. GitHub 右上角頭像 → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
2. Expiration 選到考完試之後
3. Repository access：**Only select repositories** → 選 `study`
4. Permissions → Repository permissions → **Contents：Read and write**
5. 產生後複製 token（`github_pat_...` 開頭）
6. 打開你的網站，拉到最底按 **我是本人**，貼上 token

登入後點任何一冊就能改狀態、寫備註；每次更新都會自動記到「過去紀錄」和熱力圖裡。底部黑色列的「考試日期」可以設定倒數。手機和電腦各登入一次就好。

**安全提醒**：token 只存在你自己的瀏覽器，不會出現在網站上。只給這個 repo 的 Contents 權限，就算外流也只能改這個 repo。不要在公用電腦登入。

## 狀態說明
| 狀態 | 算進一讀進度 |
|---|---|
| 未開始 | 0 |
| 讀到一半 | 0.5 冊 |
| 一讀完 / 二讀完 / 三讀完 | 1 冊 |

要加減科目或冊數，直接編輯 `data.json` 裡的 `subjects`。

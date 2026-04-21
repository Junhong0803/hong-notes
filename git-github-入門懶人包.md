---
title: Git / GitHub 入門懶人包（給內容創作者）
source: Claude Code 迷你課 1-2（lifehacker-tw/claude-code-mini-course）
saved_at: 2026-04-21
tags: [git, github, claude-code, 環境設定, 入門]
---

# Git / GitHub 入門懶人包

> **一句話核心**：不用學 Git 指令，懂「做完就推上去」的備份觀念，剩下用中文跟 Claude Code 講就好。

---

## 1. 心智模型

| 名詞 | 想成… |
| :--- | :--- |
| **GitHub** | 雲端版 Google Drive，專門放程式碼 / 文件 |
| **Repo（Repository）** | 一個專案資料夾 |
| **Git** | 幫你記錄每次改動的「版本管理工具」 |
| **Commit** | 存檔點（每次改完封箱 + 寫備忘錄） |
| **Push** | 把本機的存檔點上傳到 GitHub |
| **Pull** | 把 GitHub 最新版本拉到本機 |
| **Clone** | 把別人的 repo 整包複製到自己電腦 |

---

## 2. 五句中文指令就夠用

跟 Claude Code 直接講中文，AI 會幫你翻成 Git 指令：

| 你想做的事 | 跟 AI 說 | 背後做的 |
| :--- | :--- | :--- |
| 備份到雲端 | 「幫我推上 GitHub」 | `git add` → `git commit` → `git push` |
| 拉最新版下來 | 「同步一下 / 拉下來」 | `git pull` |
| 看最近改了什麼 | 「剛剛改了什麼？」 | `git status` / `git log` |
| 改壞了想退回 | 「退回去上一版」 | `git revert` / `git reset` |
| 下載別人專案 | 「幫我下載這個 repo」 | `git clone` |

---

## 3. Add → Commit → Push 的搬家比喻

1. **Add**：把要搬的東西放進紙箱
2. **Commit**：紙箱封箱 + 貼便利貼寫內容（commit message）
3. **Push**：搬運工把紙箱載去雲端倉庫

> 做完一段工作就推一次，等於定期備份 + 有版本可以回溯。

---

## 4. 首次設定流程（一次就好）

### Step 1：註冊 GitHub
1. 打開 [github.com](https://github.com) → 點 **Sign up**
2. 用 Email 註冊（不建議用 Google SSO，以後換 Google 帳號會麻煩）
3. 設定帳號名稱 → 拼圖驗證 → 信箱收驗證碼
4. 登入成功看到首頁 = 完成

### Step 2：讓 Claude Code 認識你的 GitHub
跟 Claude Code 說其中一句：
- 「幫我設定 Git，我的 GitHub 帳號是 `<你的帳號>`」
- 或：「我的 GitHub Profile 是 `https://github.com/<你的帳號>`，幫我串起來」

跟著 AI 引導按 **Authorize** 完成授權，之後不用再設。

---

## 5. 安全：這幾種檔案**永遠不要**推上 GitHub

跟 Claude Code 說：「這幾個檔案不要上傳 / 幫我加進 `.gitignore`」

- `.env`（API Key、密碼、金鑰）
- 個人筆記 / 私密草稿
- 測試資料、客戶資料
- 大型影片、原始素材
- 任何含帳密 / Token 的設定檔

> **為什麼重要**：GitHub 預設是公開的，API Key 被爬蟲抓到幾分鐘內就會被盜刷。

---

## 6. 日常習慣（只有一條）

**做完一個段落就跟 AI 說「推上 GitHub」。**

好處：
- 電腦壞了不怕
- 改壞了隨時能退回
- 換電腦只要 clone 下來就繼續做

---

## 7. 想進一步學 Git 原理（選讀）

| 類型 | 連結 |
| :--- | :--- |
| 影片 | [PAPAYA 電腦教室：Git 教學](https://www.youtube.com/watch?v=FKXRiAiQFiY) |
| 課程 | [六角學院 Git 免費課](https://w3c.hexschool.com/git/cfdbd310) |
| 電子書 | [為你自己學 Git](https://gitbook.tw) |

---

## 8. FAQ 快查

- **Q：我不是工程師，需要學這個嗎？**
  A：只需要學「觀念 + 五句中文指令」。剩下交給 AI。

- **Q：GitHub 上的東西別人看得到嗎？**
  A：repo 可選 Public / Private。私人專案選 Private。

- **Q：Claude 幫我生的程式碼，會不會把我的密碼一起推上去？**
  A：會，如果你沒設 `.gitignore`。第一次設專案時就跟 AI 說「幫我把 `.env` 加進 `.gitignore`」。

---

## 相關

- 原始出處：Claude Code 迷你課 1-2（lifehacker-tw/claude-code-mini-course）
- 下一步若要用：可改寫成社群貼文（`100_Todo/drafts/social-posts/`）或長文（`100_Todo/drafts/articles/`）

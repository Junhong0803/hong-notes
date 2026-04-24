# 從 Google 商家評論到 WordPress 上線 — 自動化筆記

> **適合誰看**：用 WordPress 寫部落格、有 Google 商家評論、想用 AI 把「整理客戶評論 → 上線到自己網站」這條 pipeline 走通的內容創作者 / 業務 / 老闆。
>
> **前情提要**：我有 40+ 則 Google 商家五星評論，原本只能一則一則手動翻、手動複製、手動排版。後來用 AI 跑通了「**抓評論 → 排版成 HTML → 直接推到 WordPress**」的完整自動化，整個過程 1 小時內完成。這篇把核心方法記下來，下次別人也能照做。

---

## 整條 pipeline 長這樣

```
Google 商家評論
    ↓ （透過 Trustindex widget id）
抓回 40 則評論的乾淨 HTML
    ↓ （Python 解析、分類、匿名化）
一份排版好的 HTML 片段
    ↓ （透過 WordPress REST API）
直接更新 dreamhomes.com.tw 上的頁面
```

只要 widget id 跟一組 30 秒就能產的 WordPress Application Password，全部都能自動化。

---

## Part 1 — 用 Trustindex widget id 抓 Google 商家評論

### 為什麼不直接用 Google Maps 連結？

我一開始想直接從 Google Maps 商家頁抓評論。結果發現：

- **curl 抓回來的 HTML 沒有評論文字**（Google 用 JS 渲染，靜態 HTML 是空的）
- **Google Places API 限制只能拿最新 5 則**
- **第三方爬蟲（SerpAPI / Outscraper）要錢或要註冊**

但如果你跟我一樣，網站上裝過 [Trustindex](https://www.trustindex.io/) 外掛來顯示評論，這條路最快。

### Trustindex widget URL 的規則

Trustindex 在你網站上嵌入評論時，shortcode 長這樣：

```
[trustindex data-widget-id=YOUR_WIDGET_ID]
```

那串 `YOUR_WIDGET_ID` 是**唯一可以反向找到所有評論內容的鑰匙**。網址規則：

```
https://cdn.trustindex.io/widgets/{id 前 2 個字}/{完整 id}/content.html
```

舉例：如果 widget id 是 `a3ed17b45a0f9407d4966ea4dbb`，URL 就是：

```
https://cdn.trustindex.io/widgets/a3/a3ed17b45a0f9407d4966ea4dbb/content.html
```

直接 curl / fetch 這個網址，會得到一份 100KB 上下的 HTML，**所有評論都在裡面**。

### 怎麼破解出這個規則的

抓 Trustindex 的 loader.js 看裡面的拼接邏輯：

```bash
curl "https://cdn.trustindex.io/loader.js?YOUR_WIDGET_ID"
```

裡面會看到一段：

```js
getWidgetUrl(t) {
  return this.getCDNUrl() + "widgets/" + t.substring(0,2) + "/" + t + "/"
}
```

就是這條公式。`t` 是 widget id，前 2 字當資料夾名，完整 id 當第二層。後面接 `content.html` 就拿到評論。

### 解析每則評論的結構

content.html 裡每則評論是一個 `<div class="ti-review-item">`，重要欄位：

| HTML | 內容 |
|---|---|
| `data-rating="5.0"` | 星等 |
| `data-time="1746664693"` | Unix 時間戳 |
| `.ti-name` | 評論者名稱 |
| `.ti-date` | 顯示日期 |
| `.ti-review-content` | 評論內文 |

用 Python + BeautifulSoup 解：

```python
from bs4 import BeautifulSoup
import urllib.request, json

WIDGET_ID = "your_widget_id"
url = f"https://cdn.trustindex.io/widgets/{WIDGET_ID[:2]}/{WIDGET_ID}/content.html"

html = urllib.request.urlopen(url).read().decode("utf-8")
soup = BeautifulSoup(html, "html.parser")

reviews = []
for item in soup.select(".ti-review-item"):
    reviews.append({
        "rating": float(item.get("data-rating", 0)),
        "ts": int(item.get("data-time", 0)),
        "name": item.select_one(".ti-name").get_text(strip=True),
        "date": item.select_one(".ti-date").get_text(strip=True),
        "text": item.select_one(".ti-review-content").get_text("\n", strip=True),
    })

print(f"抓到 {len(reviews)} 則評論")
```

之後想做什麼分析都行：
- 篩五星
- 統計關鍵詞頻率（客戶最常用「專業」「耐心」「安心」哪些字？）
- 按情境分類（買方 / 賣方 / 諮詢沒成交的客戶 / 跨區⋯）
- 抽代表金句

---

## Part 2 — 用 WordPress REST API 自動更新頁面

抓完評論、整理成想要的 HTML 之後，下一步是**自動推到 WordPress**，不要再手動複製貼上。

### 前置作業：產一組 Application Password

WordPress 4.7+ 內建這個功能。它**不是你的登入密碼**，是一組專門給 API 用、可隨時撤銷的隨機字串，比直接用主密碼安全很多。

步驟：

1. 登入 `https://你的網站/wp-admin/profile.php`
2. 滑到最底「**應用程式密碼** / Application Passwords」
3. 名稱填一個（例如 `auto-upload`）
4. 按「新增」
5. 畫面會跳出**只顯示一次**的字串，像 `abcd efgh ijkl mnop qrst uvwx`
6. 記下來（用完就忘掉，下次再產新的）

⚠️ **重要**：用完一定回去同個畫面把它「撤銷」。這就跟用完拋棄式 token 一樣的概念。

### 找到要更新的頁面 ID

每個 WordPress 頁面有個獨立 ID。先用公開 API 查（不用認證）：

```bash
curl "https://你的網站/wp-json/wp/v2/pages?slug=YOUR_PAGE_SLUG"
```

回傳的 JSON 有 `id` 欄位，記下來。

### 用 REST API 更新頁面內容

```python
import urllib.request, json, base64

USER = "your-email@example.com"  # 你的 WP 帳號（通常就是 email）
PW = "abcd efgh ijkl mnop qrst uvwx"  # Application Password
PAGE_ID = 1234  # 上一步查到的 ID

with open("你的內容.html") as f:
    html = f.read()

URL = f"https://你的網站/wp-json/wp/v2/pages/{PAGE_ID}"
payload = json.dumps({"content": html}).encode("utf-8")
auth = base64.b64encode(f"{USER}:{PW}".encode()).decode()

req = urllib.request.Request(URL, data=payload, method="POST")
req.add_header("Content-Type", "application/json")
req.add_header("Authorization", f"Basic {auth}")

with urllib.request.urlopen(req) as resp:
    result = json.loads(resp.read().decode())

print(f"更新成功！link: {result['link']}")
```

執行後重新整理你的頁面，內容就更新了。整個過程不用打開 WordPress 後台。

---

## Part 3 — 踩過的坑（別人不用再踩）

### 坑 1：WordPress 把 `<script>` 吞進 `<p>`

**症狀**：HTML 片段裡有 `<script>` 標籤，推上去後底部 DOM 結構整個崩掉。

**原因**：WordPress 的 `wpautop` 過濾器會把 script 前後的空白當成段落，自動用 `<p>` 包住。連帶把鄰近的 `</section>` 也吃掉。

**解法**：把所有 `<script>` 移到整個 HTML 片段**最底部**（在所有 section / wrapper 之外），獨立成行，前後不留空白。

```html
<div class="my-content">
  ...所有內容...
</div>
<script src="..."></script>
```

不要這樣寫：

```html
<section>
  <div>...</div>

  <script src="..."></script>  ← 這個空白行會害死你
</section>
```

### 坑 2：CSS 樣式怕影響到網站其他頁面

**做法**：把所有 CSS selector 加同一個命名空間前綴。

例如所有 selector 都改成 `.my-page-wrapper xxx`：

```css
.my-page-wrapper .review-card { ... }
.my-page-wrapper .cta { ... }
.my-page-wrapper * { box-sizing: border-box; }
```

HTML 最外層用這個 class 包起來：

```html
<div class="my-page-wrapper">
  ...
</div>
```

這樣 CSS 只會影響這個 wrapper 內的元素，不會跑去汙染 header / footer / 其他頁面。

### 坑 3：WP 帳號 username 通常是 email，不是 nickname

REST API 認證的 username 要用**註冊時的 email**，不是後台顯示的暱稱。如果不確定，試這個：

```bash
curl -u "你的email@example.com:你的app_password" \
  "https://你的網站/wp-json/wp/v2/users/me"
```

回 200 就對了，回 401 就換另一個試。

### 坑 4：Python f-string 寫 CSS 會炸

如果你用 Python f-string 包整段 HTML（含 `<style>`），CSS 裡如果有 `content: """;` 之類連續 3 個雙引號，會被 Python 當成 docstring 結束。

**解法**：CSS 裡的字串一律用單引號 `content: '...';`，或用 unicode escape `content: '\\201C';`。

---

## 總結 — 為什麼這值得學

如果你跟我一樣是內容創作者 / 個人品牌經營者：

- **Google 評論**是你最強的社會證明，但分散在 Google 上面難整理
- **WordPress 是你的主戰場**，但每次手動改頁面很煩
- **AI + 這兩條 pipeline = 你可以把客戶聲音變成你網站上的活內容**

這篇筆記提到的方法，可以延伸到：

- 每月自動同步最新 Google 評論到你的「客戶見證」頁
- 把長文部落格抓下來重排版成 IG 圖卡頁
- 把 FB 貼文集合成「文集」頁面，自動上 WordPress
- 任何「內容在 A 平台，要搬到 B 平台」的需求

---

## 安全提醒

- **Application Password 用完就撤銷**（同個 profile 畫面有撤銷按鈕）
- **不要把 password 寫進 commit 到 git 的程式碼**，用環境變數或臨時用完丟掉
- **Trustindex widget id 是公開可見的**（任何人 view source 都看得到），所以反向抓 content.html **不算駭客行為**——但抓下來的客戶評論文字本來就是公開內容
- 寫到網站上的客戶評論，**姓名建議匿名化**（取姓 + 先生 / 小姐，或保留客戶自選的暱稱）

---

*這份筆記基於 2026-04-23 完成的一次實作整理。如果你照做有遇到別的坑，歡迎開 issue 補充。*

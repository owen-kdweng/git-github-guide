# SSH vs HTTPS

## 這篇你會學到什麼

* Git 連接遠端倉庫的兩種方式
* SSH 與 HTTPS 的差別
* 各自優缺點與使用情境
* 如何選擇適合你的方式
* SSH 基本設定流程

---

## 一句話理解

* **HTTPS：用帳號密碼（或 Token）連 GitHub**
* **SSH：用金鑰（Key）連 GitHub**

---

## 什麼是 HTTPS？

HTTPS 是透過網址來連接遠端倉庫，例如：

```bash
git clone https://github.com/username/repo.git
```

### 特點

* 不需要額外設定（最簡單）
* 使用帳號 + Token 驗證
* 每次操作可能需要登入

👉 適合：

* 初學者
* 臨時使用
* 公用電腦

---

## 什麼是 SSH？

SSH 是透過「金鑰對（Key Pair）」來驗證身份，例如：

```bash
git clone git@github.com:username/repo.git
```

### 特點

* 使用公鑰 / 私鑰認證
* 不需要每次輸入密碼
* 一次設定，長期使用

👉 適合：

* 長期開發者
* 經常 push / pull 的人
* 個人電腦環境

---

## SSH vs HTTPS 比較

| 項目      | HTTPS    | SSH      |
| ------- | -------- | -------- |
| 安裝難度    | ⭐ 很簡單    | ⭐⭐ 需要設定  |
| 安全性     | 高（Token） | 高（Key）   |
| 使用方便性   | 每次需驗證    | 一次設定後免登入 |
| 適合對象    | 新手       | 長期使用者    |
| 是否需額外設定 | ❌        | ✅        |

---

## 你應該選哪個？

### 如果你是新手

👉 建議先用 HTTPS

原因：

* 不需要理解金鑰
* 設定最少
* 不容易出錯

---

### 如果你已經熟悉 Git

👉 建議改用 SSH

原因：

* 不用一直輸入帳密
* 更方便自動化操作
* 開發體驗更好

---

## HTTPS 現在的驗證方式（重要）

⚠️ GitHub 已經**不支援密碼登入**

現在必須使用：

* Personal Access Token（PAT）

👉 在 GitHub 上產生 Token 來當密碼使用

---

## SSH 設定流程（推薦）

以下是基本流程：

---

### 1. 產生 SSH Key

```bash
ssh-keygen -t ed25519 -C "your@email.com"
```

一路按 Enter 即可。

---

### 2. 啟動 SSH agent

```bash
eval "$(ssh-agent -s)"
```

---

### 3. 加入私鑰

```bash
ssh-add ~/.ssh/id_ed25519
```

---

### 4. 複製公鑰

```bash
cat ~/.ssh/id_ed25519.pub
```

---

### 5. 加到 GitHub

1. 前往 GitHub Settings
2. 找到 SSH and GPG keys
3. 點擊「New SSH key」
4. 貼上剛剛複製的內容

---

### 6. 測試連線

```bash
ssh -T git@github.com
```

如果看到：

```text
Hi username! You've successfully authenticated...
```

👉 表示成功 🎉

---

## 如何查看目前使用的是哪種方式？

```bash
git remote -v
```

### 如果看到：

```bash
https://github.com/username/repo.git
```

👉 使用 HTTPS

---

```bash
git@github.com:username/repo.git
```

👉 使用 SSH

---

## 如何從 HTTPS 改成 SSH？

```bash
git remote set-url origin git@github.com:username/repo.git
```

---

## 常見問題

### ❌ Permission denied (publickey)

👉 原因：

* SSH key 沒加到 GitHub
* 或 ssh-agent 沒啟動

---

### ❌ 每次 push 都要輸入帳密

👉 原因：

* 使用 HTTPS

👉 解法：

* 改用 SSH
* 或設定 credential helper

---

### ❌ SSH 無法連線

👉 可能原因：

* 防火牆阻擋
* 網路限制（公司或學校）

👉 解法：

* 改用 HTTPS

---

## 小結

* HTTPS：簡單、適合新手
* SSH：方便、適合長期使用
* 兩者本質一樣，只是「驗證方式不同」

👉 記住：

**HTTPS 用密碼（Token），SSH 用金鑰（Key）**

---

## 建議學習順序

1. 先用 HTTPS 熟悉 Git 操作
2. 再切換到 SSH 提升效率

---

## 下一步

建議接著學：

* `first-project-upload.md`
* `connect-to-github.md`
* `add-commit.md`

---

# git push vs git pull

## 這篇你會學到什麼

* `git push` 與 `git pull` 的差別
* 本機與遠端倉庫如何同步
* 基本操作流程
* 常見錯誤與解法

---

## 一句話理解

* **git push：把本機的 commit 上傳到遠端**
* **git pull：把遠端的更新下載到本機**

---

## Git 同步的概念

當你使用 GitHub 時，其實會有兩份專案：

1. 本機（Local Repository）
2. 遠端（Remote Repository）

Git 的核心操作就是讓這兩邊保持同步。

---

## 什麼是 git push？

`git push` 用來把**本機的 commit 傳到遠端倉庫**

```bash
git push
```

常見完整寫法：

```bash
git push origin main
```

---

### 什麼時候用？

👉 當你完成修改並 commit 後：

* 想備份到 GitHub
* 想讓其他人看到你的變更
* 想發 Pull Request

---

### 基本流程

```bash
git add .
git commit -m "feat: add login feature"
git push origin main
```

---

## 什麼是 git pull？

`git pull` 用來把**遠端最新版本抓回本機並合併**

```bash
git pull
```

完整寫法：

```bash
git pull origin main
```

---

### 什麼時候用？

👉 在以下情況：

* 開始工作前（確保是最新版本）
* 別人有更新程式碼
* push 之前（避免衝突）

---

### pull 做了什麼？

`git pull` 其實等於：

```bash
git fetch
git merge
```

👉 也就是：

1. 下載遠端更新
2. 合併到你的分支

---

## push vs pull 比較

| 項目       | git push  | git pull |
| -------- | --------- | -------- |
| 方向       | 本機 → 遠端   | 遠端 → 本機  |
| 作用       | 上傳 commit | 下載並合併    |
| 是否改變遠端   | ✅ 會       | ❌ 不會     |
| 是否可能產生衝突 | ❌         | ✅        |

---

## 最常見的工作流程

```bash
# 1. 先更新最新版本
git pull origin main

# 2. 修改檔案
# ...

# 3. 提交變更
git add .
git commit -m "feat: update UI"

# 4. 上傳到遠端
git push origin main
```

---

## 第一次 push（重要）

如果是第一次 push，通常需要：

```bash
git push -u origin main
```

👉 `-u` 的作用：

* 設定預設 upstream
* 之後可以直接用 `git push`

---

## 如何查看遠端設定？

```bash
git remote -v
```

你會看到：

```bash
origin  https://github.com/username/repo.git (fetch)
origin  https://github.com/username/repo.git (push)
```

---

## 常見錯誤

---

### ❌ push 被拒絕（rejected）

```text
failed to push some refs
```

👉 原因：
遠端有新版本，你的本機落後

👉 解法：

```bash
git pull origin main
git push origin main
```

---

### ❌ pull 發生衝突（merge conflict）

👉 原因：

* 你和別人改了同一段程式碼

👉 解法：

1. 手動修改衝突檔案
2. 再 commit

---

### ❌ 沒有設定 upstream

```text
fatal: no upstream branch
```

👉 解法：

```bash
git push -u origin main
```

---

### ❌ 每次 push 都要輸入帳密

👉 原因：
使用 HTTPS

👉 解法：

* 使用 Token
* 或改用 SSH（推薦）

---

## 推薦習慣

### 習慣 1：開始工作前先 pull

```bash
git pull
```

👉 避免衝突

---

### 習慣 2：push 前先確認狀態

```bash
git status
```

👉 確保沒有漏 commit

---

### 習慣 3：小步提交

不要一次 push 很多不相關修改。

---

## 補充：fetch vs pull

### git fetch

```bash
git fetch
```

👉 只下載，不合併

---

### git pull

```bash
git pull
```

👉 下載 + 合併

---

👉 初學者可以先用 `pull`，之後再學 `fetch`

---

## 小結

* `git push`：把本機 commit 上傳
* `git pull`：把遠端更新拉下來
* push 前建議先 pull
* pull 可能會產生衝突

👉 記住：

**push 是上傳，pull 是下載**

---

## 常用指令整理

```bash
# 上傳
git push origin main

# 第一次上傳
git push -u origin main

# 下載並合併
git pull origin main

# 查看遠端
git remote -v
```

---

## 下一步

建議接著學：

* `branch-checkout-switch.md`
* `merge.md`
* `pull-request.md`

---

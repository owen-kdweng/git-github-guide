# Git vs GitHub

## 這篇你會學到什麼

* Git 是什麼
* GitHub 是什麼
* Git 與 GitHub 的差別
* 什麼情境該用哪一個
* 初學者最常見的誤解

---

## 一句話理解

* **Git：版本控制工具（在你電腦上運作）**
* **GitHub：託管 Git 專案的平台（在網路上）**

---

## 什麼是 Git？

**Git 是一個分散式版本控制系統（Version Control System, VCS）**

簡單講，它可以讓你：

* 記錄每一次程式碼變更
* 回到過去任一版本
* 建立不同分支同時開發
* 合併不同版本的程式碼

### 常見用途

* 記錄專案歷史
* 嘗試新功能（branch）
* 回復錯誤版本（rollback）
* 多人協作（搭配 GitHub）

### 常見指令

```bash
git init
git add .
git commit -m "initial commit"
git status
git log
```

---

## 什麼是 GitHub？

**GitHub 是一個基於 Git 的雲端平台**

它提供：

* 儲存你的 Git 專案（repository）
* 團隊協作工具（Pull Request、Issue）
* 專案管理（Projects、Milestones）
* 自動化（GitHub Actions）
* 網站部署（GitHub Pages）

👉 簡單理解：
**GitHub = Git + 雲端 + 協作工具**

---

## Git vs GitHub 差異整理

| 項目      | Git     | GitHub       |
| ------- | ------- | ------------ |
| 類型      | 工具      | 平台           |
| 是否需要網路  | ❌ 不需要   | ✅ 需要         |
| 安裝位置    | 本機      | 雲端           |
| 功能      | 版本控制    | 專案託管 + 協作    |
| 核心用途    | 管理程式碼版本 | 分享與合作        |
| 是否能單獨使用 | ✅ 可以    | ❌ 不行（需要 Git） |

---

## 它們怎麼一起運作？

典型流程如下：

```bash
# 1. 在本機建立 Git 專案
git init

# 2. 加入檔案並提交
git add .
git commit -m "first commit"

# 3. 連接到 GitHub
git remote add origin https://github.com/yourname/repo.git

# 4. 推送到 GitHub
git push -u origin main
```

### 流程概念

1. 在本機用 Git 管理版本
2. 把版本推送到 GitHub
3. 在 GitHub 上與他人協作
4. 再拉回本機繼續開發

---

## 常見情境對應

### 情境 1：只在本機寫程式

👉 用 Git 就夠了
（不需要 GitHub）

---

### 情境 2：要備份或分享程式碼

👉 使用 Git + GitHub

---

### 情境 3：多人協作開發

👉 Git（版本控制） + GitHub（協作平台）

---

### 情境 4：想建立作品集

👉 GitHub 非常重要（公開 repo）

---

## 初學者常見誤解

### ❌ 誤解 1：Git = GitHub

👉 錯
Git 是工具，GitHub 是平台

---

### ❌ 誤解 2：一定要用 GitHub 才能用 Git

👉 錯
Git 完全可以單獨使用（本機）

---

### ❌ 誤解 3：沒有網路就不能用 Git

👉 錯
Git 是離線可用的

---

### ❌ 誤解 4：GitHub 是唯一選擇

👉 錯
還有其他平台，例如：

* GitLab
* Bitbucket

---

## 補充：GitHub 以外的選擇

雖然 GitHub 很流行，但還有其他 Git 平台：

* GitLab
* Bitbucket

它們功能類似，也支援 Git。

---

## 小結

* Git：負責「版本控制」
* GitHub：負責「儲存與協作」
* 兩者常一起使用，但本質不同

👉 記住這句話就夠：

**Git 管版本，GitHub 管團隊**

---

## 下一步建議

建議接著學：

1. 安裝 Git
2. 設定 username / email
3. 第一次 commit
4. 上傳到 GitHub

👉 下一篇：

* `install-git.md`
* `first-push.md`

---

# git init vs git clone

## 這篇你會學到什麼

* `git init` 與 `git clone` 的差別
* 什麼情境該用哪一個
* 基本操作流程
* 常見錯誤與注意事項

---

## 一句話理解

* **git init：把「資料夾」變成 Git 專案**
* **git clone：把「別人的專案」下載到本機**

---

## 什麼是 git init？

`git init` 用來**初始化一個新的 Git 倉庫**

```bash
git init
```

執行後會：

* 建立 `.git` 隱藏資料夾
* 開始追蹤版本
* 讓這個資料夾變成 Git 專案

---

### 使用情境

👉 當你「從 0 開始一個專案」時使用

例如：

* 新開發一個網站
* 寫新的程式專案
* 建立自己的筆記 repo

---

### 基本流程

```bash
# 建立資料夾
mkdir my-project
cd my-project

# 初始化 Git
git init

# 加入檔案
git add .

# 第一次提交
git commit -m "initial commit"
```

---

## 什麼是 git clone？

`git clone` 用來**複製遠端 Git 倉庫到本機**

```bash
git clone <repository-url>
```

例如：

```bash
git clone https://github.com/username/repo.git
```

---

### 使用情境

👉 當你要「取得已存在的專案」時使用

例如：

* 下載別人的開源專案
* 加入團隊專案
* 在另一台電腦同步專案

---

### clone 後會發生什麼？

執行 `git clone` 會自動：

* 下載所有程式碼
* 建立 `.git` 資料夾
* 設定遠端（origin）
* 取得 commit 歷史
* 切換到預設分支（通常是 main）

---

### 基本流程

```bash
# 複製專案
git clone https://github.com/username/repo.git

# 進入資料夾
cd repo

# 查看狀態
git status
```

---

## init vs clone 比較

| 項目            | git init | git clone |
| ------------- | -------- | --------- |
| 用途            | 建立新專案    | 下載現有專案    |
| 是否需要遠端        | ❌ 不需要    | ✅ 需要      |
| 是否包含歷史紀錄      | ❌ 沒有     | ✅ 有       |
| 是否自動設定 remote | ❌        | ✅         |
| 使用時機          | 從 0 開始   | 接手或下載     |

---

## 它們的關係

👉 可以這樣理解：

* `git init` = 自己開一個新專案
* `git clone` = 拿別人的專案來用

---

## 常見錯誤

---

### ❌ 在已經 clone 的專案裡再執行 git init

👉 會造成：

* `.git` 被覆蓋或混亂
* repository 壞掉

👉 解法：

* **不要這樣做**
* clone 下來就已經是 Git 專案了

---

### ❌ 忘記進入資料夾

```bash
git clone repo.git
git status  # ❌ 在錯誤目錄
```

👉 解法：

```bash
cd repo
```

---

### ❌ init 後忘記設定 remote

`git init` 不會自動連 GitHub

👉 必須手動設定：

```bash
git remote add origin https://github.com/username/repo.git
```

---

## 補充：init + GitHub 的完整流程

如果你是自己建立專案並上傳到 GitHub：

```bash
git init
git add .
git commit -m "first commit"

git remote add origin https://github.com/username/repo.git
git push -u origin main
```

---

## 小結

* `git init`：建立新專案
* `git clone`：下載現有專案
* clone 會自動幫你做好所有設定

👉 記住：

**init 是開始，clone 是加入**

---

## 下一步

建議接著學：

* `add-commit.md`
* `push-pull.md`
* `branch-checkout-switch.md`

---

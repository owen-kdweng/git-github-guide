# git status vs git log

## 這篇你會學到什麼

* `git status` 與 `git log` 的用途
* 如何查看目前檔案狀態
* 如何查看 commit 歷史
* 常用進階參數
* 實際使用情境

---

## 一句話理解

* **git status：看現在發生什麼**
* **git log：看過去發生什麼**

---

## 什麼是 git status？

`git status` 用來查看目前工作目錄的狀態。

```bash
git status
```

---

### 它會告訴你什麼？

* 哪些檔案被修改了
* 哪些檔案已加入暫存區（staged）
* 哪些檔案還沒加入暫存區
* 是否有未追蹤檔案（untracked）
* 當前所在分支

---

### 範例輸出

```text
On branch main

Changes to be committed:
  modified:   app.js

Changes not staged for commit:
  modified:   style.css

Untracked files:
  README.md
```

---

### 狀態說明

| 狀態        | 說明         |
| --------- | ---------- |
| staged    | 已加入暫存區     |
| modified  | 已修改但未 add  |
| untracked | 尚未被 Git 追蹤 |

---

### 常見用途

👉 幾乎每次操作前都會用：

```bash
git status
```

---

## 什麼是 git log？

`git log` 用來查看 commit 歷史。

```bash
git log
```

---

### 範例輸出

```text
commit a1b2c3d
Author: Your Name
Date:   2026-01-01

    feat: add login feature
```

---

### 它會顯示：

* commit ID（雜湊值）
* 作者
* 日期
* commit message

---

## 常用參數（非常重要）

---

### 簡潔顯示

```bash
git log --oneline
```

👉 輸出：

```text
a1b2c3d feat: add login feature
b2c3d4e fix: correct bug
```

---

### 圖形化顯示分支

```bash
git log --oneline --graph
```

👉 顯示 branch / merge 結構

---

### 顯示所有分支

```bash
git log --oneline --all --graph
```

---

### 查看最近幾筆 commit

```bash
git log -n 5
```

---

### 查看某個檔案的歷史

```bash
git log app.js
```

---

## status vs log 比較

| 項目          | git status | git log |
| ----------- | ---------- | ------- |
| 作用          | 查看目前狀態     | 查看歷史紀錄  |
| 時間點         | 現在         | 過去      |
| 是否顯示 commit | ❌          | ✅       |
| 使用頻率        | 非常高        | 高       |

---

## 實際操作流程

```bash
# 查看目前狀態
git status

# 查看歷史
git log --oneline
```

---

## 實用搭配技巧

---

### 技巧 1：提交前一定看 status

```bash
git status
```

👉 確保：

* 沒有漏 add
* 沒有多餘檔案

---

### 技巧 2：用 log 快速找版本

```bash
git log --oneline
```

👉 搭配：

* `git checkout`
* `git reset`
* `git revert`

---

### 技巧 3：用 graph 看分支

```bash
git log --oneline --graph --all
```

👉 非常適合理解：

* merge
* branch
* rebase

---

## 常見錯誤

---

### ❌ 沒看 status 就 commit

👉 結果：

* 漏掉檔案
* 或加錯檔案

👉 解法：

```bash
git status
```

---

### ❌ git log 太長看不懂

👉 解法：

```bash
git log --oneline
```

---

### ❌ 找不到某次修改

👉 解法：

```bash
git log <filename>
```

---

## 補充：進階用法

---

### 顯示差異（commit 內容）

```bash
git log -p
```

👉 可以看到每次 commit 改了什麼

---

### 搜尋 commit

```bash
git log --grep="login"
```

👉 找特定關鍵字

---

### 顯示作者

```bash
git log --author="your name"
```

---

## 推薦習慣

### 習慣 1：每天都用 status

```bash
git status
```

---

### 習慣 2：用 oneline 看 log

```bash
git log --oneline
```

---

### 習慣 3：學會用 graph

```bash
git log --oneline --graph --all
```

---

## 小結

* `git status`：看現在狀態
* `git log`：看歷史紀錄
* status 是每天必用工具
* log 是理解專案歷史的關鍵

👉 記住：

**status 看現在，log 看過去**

---

## 常用指令整理

```bash
# 查看狀態
git status

# 查看歷史（完整）
git log

# 簡潔模式
git log --oneline

# 圖形模式
git log --oneline --graph --all

# 查看某檔案歷史
git log app.js
```

---

## 下一步

建議接著學：

* `branch-checkout-switch.md`
* `merge.md`
* `reset-revert.md`

---

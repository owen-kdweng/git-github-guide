# git add vs git commit

## 這篇你會學到什麼

* `git add` 與 `git commit` 的差別
* Git 工作流程中的暫存區是什麼
* 常見操作方式
* 實際範例
* 常見錯誤與注意事項

---

## 一句話理解

* **git add：把變更放進暫存區**
* **git commit：把暫存區的內容正式存成一個版本**

---

## 先理解 Git 的基本流程

在 Git 裡，檔案的變更通常會經過這幾個階段：

1. 你修改了檔案
2. 用 `git add` 把變更加入暫存區（staging area）
3. 用 `git commit` 把暫存區內容提交到版本歷史

可以把它想成：

* 工作區（Working Directory）= 你正在改的檔案
* 暫存區（Staging Area）= 準備要提交的內容
* 倉庫歷史（Repository History）= 已經正式保存的版本

---

## 什麼是 git add？

`git add` 用來把檔案變更加入暫存區。

```bash
git add <file>
```

例如：

```bash
git add index.html
```

這代表你把 `index.html` 的目前變更加入這次準備提交的內容。

---

### 常見用法

#### 加入單一檔案

```bash
git add app.js
```

#### 加入多個檔案

```bash
git add app.js style.css
```

#### 加入目前資料夾所有變更

```bash
git add .
```

#### 加入所有已追蹤與未追蹤的變更

```bash
git add -A
```

---

## 什麼是 git commit？

`git commit` 用來把**暫存區中的內容**正式記錄成一個版本。

```bash
git commit -m "your message"
```

例如：

```bash
git commit -m "feat: add login form"
```

這樣 Git 就會建立一筆新的提交紀錄（commit）。

---

### commit message 是什麼？

commit message 是你對這次變更的簡短說明。

好的 commit message 應該讓人一看就知道：

* 你改了什麼
* 這次提交的目的
* 是否屬於新功能、修正或文件更新

---

## add 與 commit 的差別

| 項目       | git add    | git commit |
| -------- | ---------- | ---------- |
| 作用       | 把變更放進暫存區   | 把暫存區內容存成版本 |
| 是否寫入歷史紀錄 | ❌ 不會       | ✅ 會        |
| 是否需要訊息   | ❌ 不需要      | ✅ 需要       |
| 常見用途     | 挑選這次要提交的內容 | 正式建立一筆提交   |

---

## 最常見的操作流程

```bash
# 查看目前狀態
git status

# 把變更加入暫存區
git add .

# 提交
git commit -m "docs: update README"
```

---

## 實際範例 1：新增一個檔案

假設你新增了一個 `README.md`

```bash
git status
```

你可能會看到：

```text
Untracked files:
  README.md
```

把它加入暫存區：

```bash
git add README.md
```

再提交：

```bash
git commit -m "docs: add README file"
```

---

## 實際範例 2：修改多個檔案，但只想提交其中一個

假設你改了：

* `app.js`
* `style.css`

但你這次只想先提交 `app.js`

```bash
git add app.js
git commit -m "feat: update app logic"
```

這樣 `style.css` 不會被一起提交。

👉 這就是暫存區的價值：
你可以精準控制這次提交要包含哪些變更。

---

## 實際範例 3：快速提交所有已追蹤檔案

如果你修改的是已經被 Git 追蹤的檔案，也可以用：

```bash
git commit -am "fix: correct button style"
```

這等於：

```bash
git add <tracked-files>
git commit -m "fix: correct button style"
```

但要注意：

* `-a` **不會自動加入新檔案**
* 新建立的檔案仍然要先用 `git add`

---

## 為什麼不能只 commit，不 add？

因為 `git commit` 提交的是**暫存區內容**，不是你工作區裡所有變更。

如果你只修改檔案但沒有先 `git add`，那麼：

```bash
git commit -m "update file"
```

很可能會出現：

```text
no changes added to commit
```

---

## 如何查看哪些內容已加入暫存區？

### 查看狀態

```bash
git status
```

你會看到：

* 哪些檔案已 staged
* 哪些檔案尚未 staged

### 查看暫存區差異

```bash
git diff --staged
```

這可以幫你確認這次 commit 到底會包含哪些內容。

---

## 常見錯誤

### ❌ 改了檔案卻忘記 git add

結果：

* `git commit` 沒有包含最新修改

解法：

```bash
git add .
git commit -m "your message"
```

---

### ❌ 直接用 git add . 把不該提交的檔案也加進去

例如：

* 暫存測試檔
* 密碼檔
* build 結果
* `.env`

解法：

* 提交前先看 `git status`
* 使用 `.gitignore`
* 只 add 指定檔案，不要每次都 `git add .`

---

### ❌ commit message 太模糊

不好的例子：

```bash
git commit -m "update"
git commit -m "fix"
git commit -m "change file"
```

這種訊息幾乎看不出你做了什麼。

更好的寫法：

```bash
git commit -m "docs: add installation guide"
git commit -m "fix: resolve navbar alignment issue"
git commit -m "feat: add user profile page"
```

---

## 建議的 commit message 類型

你可以先用這種簡單規則：

* `feat:` 新功能
* `fix:` 修正問題
* `docs:` 文件更新
* `style:` 格式調整
* `refactor:` 重構
* `test:` 測試相關
* `chore:` 雜項維護

例如：

```bash
git commit -m "feat: add login page"
git commit -m "fix: correct API route path"
git commit -m "docs: update git tutorial"
```

---

## 補充：一次只做一件事的 commit 比較好

好的 commit 應該盡量：

* 範圍清楚
* 主題單一
* 容易閱讀歷史
* 容易回退

不建議把很多不相關修改塞進同一次 commit。

---

## 推薦操作習慣

### 習慣 1：提交前先看狀態

```bash
git status
```

### 習慣 2：提交前看差異

```bash
git diff
git diff --staged
```

### 習慣 3：讓每次 commit 都有明確目的

不要把很多雜亂修改混在一起。

---

## 小結

* `git add` 是把變更放進暫存區
* `git commit` 是把暫存區內容正式記錄成版本
* `add` 不會產生歷史紀錄，`commit` 才會
* 提交前最好先看 `git status`

👉 記住這句話：

**add 是準備，commit 是存檔**

---

## 常用指令整理

```bash
# 查看狀態
git status

# 加入單一檔案
git add app.js

# 加入目前資料夾變更
git add .

# 查看暫存區差異
git diff --staged

# 提交
git commit -m "feat: add new feature"

# 快速提交已追蹤檔案
git commit -am "fix: update existing files"
```

---

## 下一步

建議接著學：

* `push-pull.md`
* `log-status.md`
* `branch-checkout-switch.md`

---

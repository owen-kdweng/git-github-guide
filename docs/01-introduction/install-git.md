# Install Git

## 這篇你會學到什麼

* 如何在不同作業系統安裝 Git
* 如何確認 Git 是否安裝成功
* 安裝後的基本設定（username / email）
* 常見安裝問題與解法

---

## 什麼是 Git？

**Git 是一個版本控制工具**，可以幫你：

* 記錄程式碼變更
* 回復歷史版本
* 管理分支開發
* 與他人協作

👉 在開始使用 GitHub 之前，你必須先安裝 Git。

---

## 安裝 Git（依作業系統）

---

### macOS

#### 方法 1：使用 Homebrew（推薦）

```bash
brew install git
```

#### 方法 2：使用 Xcode Command Line Tools

```bash
xcode-select --install
```

安裝完成後，系統會自動包含 Git。

---

### Windows

1. 前往官方網站下載：
   👉 https://git-scm.com/download/win

2. 執行安裝程式（.exe）

3. 安裝時建議設定：

* Editor：選擇 VS Code（如果有安裝）
* PATH：選擇「Git from the command line」
* 其他選項保持預設即可

---

### Linux（Ubuntu / Debian）

```bash
sudo apt update
sudo apt install git
```

---

### Linux（Fedora）

```bash
sudo dnf install git
```

---

## 確認是否安裝成功

安裝完成後，打開 Terminal / Command Prompt，輸入：

```bash
git --version
```

如果看到類似：

```bash
git version 2.xx.x
```

👉 代表安裝成功 ✅

---

## 基本設定（第一次一定要做）

Git 需要知道「你是誰」，才能記錄 commit。

### 設定使用者名稱

```bash
git config --global user.name "你的名字"
```

### 設定 Email

```bash
git config --global user.email "your@email.com"
```

👉 這個 Email 建議使用你的 GitHub 帳號 Email

---

## 確認設定是否成功

```bash
git config --list
```

你會看到：

```text
user.name=你的名字
user.email=your@email.com
```

---

## 補充：設定預設分支名稱（建議）

現在多數專案使用 `main` 作為預設分支：

```bash
git config --global init.defaultBranch main
```

---

## 補充：設定預設編輯器（推薦 VS Code）

如果你有安裝 Visual Studio Code：

```bash
git config --global core.editor "code --wait"
```

---

## 常見問題

### ❌ 指令找不到（git: command not found）

👉 原因：

* Git 沒有安裝
* 或 PATH 沒設定

👉 解法：

* 重新安裝 Git
* 確認安裝時有加入 PATH

---

### ❌ Windows 無法使用 git

👉 建議使用：

* Git Bash（安裝 Git 時會附帶）
* 或 PowerShell

---

### ❌ 權限問題（Permission denied）

👉 可能原因：

* Linux / macOS 沒有 sudo 權限
* 或安裝過程中權限不足

---

### ❌ Email 設錯怎麼辦？

可以重新設定：

```bash
git config --global user.email "new@email.com"
```

---

## 小結

* Git 是使用 GitHub 前的必要工具
* 安裝後一定要設定：

  * user.name
  * user.email
* 用 `git --version` 確認安裝成功

---

## 下一步

接下來建議學：

1. 建立第一個 Git 專案
2. 做第一次 commit
3. 上傳到 GitHub

👉 下一篇：

* `first-project-upload.md`
* `add-commit.md`

---

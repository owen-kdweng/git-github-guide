# Git & Github Guide
一個整理 Git 和 GitHub 常用操作指令、概念筆記與實戰教學的中文倉庫。

## 適合誰
- Git 新手
- 想整理 GitHub 操作筆記的人
- 想快速查 Git 指令的人
- 想學團隊協作流程的人

## 學習路線
1. Git 與 GitHub 基本概念
2. 安裝與環境設定
3. 基礎提交流程
4. 分支與合併
5. Pull Request 與協作
6. 錯誤修復與回退
7. Release / Pages / Actions

## 目錄
- [入門區](./docs/01-introduction/)
- [基礎操作](./docs/02-basic/)
- [分支協作](./docs/03-branch/)
- [救援排錯](./docs/04-recovery/)
- [進階功能](./docs/05-advanced/)
- [實戰情境](./docs/06-scenarios/)
- [速查表](./cheatsheets/git-cheatsheet.md)

## 推薦先看
- Git 與 GitHub 的差別
- 第一次上傳專案到 GitHub
- branch / merge 基礎
- reset vs revert

## 倉庫結構
```
git-github-guide/
├─ README.md
├─ LICENSE
├─ CONTRIBUTING.md
├─ docs/
│  ├─ 01-introduction/
│  │  ├─ git-vs-github.md
│  │  ├─ install-git.md
│  │  └─ ssh-vs-https.md
│  ├─ 02-basic/
│  │  ├─ markdown.md
│  │  ├─ init-clone.md
│  │  ├─ add-commit.md
│  │  ├─ push-pull.md
│  │  └─ log-status.md
│  ├─ 03-branch/
│  │  ├─ branch-checkout-switch.md
│  │  ├─ merge.md
│  │  ├─ rebase.md
│  │  └─ pull-request.md
│  ├─ 04-recovery/
│  │  ├─ reset.md
│  │  ├─ revert.md
│  │  ├─ stash.md
│  │  ├─ reflog.md
│  │  └─ conflict.md
│  ├─ 05-advanced/
│  │  ├─ tag-release.md
│  │  ├─ github-actions.md
│  │  ├─ github-pages.md
│  │  └─ github-cli.md
│  └─ 06-scenarios/
│     ├─ first-project-upload.md
│     ├─ team-collaboration.md
│     ├─ rollback-mistake.md
│     └─ publish-pages.md
├─ assets/
│  ├─ images/
│  └─ diagrams/
├─ cheatsheets/
│  ├─ git-cheatsheet.md
│  ├─ github-cheatsheet.md
│  └─ troubleshooting-cheatsheet.md
└─ examples/
   ├─ sample-commit-messages.md
   ├─ sample-pr-template.md
   └─ sample-workflows.md
```


## Test
```mermaid
graph TD
  A[git-github-guide] --> B[docs]
  B --> C[introduction]
  B --> D[basics]
  B --> E[branching]
```

```mermaid
sequenceDiagram
    participant 小美
    participant 小明    
    小美->>小華: Hi, 小華早呀！
    loop 腦中不斷思考
        小華->>小華: 輕聲唸到「怎麼辦」
    end
    Note right of 小華: 下定決心 <br/>就這麼回吧!
    小華-->>小美: 早呀！你今天看起來心情不錯噢！
    小華->>小明: 小明，今天怎麼這麼早？
    小明-->>小華: 你猜？
```

```mermaid
gantt
dateFormat  YYYY-MM-DD
title 專題製作時程表
excludes weekdays 2014-01-10

section A分項
已完成項目   :done,    des1, 2014-01-06,2014-01-08
工作中項目   :active,  des2, 2014-01-09, 3d
未完成項目一 :         des3, after des2, 5d
未完成項目二 :         des4, after des3, 5d
```

```mermaid
classDiagram
分類01 <|-- AveryLongClass : Cool
分類03 *-- 分類04
分類05 o-- 分類06
分類07 .. 分類08
分類09 --> C2 : Where am i?
分類09 --* C3
分類09 --|> 分類07
分類07 : equals()
分類07 : Object[] elementData
分類01 : size()
分類01 : int chimp
分類01 : int gorilla
分類08 <--> C2: Cool label
```



```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE-ITEM : contains
    CUSTOMER }|..|{ DELIVERY-ADDRESS : uses
```

```mermaid
journey
    title 我的工作行程
    section 上班
      泡茶: 3: Me
      準備: 2: Me
      開會: 1: Me, Jack
    section 回家
      搭車: 4: Me
      吃飯: 5: Me
```
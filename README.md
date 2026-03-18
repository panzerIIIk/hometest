### Markdown





### 檢視版本
- git version

### 註冊全域
- git config --global user.name your-name
- git config --global user.email a00927555643@gmail.com

### 初始化倉庫
- git init(會產生.git)

### 控管狀態
- U ---> Untrack(未追蹤)
- A ---> Added (已加入)
- D ---> Deleted (已刪除)
- M ---> Modified (修改)
### 加入控管
- git add 1.txt
- git add .(加入所有變動，包含加入控管，須小心使用)
### 檢視狀態
- git status

### 恢復刪除
- git restore 1.txt

### VSCODE
- ctrl+shift+p
- 更改終端機
- default terminal => cmd.exe

### 加入不控管的項目
- 新增gitignore

### 檢視暫存區狀態
- git ls-files -s

### 恢復上一動
- git checkout filename
- git checkout .

### 加入倉庫
- git commit -m "專案初始化完成"
- git commit --amend (跟最新的COMMIT合併)

### 檢視倉庫
- git log
- git log --oneline (只顯示一行)
###  分支的概念
- master(主分支)
- git branch(查詢有多少分支)

### 切換commit
- git checkout commit-sha前五碼（每個都不一樣請先log查看）
 - 觀察當時程式碼
- git checkout master

### 新增分支
- git branch test
### 切換分支
- git checkout test
### 合併分支
- git checkout master
- git merge test

### 刪除分支
- git branch -D test

### 申請github

### 綁定到雲端倉庫
- git remote add origin https://github.com/panzerIIIk/git-demo.git

### 檢視雲端網址
- git remote -v

### 推送到雲端
- git push
- git push -u origin master(第一次)
- git push -f
    - force 強制
### 從雲端拉取
- git pull
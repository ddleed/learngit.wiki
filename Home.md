Welcome to the learngit wiki
# 这是一个git学习笔记
* 目录
* [配置](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [创建版本库](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [版本回退](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [撤销修改](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [删除文件](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [远程仓库](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [分支管理](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [工作区更改暂存](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [团队合作](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [直线log rebase](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [标签管理](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [多仓库同步](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [自定义git](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [忽略列表](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [仓库配置文件](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [用户配置文件](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)
* [git服务器](https://github.com/ddleed/learngit/wiki/Home/_edit#%E9%85%8D%E7%BD%AE)

---
## 配置
* $ git config --global user.name "Your Name"
* $ git config --global user.email "email@example.com"
---
## 创建版本库
* $ mkdir learngit
* $ cd learngit
* $ git init
* $ touch readme.md
* $ vim readme.md
*    Git is a version control system.
*    Git is free software.
* $ git status
* $ git add readme.md
* $ git status
* $ git commit -m "add readme.md"
* $ git status
---
## 版本回退
* $ git diff readme.txt
* $ git log
* $ git log --pretty=oneline
* $ git reset --hard HEAD^(HEAD指向当前版本,回退到上一个版本HEAD^( 码云HEAD~),回退到上上一个版本HEAD~2)
* $ git reset --hard {commit id}(前5-6位就行,git会自动查找完整id)
* $ git reflog(查看命令记录,其中包含commit id,用于版本回退)
---
## 撤销修改
* $ vim readme.md(添加修改内容保存)
* if 
1. $ git add readme.txt
2. $ git reset HEAD readme.txt(把暂存区的修改撤销掉（unstage），重新放回工作区)
3. $ git checkout -- readme.txt(丢弃 工作区 的修改)
* else
1. $ git checkout -- readme.txt(丢弃 工作区 的修改)
---
## 删除文件
* $ vim test.txt
* $ git add test.txt
* $ git commit -m "add test.txt"
* $ rm test.txt
* $ git status
* if
1. $ git rm test.txt
2. $ git commit -m "remove test.txt"
* else
1. $ git checkout -- test.txt(用版本库里的版本替换工作区的版本，无论工作区是修改还是删除，都可以“一键还原”)
---
## 远程仓库
* $ ssh-keygen -t rsa -C "youremail@example.com"
* $ git remote add github git@github.com:ddleed/gitstudy.git(github远程仓库名, 默认origin)
* $ git push -u github master(master本地仓库分支名, u表示将远程仓库master与本地仓库master绑定,以后可以git push 直接推送)
---
## 分支管理
* $ git checkout -b dev(-b创建并切换分支, dev一般表示开发分支)
* $ git branch dev(创建分支dev)
* $ git checkout master(切换分支)
* $ git branch(查看所有分支)
* $ git merge dev(合并dev分支)
* $ git branch -d dev(删除dev分支)
* $ git log --graph(查看分支合并图)
* $ git merge --no-ff -m "merge with no-ff" dev
* $ git branch -D dev(强行删除)
---
## 工作区更改暂存
* $ git stash
* $ git stash list
* $ git stash apply
* $ git stash pop
* $ git stash apply stash@{0}
---
## 团队合作
* $ git remote -v
* $ git push github dev
* $ git pull
* $ git branch --set-upstream-to=github/dev dev 或 git branch --set-upstream-to <branch-name> origin/<branch-name>
* $ git pull
* $ git checkout -b branch-name origin/branch-name
---
## 直线log rebase
* $ git rebase
* $ git log --graph --pretty=oneline --abbrev-commit
* $ git push github master
* $ git log --graph --pretty=oneline --abbrev-commit
---
## 标签管理
* $ git tag v1.0
* $ git tag
* $ git log --pretty=oneline --abbrev-commit
* $ git tag v0.9 {commit id}
* $ git show v0.9
* $ git tag -a v0.1 -m "version 0.1 released" {commit id}
* $ git tag -d v0.1
* $ git push github v1.0
* $ git push github --tags
* $ git tag -d v0.9
* $ git push github:refs/tags/v0.9
---
## 多仓库同步
* $ git remote -v
* $ git remote rm github
* $ git remote add github git@github.com:ddleed/gitstudy.git
* $ git remote add gitee  git@gitee.com:ddleed/gitstudy.git
* $ git remote -v
* $ git push github maste
* $ git push gitee master
---
## 自定义git
* $ git config --global color.ui true
* $ git config --global alias.st status
* $ git config --global alias.co checkout
* $ git config --global alias.ci commit
* $ git config --global alias.br branch
* $ git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
---
## 忽略列表
* $ vim .gitignore
* > # Windows:
* > Thumbs.db
* > ehthumbs.db
* > Desktop.ini

* > # Python:
* > *.py[cod]
* > *.so
* > *.egg
* > *.egg-info
* > dist
* > build

* > # My configurations:
* > db.ini
* > deploy_key_rsa
---
## 仓库配置文件
* $ cat .git/config 
* > [core]
* >     repositoryformatversion = 0
* >     filemode = true
* >     bare = false
* >     logallrefupdates = true
* >     ignorecase = true
* >     precomposeunicode = true
* > [remote "origin"]
* >     url = git@github.com:ddleed/gitstudy.git
* >     fetch = +refs/heads/*:refs/remotes/origin/*
* > [branch "master"]
* >     remote = origin
* >     merge = refs/heads/master
* > [alias]
* >     last = log -1
---
## 用户配置文件
* $ cd ~
* $ cat .gitconfig
* > [alias]
* >     co = checkout
* >     ci = commit
* >     br = branch
* >     st = status
* > [user]
* >     name = Your Name
* >     email = your@email.com
---
## git服务器
* $ sudo apt install git
* $ sudo adduser git
* $ vim /home/git/.ssh/authorized_keys
* $ mkdir sample.git
* $ sudo git init --bare sample.git
* $ sudo chown -R git:git sample.git
* $ su
* # chmod u+w /etc/sudoers
* # vi /etc/sudoers
* 找到这行 root ALL=(ALL) ALL,在他下面添加xxx ALL=(ALL) ALL (这里的xxx是你的用户名)
* > root            ALL=(ALL)                ALL
* > git            ALL=(ALL)                ALL
* # chmod u-w /etc/sudoers
* $ git clone git@serverip:/home/git/sample.git
Welcome to the learngit wiki

这是一个git学习笔记
* $ git config --global user.name "Your Name"
* $ git config --global user.email "email@example.com"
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
* $ git diff readme.txt
* $ git log
* $ git log --pretty=oneline
* $ git reset --hard HEAD^(HEAD指向当前版本,回退到上一个版本HEAD^( 码云HEAD~),回退到上上一个版本HEAD~2)
* $ git reset --hard {commit id}(前5-6位就行,git会自动查找完整id)
* $ git reflog(查看命令记录,其中包含commit id,用于版本回退)

* $ vim readme.md(添加修改内容保存)
* if 
1. *   $ git add readme.txt
2. *   $ git reset HEAD readme.txt(把暂存区的修改撤销掉（unstage），重新放回工作区)
3. *   $ git checkout -- readme.txt(丢弃 工作区 的修改)
* else
1. *   $ git checkout -- readme.txt(丢弃 工作区 的修改)



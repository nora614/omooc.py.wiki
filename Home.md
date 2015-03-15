# How-To-Use-Github-101


## 给大家的建议
- 请先自己看一遍甚至多遍[try git](https://try.github.io/levels/1/challenges/18)
- 请在看try git的时候自己尝试写笔记，只单单看一遍实在是用处小
- 在笔记代码的时候，不要直接复制粘贴，不要看着网页抄，自己打字一边

## 正文

### get init

Our terminal prompt below is currently in a **directory(
A folder used for storing multiple files.)** we decided to name "octobox". To **initialize(初始化)** a Git **repository(库)** 

*这个指令就是在我们指定的库中建立一个新的文件夹，并且这个新文件夹没有名字*

### get status

Tip:
It's healthy to run git status often. Sometimes things change and you don't notice it.

*用于检查现在的运行状态，我看到在try git里面这个指令运行了很多次*

>"#"是把这一行代码注释掉的意思，仅仅是显示内容而没有实际的功能


### git add 

几个需要知道的，和文件状态有关的词汇：

- staged:Files are ready to be committed.

- unstaged:Files with changes that have not been prepared to be commited.

- untracked:Files aren't tracked by Git yet. This usually indicates a newly created file.

- deleted:File has been deleted and is waiting to be removed from Git.

*当你创建了一个新文件的时候，git不能自动识别出来这是自己人，以为是外人，这条指令就是告诉git这是自己人，他有什么变化你都要记住（To tell Git to start tracking changes made to octocat.txt, we first need to add it to the staging area by using git add.）*

**这条指令要加文件的后缀名**

### git commit -m
和这条指令有关的词汇：
 
- Staging Area: A place where we can group files together before we "commit" them to Git.
- Commit：A "commit" is a snapshot of our repository. This way if we ever need to look back at the changes we've made (or if someone else does), we will see a nice timeline of all changes.**就是一个简要回顾我们都改了些什么**

**这个指令就是帮助你创建一个“commit”**

### git add 
*把文件弄成staged的状态（前面一条的前提）*
- Wildcards：We need quotes so that Git will receive the wildcard before our shell(Shell俗称壳（用来区别于核），是指“提供使用者使用界面”的软件（命令解析器）) can interfere with it. Without quotes our shell will only execute the wildcard search within the current directory. Git will receive the list of files the shell found instead of the wildcard and it will not be able to add the files inside of the octofamily directory.

**同样的，使用这个指令需要加文件的后缀名和单引号，例如'.txt'**

### git log 
*回顾一下到现在为止我们都做了哪些改变*

这一条和git commit -m可能会搞混。

### git remote add
**这条指令就是告诉你怎么把repo push到git上**

- git remote: Git doesn't care what you name your remotes, but it's typical to name your main one **origin**.（一定要把状态设置成这个，表示是本地）
It's also a good idea for your main repository to be on a remote server like GitHub in case your machine is lost at sea during a transatlantic boat cruise or crushed by three monkey statues during an earthquake.（写教程的也是略幽默）

*有一点没有搞懂的是在给出的例子里面为什么add后面有origin*

### git push

*这一条是把本地做的改变推到origin（Origin是远程, master是本地. clone是把远程的文件夹下载到本地.）上面去*
git push -u origin master

###  git pull
*检查所有人在你的repo里面做过的改变，并且可以撤销这些改变（后半句pull down the change可能没有理解透彻）*

###  git diff 
*看和之前有什么不同*
如果想要看最近的，就直接在后面加“HEAD”

###  git reset

*把一个文件unstaged，这一步的文件要加上所在地址*

### git checkout -- <target>

*把这个repo的状态改为你的目标状态（在做出改变之前的状态），回到那最初的过去……*
### git branch 

*创建一个新的分支*

### git checkout <branch>
*从一个branch切换到另外一个branch*

### git rm 
*在一个分支里，删除掉里面不想要的东西*

另外：如果想要删除掉整个文件夹：
git rm -r folder_of_cats

### git merge

*把刚刚在另外一个branch做出的改动和现在所在的分支合并。
可能会出现conflict*

### git branch -d <branch name>
*删除分支*

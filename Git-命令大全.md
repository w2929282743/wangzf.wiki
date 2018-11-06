# 六、git使用
1.git操作指令详解：https://backlog.com/git-tutorial/cn/stepup/stepup1_3.html

2(a).Linux下必须知道的git命令：https://mp.weixin.qq.com/s/k4tU8snvssyKJ2WkvkFrZA

2(b).Linux命令：https://wangchujiang.com/linux-command/c/git.html

3.git grep 搜索常用的命令方法：
http://gitbook.liuhui998.com/4_8.html （中文）

https://git-scm.com/docs/git-grep  （英文官网）

* 1.git diff origin/master HEAD --name-only（显示本地和origin/master分支的diff文件名）
* 2.git diff origin/master HEAD（显示本地与远端master的代码的具体代码的不同）
* 3.git cherry -v （查看本地已经commit，但未push的版本）可以获得版本号，然后使用下一个命令具体查看不同的地方
* 4.git show xxxxx_version_id
* 5.git pull orgin master(将远端的master代码合并到本地该目录下的分支)
* 6.git stash(暂时舍弃（存储起来）本地未commit的修改) ,可以通过git stash list来查看舍弃。git stash apply --index（可以恢复）
*    具体见：[https://git-scm.com/book/zh/v1/Git-%E5%B7%A5%E5%85%B7-%E5%82%A8%E8%97%8F%EF%BC%88Stashing%EF%BC%89](https://git-scm.com/book/zh/v1/Git-%E5%B7%A5%E5%85%B7-%E5%82%A8%E8%97%8F%EF%BC%88Stashing%EF%BC%89)
* 6-.注意git checkout xxx是真的舍弃本地修改，无法恢复。
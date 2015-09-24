Pull reqest 方式可以有效解决多人协作时的冲突以及 review 工作。

假设你想向目标 git 仓库 eayun/A 的 master 分支申请提交一个 commit，请遵循下面的流程：

以下步骤只需做一次

* 创建一个自己的 github 帐号 foo
* fork 目标 git 仓库 eayun/A 至自己的仓库 foo/A
* git clone 自己的仓库 foo/A 至本地
* 添加一个远端 url，该 url 为 eayun/A 的仓库地址：

  ```
  git remote add upstream https://github.com/eayun/A.git
  ```

  此时如果你执行 git remote show，应该看到类似如下的输出：

  ```
  [user@localhost A]$ git remote show
  upstream
  origin
  ```

  其中，upstream 代表目标 git 仓库 eayun/A 的地址，origin 代表自己所 fork 的仓库 foo/A 的地址

  此时查看你的本地的分支，可以看到类似下面的输出：

  ```
  [user@localhost A]$ git branch
  master
  ```

  其中 master 分支对应 foo/A 仓库的 master 分支，之后你的代码改动就都在 master 分支上（也可以在其它分支上改动，这里先讨论只在 master 分支上进行改动）。

以下步骤每做一次 commit 执行一遍

1. 在修改代码之前，更新本地的仓库至最新状态，因为更新了状态之后再提交可以提前避免很多冲突，否则自己好不容易改完代码后发现有冲突了，然后再去解决冲突，是很头疼的：

   1. 切换至 master 分支，并将 master 分支与自己的仓库 foo/A 同步：

      ```
      git checkout master
      git fetch origin -v
      git rebase origin/master
      ```

   2. 将本地 master 分支与目标仓库 eayun/A 同步：

      ```
      git fetch upstream -v
      git rebase upstream/master
      ```

   3. 如果这个时候发现本地的 master 分支领先自己仓库的 master 分支，说明 eayun/A 仓库有了新的 commit，所以需要做一次 push 操作，以将自己的仓库 foo/A 与目标仓库 eayun/A 同步：

      ```
      git push origin master
      ```

2. 此时，在 master 分支上修改你的代码，并做一个 commit
3. 将 commit push 到自己的仓库：

  ```
  git push origin master
  ```

4. 接下来可以去 github web 页面上做一个 pull request 了

以上都是基于直接在本地的 master 分支下进行修改，这样有局限性，比如在同一个时间，你修改了多个 commit 怎么办？ 解决办法是，可以通过本地临时创建一个分支，如 test1，并将该分支与 master 同步后，基于该分支修改并提交 commit，修改完成后切换到 master 分支，然后cherry-pick 你在 test1 上的 commit（此过程可能会有冲突，因为你 cherry-pick 时的 master 分支状态与你最后一次将 test1 与master 分支同步时 master 分支的状态很有可能不一样了，出现这种情况很正常，因为多线程工作的时候肯定会有冲突，而且你必须要在某个地方来解决冲突，这是逃避不了的），然后的流程就和上面一样了。

**为了便于理解，我列出了几种场景，并在下面的每一步都画上 eayun/A，foo/A，和本地 clone 仓库的状态**

场景1： eayun/A 有其它人提交了新的 commit，但是自己的仓库 foo/A 没来得及更新，且因各种原因，本地仓库与 foo/A 仓库失去同步：

|步骤|eayun/A 的 master 分支 commit 记录|foo/A 的 master 分支 commit 记录|本地 clone 的仓库的 master 分支的 commit 记录|
|---|---|---|---|
|1-i 执行前|a-b-c-d-e|a-b-c|a-b|
|1-i 执行后|a-b-c-d-e|a-b-c|a-b-c|
|1-ii 执行前|a-b-c-d-e|a-b-c|a-b-c|
|1-ii 执行后|a-b-c-d-e|a-b-c|a-b-c-d-e|
|1-iii 执行前|a-b-c-d-e|a-b-c|a-b-c-d-e|
|1-iii 执行后|a-b-c-d-e|a-b-c-d-e|a-b-c-d-e|
|2 执行前|a-b-c-d-e|a-b-c-d-e|a-b-c-d-e|
|2 执行后|a-b-c-d-e|a-b-c-d-e|a-b-c-d-e-f|
|3 执行前|a-b-c-d-e|a-b-c-d-e|a-b-c-d-e-f|
|3 执行后|a-b-c-d-e|a-b-c-d-e-f|a-b-c-d-e-f|


### GetGitBranchs

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node


**介绍**

该方法被Invoke时，将返回 branchs (list 该项目的所有分支)，
nowBranch 当前分支。

----------
### SwitchBranch

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node
目标分支 | string | 欲切换至的分支

**介绍**

该方法被Invoke时，节点端将调用`git branch`切换分支，切换完毕后分别调用客户端的[OnBranchSwitched](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/SignalR-APIs-For-Node/###OnBranchSwitched)、[OnDirectoryTreeReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/SignalR-APIs-For-Node/###OnDirectoryTreeReceived)及[OnBranchesReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/SignalR-APIs-For-Node/###OnBranchesReceived)方法，以返回最新的分支信息。

----------

### RemoveBranch

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node
分支 | string | 欲删除的分支

**介绍**

该方法被Invoke时，节点端会调用Git删除指定的分支，并重新获取Branches，并回调客户端的[OnBranchesReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/SignalR-APIs-For-Node/###OnBranchesReceived)。

注：不能删除当前活动的分支。

### GetGitLogs

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node

**介绍**

该方法被Invoke时，节点会调用Git获取最多近100条Commit记录，并整理为JSON形式，通过回调客户端的[OnGitLogsReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/SignalR-APIs-For-Node/###OnGitLogsReceived)方法返回这些日志。

### GetCommitDiff

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node
Commit hash | string | Commit 的 hash
**介绍**

该方法被Invoke时，节点会调用`git diff` 来获取commit 的修改信息。
等同于 该commit 和 该commit 的 parent 的内容 diff


### GetUncommitDiff

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node
|
**介绍**

该方法被Invoke时，节点会调用`git diff`来获取当前分支中未commit的信息，并整理为JSON形式，通过回调客户端的[OnGitDiffReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/SignalR-APIs-For-Node/###OnGitDiffReceived)方法返回这些内容。

----------

### GitCommit

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node
标题 | string | Git Commit标题
内容 | string | Git commit描述

**介绍**

该方法被Invoke时，节点会调用`git commit`和`git push`，完成后回调客户端的[OnGitLogsReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/SignalR-APIs-For-Node/###OnGitLogsReceived)

### GitPull

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node

**介绍**

该方法被Invoke时，节点端会调用`git pull`更新代码，同时重新生成文件目录树、重新获取分支等信息，回调客户端[OnDirectoryTreeReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/SignalR-APIs-For-Node/###OnDirectoryTreeReceived)、[OnBranchesReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/SignalR-APIs-For-Node/###OnBranchesReceived)方法。
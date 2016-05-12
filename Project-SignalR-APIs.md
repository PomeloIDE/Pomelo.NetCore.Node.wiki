### OpenProject

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node

**介绍**

该方法被Invoke时，会在拼合后的绝对路径中启动OmniSharp服务端，并在节点端端口占用表中检查，避免OmniSharp端口冲突（默认情况下OmniSharp端口为2000）。

如果项目没有找到或其他原因导致该方法逻辑不能正常运行，将回调客户端[ShowMessage](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###ShowMessage)方法

----------

### ReadFile

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node
文件相对路径 | string | 欲读取文件的相对路径

**介绍**

该方法被Invoke时，节点端会读取该文件全部文本，如果读取成功，将回调客户端[OnFileReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###OnFileReceived)方法。若失败则回调客户端[ShowMessage](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###ShowMessage)方法反馈错误信息。

----------

### WriteFile

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node
文件相对路径 | string | 欲创建文件的相对路径
文件内容| string | -

**介绍**

该方法被Invoke时，节点端向指定目标写入内容，如果该文件不存在则会自动创建（如果文件不存在，则节点将额外调用客户端[OnDirectoryTreeReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###OnDirectoryTreeReceived)方法），如果写入成功，将回调客户端[OnFileSaved](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###OnFileSaved)方法。若失败则回调客户端[ShowMessage](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###ShowMessage)方法反馈错误信息。

----------

### RemoveFile

**参数列表**

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node
文件相对路径 | string | 欲创建文件的相对路径

**介绍**

该方法被Invoke时，节点端将删除指定的文件，如果删除成功，节点端将重新分析文件结构，并回调客户端[OnDirectoryTreeReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###OnDirectoryTreeReceived)方法。若失败则回调客户端[ShowMessage](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###ShowMessage)方法反馈错误信息。

----------

### CreateFolder
参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node
欲创建文件夹的目录 | string | 将在这个目录下创建文件夹
文件夹名称 | string | 欲创建的文件夹的名称

该方法被Invoke时，节点端将在指定位置创建文件夹，如果文件夹创建失败（如文件夹已经存在的情况）将回调客户端的[ShowMessage](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###ShowMessage)方法反馈错误信息。若成功，则回调客户端[OnDirectoryTreeReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###OnDirectoryTreeReceived)方法。

-----------

### RemoveFolder

参数 | 类型 | 备注
----|------|----
项目名称 | string | 项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node
文件夹相对路径 | string | 将删除这个目录及这个目录下的全部子文件

该方法被Invoke时，节点端将删除指定的文件夹，如果删除过程中发生异常将回调客户端的[ShowMessage](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###ShowMessage)方法反馈错误信息。若成功，则回调客户端[OnDirectoryTreeReceived](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI-SignalR-APIs/###OnDirectoryTreeReceived)方法。
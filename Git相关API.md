### OpenProject

**参数列表**

- 项目名称(string)：项目Clone至~/中，假如项目为Polemo.NetCore.Node，该参数传递的是Polemo.NetCore.Node

**介绍**

该方法被Invoke时，会在拼合后的绝对路径中启动OmniSharp服务端，并在节点端端口占用表中检查，避免OmniSharp端口冲突（默认情况下OmniSharp端口为2000）。

如果项目没有找到或其他原因导致该方法逻辑不能正常运行，将回调客户端[ShowMessage](https://github.com/PolemoIDE/Polemo.NetCore.Client/wiki/UI相关API/###ShowMessage)方法
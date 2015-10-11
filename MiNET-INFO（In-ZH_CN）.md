# MINET的一些简单介绍
MINET是一个C#开发的用于给MCPE开服的客户端应用程序
团队成员（目前）：
* NiclasOlofsson 
* kennyvv

***
#安装信息

### WINDOWS情况下:

* 1.登录[编译网站](https://ci.appveyor.com/project/NiclasOlofsson/MiNET/branch/master).

* 2.右上角你会发现有个"Artifacts"的选项，点击它.

* 3.在显示框中你会看到以"src\MiNET\MiNET.Service\bin\minet-server.zip"开头的这行，点击它进入下载

* 4.解压下载好的压缩文件,将它解压到一个文件夹中.

* 5.在解压的文件夹里创建一个叫做"server.conf"的文件（服务器配置文件，详细内容请下翻..）

* 6.在解压出来的文件中找到"MiNET.Service.exe"，双击运行(最好是用管理员身份运行)

* 7.当你看到以下内容,说明你已经开服成功了...
``` C#
      Configuration Result:
      [Success] Name MiNET
      [Success] DisplayName MiNET Service
      [Success] Description MiNET MineCraft Pocket Edition server.
      [Success] ServiceName MiNET
      Topshelf v3.2.150.0, .NET Framework v4.0.30319.42000
      INFO [NetService] - Starting MiNET
      INFO [iNetServer] - Initializing...
      INFO [iNetServer] - Loading plugins...
      INFO [iNetServer] - Plugins loaded!
      INFO [rlds.Level] - World pre-cache 241 chunks completed in 1100ms
      INFO [iNetServer] - Server open for business on port 19132 ...
      The MiNET service is now running, press Control+C to exit.
```
***

# 关于server.conf

``` 
    //加载超时
    InacvitityTimeout=8500
    //ip(不填会自动获取)
    ip=0.0.0.0
    //端口
    port=19132
    //是否转发所有玩家
    ForwardAllPlayers=false
    //转发IP
    ForwardIP=127.0.0.1
    //转发端口
    ForwardPort=19132
    //是否启用安全保护
    EnableSecurity=false 
    //最大玩家数量
    MaxNumberOfPlayers=1000  
    //是否允许查询
    EnableQuery=false
    //motd
    motd=MiNET: MCPE Server
    //是否启用插件
    PluginDisabled=false
    //插件文件夹，可直接写路径，不用打双引号
    PluginDirectory=Plugins
    //PC地图文件夹，填写方式同插件文件夹
    PCWorldFolder=World
    //水偏移
    PCWaterOffset=0
    //图种
    seed=noise
    //游戏模式
    GameMode=0
    //难度 
    Difficulty=0
    //视距
    ViewDistance=250
    //地图提供者
    WorldProvider=flat
    //是否启动统计信息（debug信息刷屏系列）
    EnableStatistics=true

```

***

# 信息区

* 1.插件系统仿bukkit模式

* 2.[MiNETCN](http://www.minetcn.com/forum.php)重新开启,有什么想法的少年请到讨论区发帖.....

* 3.如果你想了解关于MiNET插件的相关信息可以进入[gitter](https://gitter.im/NiclasOlofsson/MiNET)参与各种讨论.

***

# 测试专区

* IP:play.bladestorm.net
* port: 19132
* 论坛地址:minetcn.com(暂时停用)

***

# 联系我们的方式：

* 1.国内第一家MiNET程序猿住所QQ群：365475738（如果是国际友人比如:NiclasOlOfsson想要进入QQ，请使用国际版QQ）

* 2.[我们的GitHub小组](https://github.com/MiNETCN)

***

# 鸣谢
* 亲爱的NiclasOlofsson大大允许我们在官方的WIKI上建立属于我们自己的一页....
* 真心感谢kennyvv告诉我关于MiNET的一切事物.
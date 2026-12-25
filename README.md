# 《明日方舟：终末地》美术资源

> **版权与许可**：立绘是游戏内素材，版权归鹰角网络（Hypergryph）及相关权利人所有。
> 本仓库只是个人提取结果与方法的记录，不对游戏素材授予任何开源许可。
> 公开仓库、转载或再分发前请自行确认授权；更稳妥的做法是保持私有。

需要一台 Windows x64 电脑、游戏本体，以及首次联网。只要按下面的顺序，不依赖当前
会话里留下的临时工具；不需要预先装好 Git、Python 或 Node。EndfieldStudio 的源码
可以直接从 GitHub 下载 ZIP，不需要 Git 也可以取到。

1. **准备 .NET 9 SDK。** 从微软官网下载 .NET SDK **9.0.321** 的 Windows x64 安装程序
   或压缩包并安装/解压。直接用浏览器访问官方下载地址
   https://builds.dotnet.microsoft.com/dotnet/Sdk/9.0.321/dotnet-sdk-9.0.321-win-x64.zip
   即可，也可以从 https://dotnet.microsoft.com/download/dotnet/9.0 进入下载页。
2. **准备EndfieldStudio 源码。** https://github.com/EIHRTeam/EndfieldStudio
3. **编译提取工具。** 用 .NET SDK 自带的 dotnet build，以 Release 配置构建
   AnimeStudio.Endfield.Cli 项目。首次构建会联网从 NuGet 还原依赖；成功后在项目的
   bin/Release/net9.0 目录得到 endfield-dump.dll。这一步不需要 Visual Studio。
4. **准备要读取的路径。** 游戏输入路径必须是游戏目录下的
   Endfield_Data/StreamingAssets，它下面要有 VFS 文件夹。目标目录填一个新的暂存目录。
   查看 metadata/unityfs_paths.csv：每一行给出一个 character_id 和一个 source_bundle
   （如 Data/Bundles/Windows/main/…ab）。以后重新导出时就用这些值限定范围。
5. **调用 endfield-dump 的 extract 子命令。** 把游戏 VFS 路径设为输入目录；把暂存目录设为
   输出目录；块类型只选 Bundle；对象类型只选 Texture2D；输出格式选 png；资源名称用角色 ID
   的命名规则筛选且不能匹配 _s 小图。只解密这些 Bundle。


整个过程只读游戏目录，不改游戏文件，也不需要启动游戏。首次下载好 SDK 和源码之后，
这些内容可以留在本机重复使用；游戏更新前都可以凭本文件和仓库里的元数据重新得到同一套图。

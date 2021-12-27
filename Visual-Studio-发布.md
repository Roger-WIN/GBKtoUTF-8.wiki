文档见[使用 Visual Studio 部署应用](https://docs.microsoft.com/zh-cn/dotnet/core/deploying/deploy-with-vs?tabs=vs157)。

1. 右键单击项目，选择「发布」；

   ![image-20211227235138902](https://img.rogerkung-win.top/undefinedimage-20211227235138902.png)

2. 在弹出的对话框中，两次选择「文件夹」；

   ![image-20211227235228638](https://img.rogerkung-win.top/undefinedimage-20211227235228638.png)

   ![image-20211227235339859](https://img.rogerkung-win.top/undefinedimage-20211227235339859.png)

3. 然后指定发布的位置；

   ![image-20211227235409609](https://img.rogerkung-win.top/undefinedimage-20211227235409609.png)

4. 建立初始的发布配置文件后，点击「编辑」；

   ![image-20211227235559609](https://img.rogerkung-win.top/undefinedimage-20211227235559609.png)

   - 依赖框架：

     ![image-20211227235902824](https://img.rogerkung-win.top/undefinedimage-20211227235902824.png)

   - 独立：

     ![image-20211227235944907](https://img.rogerkung-win.top/undefinedimage-20211227235944907.png)

5. 最后点击「发布」便可发布应用。

   ![image-20211228000244152](https://img.rogerkung-win.top/undefinedimage-20211228000244152.png)

***

创建得到的发布配置文件可能像这样：

```xml
<?xml version="1.0" encoding="utf-8"?>
<!--
https://go.microsoft.com/fwlink/?LinkID=208121.
-->
<Project ToolsVersion="4.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <Configuration>Release</Configuration>
    <Platform>Any CPU</Platform>
    <PublishDir>bin\Release\net6.0-windows10.0.22000.0\publish\x64\with-runtime</PublishDir>
    <PublishProtocol>FileSystem</PublishProtocol>
    <TargetFramework>net6.0-windows10.0.22000.0</TargetFramework>
    <RuntimeIdentifier>win-x64</RuntimeIdentifier>
    <SelfContained>true</SelfContained>
  </PropertyGroup>
</Project>
```

提示：可向发布配置文件中 `<PropertyGroup>` 内增加 `<EnableCompressionInSingleFile>true</EnableCompressionInSingleFile>` 来压缩文件的体积。但此属性仅在 `<SelfContained>` 属性为 `true` 时可用。

***

你甚至可以在命令行中调用已创建好的发布配置文件：

```dotnet
dotnet publish -p:PublishProfile=FolderProfile
```

好处是方便添加一些不便写在发布配置文件中的属性。如版本号，方式为追加如下选项：

```dotnet
-p:Version=X.Y.Z.W
```

记得将 `X`、`Y`、`Z`、`W` 替换为实际的数字。
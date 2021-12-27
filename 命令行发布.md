文档见[使用 CLI 发布应用](https://docs.microsoft.com/zh-cn/dotnet/core/deploying/deploy-with-cli)。

- 依赖框架（不内置框架）：

  ```dotnet
  dotnet publish -c Release -r win-x64 --self-contained false
  ```

- 独立（内置框架）：

  ```dotnet
  dotnet publish -c Release -r win-x64 -p:EnableCompressionInSingleFile=true --self-contained true
  ```

  > 从 .NET 6 开始，在嵌入式程序集上启用压缩后，可以创建单文件应用。将 `EnableCompressionInSingleFile` 属性设置为 `true` 即可实现此目的。生成的单个文件将包含所有已压缩的嵌入式程序集，这可以显著减小可执行文件的大小。

另外，可以通过追加选项

```shell
-p:Version=X.Y.Z.W
```

来指定可执行文件的版本号为 `X.Y.Z.W`。
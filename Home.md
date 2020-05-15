# 解决方案结构
项目名|备注
--|--
[BiliAccount](//github.com/LeoChen98/BiliAccount/wiki/BiliAccount)|BiliAccount类库
[BiliAccount.Geetest](//github.com/LeoChen98/BiliAccount.Geetest/wiki)|用于处理B站账号操作过程中的极验验证码的类库
[BiliAccount.Geetest.Controls](//github.com/LeoChen98/BiliAccount.Geetest.Controls/wiki/BiliAccount.Geetest.Controls)|用于处理B站账号操作过程中的极验验证码的控件和窗体类库
[BiliAccount.TestProject](//github.com/LeoChen98/BiliAccount/wiki/BiliAccount.TestProject)|测试工程
[BiliAccount.TestProject.Winforms](//github.com/LeoChen98/BiliAccount.Geetest.Controls/wiki/BiliAccount.TestProject.Winforms)|Winform测试工程
[BiliAccount.TestProject.WPF](//github.com/LeoChen98/BiliAccount.Geetest.Controls/wiki/BiliAccount.TestProject.WPF)|WPF测试工程
[BiliAccount.Core31TestProject](//github.com/LeoChen98/BiliAccount/wiki/BiliAccount.Core31TestProject)|Core3.1命令行测试工程

## 支持与依赖
框架|版本|依赖|备注
---|---|---|---
.net framework|≥4.5.2|[BiliAccount](//github.com/LeoChen98/BiliAccount) (≥ 2.5.0.22)<br/>[BiliAccount.Geetest](//github.com/LeoChen98/BiliAccount.Geetest) (≥ 1.0.2.2)<br/>[CefSharp.WinForms](//github.com/cefsharp/CefSharp) (≥ 79.1.360)<br/>[CefSharp.Wpf](//github.com/cefsharp/CefSharp) (≥ 79.1.360)|（无）

## 获取与使用

[![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/BiliAccount.Geetest.Controls?color=%23004080&logo=nuget)](https://www.nuget.org/packages/BiliAccount.Geetest.Controls/)
[![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/LeoChen98/BiliAccount.Geetest.Controls?include_prereleases&logo=github)](https://github.com/LeoChen98/BiliAccount.Geetest.Controls/releases/latest)

**在使用以下命令时请将`Version`节点改为上述最新版本，否则可能会有错误。**

工具|命令/代码
--|--
Package Manager|`Install-Package BiliAccount.Geetest.Controls -Version 1.0.0.0`
.NET CLI|`dotnet add package BiliAccount.Geetest.Controls --version 1.0.0.0`
PackageReference|`<PackageReference Include="BiliAccount.Geetest.Controls" Version="1.0.0.0" />`
Packet CLI|`paket add BiliAccount.Geetest.Controls --version 1.0.0.0`

# 测试
将解决方案启动项目设置为[`BiliAccount.TestProject.WPF`](BiliAccount.TestProject.WPF)或[`BiliAccount.TestProject.Winforms`](BiliAccount.TestProject.Winforms)，正常调试。
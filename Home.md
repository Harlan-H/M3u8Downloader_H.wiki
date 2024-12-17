M3u8Downloader_H是一款基于c# .net6开发的操作简单，功能强大且高速下载的m3u8下载器，支持视频，直播下载，以及个性化的插件支持


## 帮助文档
- [基本功能](https://github.com/Harlan-H/M3u8Downloader_H/wiki/%E5%9F%BA%E6%9C%AC%E5%8A%9F%E8%83%BD)
- [Rest Api](https://github.com/Harlan-H/M3u8Downloader_H/wiki/Http-Rest-API)
- [设置详情](https://github.com/Harlan-H/M3u8Downloader_H/wiki/%E8%AE%BE%E7%BD%AE%E8%AF%A6%E6%83%85)
- [插件开发](https://github.com/Harlan-H/M3u8Downloader_H/wiki/%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91)

## 环境问题
 1. 程序是64位 只支持64位系统
 2. 如果提示安装.net8 可以自行下载安装，地址：https://dotnet.microsoft.com/zh-cn/download/dotnet/thank-you/runtime-8.0.11-windows-x64-installer
 3. 对于win7 64用户.net8安装完成  如果出现点击程序没有任何反应(没有反应指没有任何报错也不出任何界面) 那么就需要进行第二个步骤
    - 下载一个更新KB4457144   地址：http://download.windowsupdate.com/d/msdownload/update/software/secu/2018/09/windows6.1-kb4457144-x64_5ca467d42deadc2b2f4010c4a26b4a6903790dd5.msu
    - 如果上面两个步骤都做了还是不行 这边给你提供一个参考资料  [点击跳转](https://www.cnblogs.com/simadi/p/14410536.html)

## 开发相关
 - 本项目不依赖任何第三方的下载器，解析器,所有下载及解析实现全部由本程序自己实现
 - 核心只使用了一个cli的库,转码采用的ffmpeg,因为本人对音视频不熟悉没有办法自己实现

 ### 依赖
  ####  本项目一共使用这4个库,前3个都是针对界面的
  - [Caliburn.Micro](https://github.com/Caliburn-Micro/Caliburn.Micro) : mvvm框架
  - [MaterialDesignThemes](https://github.com/MaterialDesignInXAML/MaterialDesignInXamlToolkit) : ui库
  - [PropertyChanged.Fody](https://github.com/Fody/PropertyChanged) : 属性绑定库,此库功能非常强大,他可以自动生成NotifyOfPropertyChange相关代码
  - [CliWrap](https://github.com/Tyrrrz/CliWrap) : 对命令行调用的封装库


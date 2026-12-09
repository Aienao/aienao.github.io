---
title: "免安装版JDK制作"
description: "免安装版JDK制作"
lastmod: 2021-02-18T21:46:25+08:00
date: 2021-02-18T21:46:25+08:00
categories:
  - CODING
weight: 2
---

> 注意！此方法仅使用jdk-8u161-windows-x64进行过测试，其余版本不保证成功

1\. 使用压缩软件解压jdk-8u161-windows-x64.exe

2\. 在解压得到的目录中找到.rsrc\\1033\\JAVA\_CAB10\\111

3\. [解压111得到tools.zip](http://解压111得到tools.zip)

4\. [解压tools.zip](http://解压tools.zip)

5\. 打开CMD，[进入tools.zip](http://进入tools.zip)的解压目录

6\. 键入以下内容并回车

    for /r %x in (*.pack) do .\bin\unpack200 -r "%x" "%~dx%~px%~nx.jar"
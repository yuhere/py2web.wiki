## 从 ORACLE 网站下载 JRE

Oracle 官方下载地址:
  * https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html
  * https://www.oracle.com/cn/java/technologies/javase/javase8-archive-downloads.html
  * https://www.oracle.com/jp/java/technologies/javase/javase8-archive-downloads.html

### Windows

 建议下载 tar.gz 包，因为它解压即用：

  * [jre-8u144-windows-i586.tar.gz](https://www.oracle.com/cn/java/technologies/javase/javase8-archive-downloads.html#license-lightbox)
  * [jre-8u144-windows-x64.tar.gz](https://www.oracle.com/cn/java/technologies/javase/javase8-archive-downloads.html#license-lightbox)

如果下载的安装包 [jre-8u144-windows-i586.exe](https://www.oracle.com/cn/java/technologies/javase/javase8-archive-downloads.html#license-lightbox) 或 [jre-8u144-windows-x64.exe](https://www.oracle.com/cn/java/technologies/javase/javase8-archive-downloads.html#license-lightbox)，安装过程也非常的简单，一路下一步即可完成安装。

安装完成后，将 `%JRE 安装目录%\bin` 设置到环境变量 %PATH% 中。

### Linux 

一般主流的 Linux 系统都有自带 Java，可以通过 `java` 命令可以确认它的版本，如果在 1.8 或 1.8 之后则不需要单独安装。

``` shell
[tyuidk@vm07578 ~]$ java -version
openjdk version "1.8.0_191"
OpenJDK Runtime Environment (build 1.8.0_191-b12)
OpenJDK 64-Bit Server VM (build 25.191-b12, mixed mode)

```

如果系统上没有 Java 或 版本比较低，可以通过下边几个连接下载安装，同样建议下载 tar.gz 的版本，解压即用 ：

  * [jre-8u144-linux-i586.tar.gz](https://www.oracle.com/cn/java/technologies/javase/javase8-archive-downloads.html#license-lightbox)
  * [jre-8u144-linux-x64.tar.gz](https://www.oracle.com/cn/java/technologies/javase/javase8-archive-downloads.html#license-lightbox)
  * [jre-8u144-linux-i586.rpm](https://www.oracle.com/cn/java/technologies/javase/javase8-archive-downloads.html#license-lightbox)
  * [jre-8u144-linux-x64.rpm](https://www.oracle.com/cn/java/technologies/javase/javase8-archive-downloads.html#license-lightbox)

  
  1. 把 tar.gz 解压到适当的地方，比如: 使用 `# tar zxvf jre-8u144-linux-i586.tar.gz -C /opt` 命令解压到 `/opts/jre_8u144` 目录中；
  2. 把 `/opt/jre1.8.0_144` 加入到环境变量 $PATH 中(~/.bash_profile)；
  3. 重新登录一下确认 `java` 命令可用；

## 安装 JDK

直接安装 JDK 也是 OK 的。JDK 除了 Oracle 有提供，OpenJDK 也是一个选择，官网： https://jdk.java.net/jmc/8/




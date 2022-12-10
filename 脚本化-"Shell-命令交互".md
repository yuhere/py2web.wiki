# What? Why? 

在运维工作中，有大量的操作是通过 ssh 客户端连接到主机上进行的，一部分操作是很机械化的。
如果步骤比较繁琐，手工执行它们，即便是熟练的工程师也可能出现错误，并且效率不高。

脚本化 `Shell 命令交互` 的目的是为了让这些操作能够自动的执行。

常用的比如说，Linux 的 [expect](https://en.wikipedia.org/wiki/Expect) 命令 或者 [Tera Term 的 Macro 功能](http://www.teraterm.net/manual/en/macro/)，可以实现他们部分功能。但对比它们，`jsch-scripting` 这个工具：

  * 客户端脚本，不需要部署服务器端脚本，无侵入性；
  * 基于 Java 开发，跨平台使用，可以使用 swing 定制图形界面，有非常多的 Java 库可以使用；
  * 采用 [Rhino](https://github.com/mozilla/rhino) JavaScript 引擎，编写脚本更高效、灵活；
  * SCP 传送文件；

# How it work? 工作原理?

脚本化的工作流程与手工的操作流程一样：输入命令，根据输出结果判定下一步需要执行什么，如此反复。
抽象出来命令如下：

  + send - 发送命令；sendln 在命令上加上 '\n' 再发送; sendlnw 在命令上加 '\n' 并等待 '\n'；
  + wait4 - 等待输入满足等待条件， wait4FPS1 等待提示符；
  + last - 获得从 send 到 wait 结束的输出内容；lastN 获得最后 N 个(次)从 send 到 wait 结束的输出内容，最多 10 个(次)，需要注意的是输入的内容大小限制是1024 * 1024 CHAR；
  + scpfrom - 下载文件；
  + scpto - 上传文件；
  + startlog - 开始将日志写入指定文件，当输出的内容过多时内存中的数据可能会不完整，这时可以将输出写入文件;
  + endlog来关闭日志写入；

``` javascript
const log = console.timedf("hello");
const {
    make_session, make_shell, scpfrom, scpto
} = require("classpath:builtin/jsch.js");

log(module.uri, arguments);

function hello_main() {
    // create a JSch session
    const session/*com.jcraft.jsch.Session*/ = make_session({
        host: "10.65.46.151",
        port: 22,
        user: "oracle",
        passwd: "Welcome1"
    });
    log("connect...");
    log("connected...", session.connect());
    // 创建 shell
    const shell = make_shell(session, Object.assign({}, {
        FPS1: "[oracle@celvpvm07578 ~]$ ",
        logf: "./hello.log",     // log file location, for log all output of ssh interactive
        loge: function (buf) {   // log event, trigger when response is comming from remote
            // log(buf);
        },
        // waite: function(flag, elapsed, times) {  // wait event
        //     log(flg, elapsed, times)
        // }
    }));

    // start ssh interactive, and start generating another log to local until tmp_dir
    const log_fragment_1 = "./hello_fragment_1.log";  //
    shell.startlog(log_fragment_1);
    log("connect.", shell.connect());
    log("<date>", shell.sendlnw("date"));
    log("wait <date>", shell.wait4PS1());
    log("<oraenv>", shell.sendlnw(". oraenv"));
    log("wait <oraenv>", shell.wait4("] ? "));
    log("<oraenv>", shell.sendlnw("db199ncdb"));
    log("wait <oraenv>", shell.wait4PS1());
    shell.endlog();
    //
    const tmp_dir = java.lang.System.getProperty("java.io.tmpdir");
    //
    log("<echo>", shell.sendlnw("echo \"hello " + new Date() + "\" > hello.txt"));
    log("wait <echo>", shell.wait4PS1());
    log("download file from server...");
    const from_lfile = tmp_dir + "";           // local file location
    const from_rfile = "hello.txt";            // remote file location
    scpfrom(session, from_rfile, from_lfile, function (/*String*/flg, /*long*/passed, /*long*/total) {
        log("download...", flg, passed, total, passed / total * 100 + "%");
    });

    log("upload file to server...");
    const to_lfile = tmp_dir + "/hello.txt";     // local file location
    const to_rfile = "hello_1.txt";              // remote file location
    scpto(session, to_lfile, to_rfile, function (/*String*/flg, /*long*/passed, /*long*/total) {
        log("upload...", flg, passed, total, passed / total * 100 + "%");
    });

    log("<cat>", shell.sendlnw("cat hello_1.txt"));
    log("wait <cat>", shell.wait4PS1());

    // close the shell, and session
    shell.disconnect();
    session.disconnect();
}

hello_main();
```

# 安装

## 前提条件 - Java

  * JRE（或JDK）的版本需要是 1.8 或以后的版本；
  * 添加 JRE（或JDK）下的 `bin` 路径到 $PATH 环境变量中，或者将 JRE 的 tar.gz 解压至 `jsch-scripting-1.0.1\jre` 中；
  * 需要帮助，请参考 [安装 JRE](https://github.com/yuhere/py2web/wiki/%E5%AE%89%E8%A3%85-JRE)；

设置完 Java 后，下载 [jsch-scripting-1.0.1-bin.tar.gz](https://github.com/yuhere/py2web/releases/download/jsch-scripting-1.0.1/jsch-scripting-1.0.1-bin.tar.gz) 并解压到适当的地方，比如 `C:\jsch-scripting-1.0.1`, 将 `C:\jsch-scripting-1.0.1\bin` 添加到 $PATH 环境变量中，然后打开控制台并执行下边的命令：

``` shell
C:\jsch-scripting-1.0.1\examples>rhino hello.js
14:17:56.292 hello  file:/C:/Driver_D/examples/hello.js  <<< 可以看到 hello.js 程序的输出说明它已经可以工作了
```

## 升级

在 `jsch-scripting-1.0.1\bin` 目录下可以看到有 2 组命令，分别是 `rhino` 和 `auto-updater` 的 `windows` 版本和 `*nix` 版本。`rhino.cmd` 或 `rhino.sh` 是运行 `.js` 的脚本的启动命名，另外的 `auto-updater.cmd` 和 `auto-updater.sh` 是自动升级命令。

当运行自动升级命令时，它会自动地下载和更新 `jsch-scripting-1.0.1` 目录下的 `lib`(主要是 jsch-scripting-core-X.Y.Z.jar) 和 `examples` 中的内容，以获得最新的版本。

# 案例

  + [ASH Dump Analyzer](https://github.com/yuhere/py2aco/wiki/ASH-Dump-Analyzer) - ASH Dump 分析工具
  + [L Project] - 自动化运维
  + [S Project] - 自动化测试 Shell 脚本

# Technical stack?

  + [Rhino](https://github.com/mozilla/rhino) - Rhino is an open-source implementation of JavaScript written entirely in Java.
  + [JSch](http://www.jcraft.com/jsch/) - JSch is a pure Java implementation of SSH2. JSch has been available at the [cenral maven repository](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.jcraft%22%20AND%20a%3A%22jsch%22).

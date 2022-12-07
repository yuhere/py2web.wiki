# What? Why? 

在运维工作中，有大量的操作是通过 ssh 客户端连接到主机上进行的，一部分操作是很机械化的。
如果步骤比较繁琐，手工执行它们，即便是熟练的工程师也可能出现错误，并且效率不高。

脚本化 `Shell 交互命令` 的目的是为了让这些操作能够自动的执行。

简单的说，它有点像 linux 的 [expect](https://en.wikipedia.org/wiki/Expect) 命令 或者 [Tera Term 的 Macro 功能](http://www.teraterm.net/manual/en/macro/)，
对比它们，这个工具：

  * 不需要部署服务器端脚本，无侵入性；
  * 基于 Java，跨平台使用，利用 swing/awt 可以定制化 UI；
  * 使用 JavaScript 编写脚本，高效、灵活；
  * SCP 传送文件；

# How it work?工作原理?

脚本工作流程与手工操作流程一样：输入命令，根据输出结果判定下一步需要执行什么，如此反复。
抽象出来命令如下：

  + send - 发送命令；sendlnw 在命令上加 '\n' 并等待回显；
  + wait - 等待输入满足等待条件；
  + last - 获得从send到wait结束的输出内容；
  + scpfrom - 下载文件；
  + scpto - 上传文件；
  + startlog - 开始将日志写入指定文件，当输出的内容过多时内存中的数据可能会不完整，这时可以将输出写入文件;
  + endlog来关闭日志写入；

``` javascript
// 创建会话
const session = mk_session(srv_cfg);
log("connect...");
log("connected...", session.connect());

// 创建 shell
const shell = mk_shell(session, Object.assign({}, srv_cfg_shell, {
    FPS1: "[oracle@celvpvm06852 ~]$ ",      // string: 第一次等待字符串
    typ: "-bash",                           // string: 为了 `wait` 的准确性，在第一次 `wait` 后，
                                            // 通过类似 `PS1="[\s+gAXsrSHsSvyDAp03]\$ "` 命令重置 PS1，
                                            // `\s` 代表 shell 类型，因此需要预先知道 `\s` 的值，也就是 shell 类型。
    logf: "c:\\shell.log",  // string: 日志文件路径
    loge : function(e) {},  // function: 日志输出函数
    // waite: function(flg, elaps, times) {  // function: wait listener 函数
    //   clog(flg, elaps, times)
    // }
}));

// 开始命令交互
log("connect.", shell.connect());
log("<date>", shell.sendlnw("date"));
log("wait <date>", shell.wait4PS1());
log("<oraenv>", shell.sendlnw(". oraenv"));  // 设定 oraenv 环境变量
log("wait <oraenv>", shell.wait4("] ? "));
log("<oraenv>", shell.sendln("orcl19300"));
log("wait <oraenv>", shell.wait4PS1());

// 复制文件
log("上传 dump 文件 ...", "upload dump file to...");
const lfile = "c:\\data.dump";           // local 文件路径
const rfile = "/home/oracle/data.dump";  // remote 文件路径
scpto(session, lfile, rfile, function(/*String*/flg, /*long*/passed, /*long*/total){
    log("upload...", flg, passed, total, passed/total*100 + "%");
});

// 记录 shell 输出、生成 log，之后根据 log 进一步分析
var summary_1_log = "c:\\summary_1.log";
splus.shell.startlog(summary_1_log);
if (splus.exec(A_SQL1, 1000 * 60 * 60) === -1) {
  splus.exit();
  log("分析失败了...summary 1...");
  splus.shell.endlog();
  return -1;
}
splus.shell.endlog();
log("summary 1...生成图表..." + summary_1_log);
var summary_1_thml = analyze_summary_1_echart(summary_1_log);

// 关闭 shell、会话
shell.disconnect();
session.disconnect();
```

# 下载安装

  * [jsch-scripting-win32-v1.0.1.zip](https://github.com/yuhere/py2web/releases/download/jsch-scripting-v1.0.1/jsch-scripting-win32-v1.0.1.zip)
  * [jsch-scripting-Linux_x86_64-v1.0.1.tar.gz](https://github.com/yuhere/py2web/releases/download/jsch-scripting-v1.0.1/jsch-scripting-Linux_x86_64-v1.0.1.tar.gz)

下载后解压到适当的地方，比如 `C:\jsch-scripting-win32-v1.0.1`, 然后打开控制台并执行下边的命令：

``` shell
C:\jsch-scripting-win32-v1.0.1>bin\rhino examples/hello.js
14:17:56.292 hello  file:/C:/Driver_D/examples/hello.js  <<< 可以看到 hello.js 程序的输出
```

# 案例

  + [ASH Dump Analyzer](https://github.com/yuhere/py2aco/wiki/ASH-Dump-Analyzer) - ASH Dump 分析工具
  + [L Project] - 运维项目中应用自动化
  + [S Project] - Shell 开发项目中的自动化测试

# Technical stack?

  + [Rhino](https://github.com/mozilla/rhino) - Rhino is an open-source implementation of JavaScript written entirely in Java.
  + [JSch](http://www.jcraft.com/jsch/) - JSch is a pure Java implementation of SSH2. JSch has been available at the [cenral maven repository](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.jcraft%22%20AND%20a%3A%22jsch%22).

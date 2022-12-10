
session 对象：



shell 对象：
  + send - 发送命令；sendln 在命令上加上 '\n' 再发送; sendlnw 在命令上加 '\n' 并等待 '\n'；
  + wait4 - 等待输入满足等待条件， wait4FPS1 等待提示符；
  + last - 获得从 send 到 wait 结束的输出内容；lastN 获得最后 N 个(次)从 send 到 wait 结束的输出内容，最多 10 个(次)，需要注意的是输入的内容大小限制是1024 * 1024 CHAR；
  + scpfrom - 下载文件；
  + scpto - 上传文件；
  + startlog - 开始将日志写入指定文件，当输出的内容过多时内存中的数据可能会不完整，这时可以将输出写入文件;
  + endlog来关闭日志写入；
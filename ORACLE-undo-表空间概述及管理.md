undo 是 oracle 独有的特性，也是非常重要的一个特性。undo 表空间用于提供事务回滚和一致性支持，flashback 查询也是 undo 表空间里面的数据。下面我们来看一下 undo 的参数设置和管理。

首先看一下undo_retention参数:

```
SQL> show parameter undo
 
NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
undo_management                      string      AUTO
undo_retention                       integer     900
undo_tablespace                      string      UNDOTBS1
```

undo_retention 用来指定 undo 中的记录保存时间，单位为秒，可以动态修改，默认值就是900秒，也就是15分钟。这个参数虽然指定 undo 数据的过期时间，但过期并不一定删除，而且 undo 中的数据也并不是一定会保留15分钟，还是要根据事务的优先级来决定的。

举个例子说明：一个新事务开始的时候，undo 表空间已经写满了。新事务的数据会自动覆盖已提交的事务，如果已提交的事务还没有15分钟，数据还是会被覆盖掉。所以对于这个 undo 表空间大小的设置，需要根据数据库事务的大小来决定，尽可能的保证 undo 有足够的存储空间。

undo 数据一旦超过 undo_retention 设定的时间，已经提交的事务的数据就无法访问，会被置为过期状态，只要别的事务数据还没有覆盖这部分 undo数据，那这部分undo数据会一直存在。所以如果一个数据库的 undo 表空间设置足够大，数据库事务很小而且不多，那 undo_retention 这个参数的值并不会直接影响到数据库，只要没有事务覆盖undo数据，那就会持续有效。

当然 undo 表空间并不是一直都可以重用的，如果一个事务没有结束，也就是事务还没有提交，那这部分 undo 数据是不能被重用的，或者 undo 表空间指定了 retention guarantee，undo 数据也不会被重用，除非过了 undo_retention 的时间。也就是说，一旦数据已经提交，且超过了 undo_retention 规定的时间内，那这部分 undo 数据将被置为 expired，这些回滚段将会被看做 free space，此时数据可以被覆盖。但如果 undo 表空间满了，新的事务就会自动覆盖已经提交的事务数据，即使在 undo_retention 的时间内，也会覆盖，除非指定了 retention guarantee 模式，才能保证在 undo_retention 设定的时间内不被覆盖。这里我们先来看一下 undo 的扩展顺序和覆盖的优先级：

  1. 先重用 undo 空闲（free状态）的空间，如没有或不够，下一步；
  2. 扩展 undo 数据文件中 free 状态空间（dba_free_space.bytes），如不够时，下一步；
  3. datafile 有自动扩展特性，则自动扩展，但这个受限于是不是 raw (固定大小,一般是 autoextend off)及 asm（或文件系统，64位中单个数据文件最大为32g）的大小；
  4. smon 释放 undo 空间中的 expired 空间使用；
  5. 此时还不够的话，则使 unexpired 的空间，则原来放进 unexpired 的前数据被有可能被踢出，造成快照过旧出现；

如上扩展步骤中第4步就是覆盖过期的 undo 数据，也就是已经提交，且时间超过了 undo_retention 设定的时间，第5步就是覆盖还没有过期，但是已经提交的 undo 数据。此时如果想 flashback 到这部分数据的话，就会提示快照过旧，也就是著名的ORA-1555错误了。

下面我们来看一个简单的实验，undo表空间设置不合理，事务过多导致无法扩展undo或者覆盖undo表空间的情况：

  1. 首先创建一个测试 undo 表空间，大小设置为 1M；

      ``` 
      SQL> create undo tablespace undo_test datafile '/opt/oracle/oradata/orcl/undo_test.dbf' size 1m;
      Tablespace created.
      ```

  2. 切换当前的 undo 表空间位 undo_test 表空间；

      ``` 
      SQL> alter system set undo_tablespace=undo_test;
      System altered.
      ```

  3. 创建一个测试表，并循环插入，致使事务大小超过1M；

      ``` 
      SQL> create table test (a number);
      Table created.
      SQL> begin
        2         for i in 1 .. 100000 loop
        3         insert into test values(i);
        4         end loop;
        5         end;
        6      /
      begin
      *
      ERROR at line 1:
      ORA-30036: unable to extend segment by 8 in undo tablespace 'UNDO_TEST'
      ORA-06512: at line 3
      ```

如上例子插入到 test 表后，并没有提交，导致产生的 undo 数据不能被覆盖，undo 不能扩展，所以报错。

可以通过 dba_undo_extents 视图查看到当前的undo情况

  ```
  SQL> select tablespace_name, status, sum(bytes) / 1024 / 1024 / 1024 as space_GB
    2       from dba_undo_extents
    3     group by tablespace_name, status;
  TABLESPACE_NAME                STATUS      SPACE_GB
  ------------------------------ --------- ----------
  UNDOTBS1                       UNEXPIRED .033447266
  UNDO_TEST                      UNEXPIRED .000671387
  UNDOTBS1                       EXPIRED    .00213623
  UNDO_TEST                      EXPIRED   .000244141
  ```

  * ACTIVE：表示使用这个 undo block 的 transaction 还未提交，处于活动状态。此时 undo 数据不能被覆盖；
  * EXPIRED：当 undo datafile 无法扩展时，smon 会把这部分(超出undo retention时间外的)空间可回收，给新的会话使用，作预分配使用；
  * UNEXPIRED：保留 undo retention 时间内的空间；
  * Freed：表示该undo块内容是空的，从来没有被使用过；

此时我们可以查询当前 session 的 undo 使用情况，在为插入 test 表之前，当前 session 的 undo 数据为0。插入后可以看到此时的 undo 占用情况

  ```
  SQL> SELECT r.name "rollname",
    2  s.sid,
    3  s.serial#,
    4  s.username,
    5  t.status,
    6  t.used_ublk * 8 / 1024 "used_bytes(M)",
    7  t.noundo,
    8  s.program
    9  FROM v$session s, v$transaction t, v$rollname r
   10  WHERE t.addr = s.taddr
   11  and t.xidusn = r.usn
   12  ORDER BY t.used_ublk * 8 / 1024 desc;
   
  no rows selected
   
   
  SQL> insert into test values (3);
   
  1 row created.
   
   
  SQL> SELECT r.name "rollname",
    2  s.sid,
    3  s.serial#,
    4  s.username,
    5  t.status,
    6  t.used_ublk * 8 / 1024 "used_bytes(M)",
    7  t.noundo,
    8  s.program
    9  FROM v$session s, v$transaction t, v$rollname r
   10  WHERE t.addr = s.taddr
   11  and t.xidusn = r.usn
   12  ORDER BY t.used_ublk * 8 / 1024 desc;
   
  rollname                              SID    SERIAL# USERNAME                       STATUS           used_bytes(M) NOU PROGRAM
  ------------------------------ ---------- ---------- ------------------------------ ---------------- ------------- --- ------------------------------------------------
  _SYSSMU4_3472542470$                    1         23 SCOTT                          ACTIVE                .0078125 NO  sqlplus@linux-
  ```

如果事务提交之后，活动的 undo 数据被释放，此时这块 undo 数据可以被覆盖

  ```
  SQL> commit;
   
  Commit complete.
   
  SQL> SELECT r.name "rollname",
    2  s.sid,
    3  s.serial#,
    4  s.username,
    5  t.status,
    6  t.used_ublk * 8 / 1024 "used_bytes(M)",
    7  t.noundo,
    8  s.program
    9  FROM v$session s, v$transaction t, v$rollname r
   10  WHERE t.addr = s.taddr
   11  and t.xidusn = r.usn
   12  ORDER BY t.used_ublk * 8 / 1024 desc;
   
  no rows selected
  ```















参考
  + [ORACLE undo 表空间概述及管理](http://www.savedba.com/?p=413)

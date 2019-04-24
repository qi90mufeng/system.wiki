```
[root@localhost ~]# free
              total        used        free      shared  buff/cache   available
Mem:        7975212     6635520      289632       16720     1050060      957540
Swap:       8257532     3590836     4666696
```



```
[root@localhost ~]# top
top - 16:24:35 up 191 days,  7:14,  4 users,  load average: 0.15, 0.15, 0.20
Tasks: 180 total,   1 running, 176 sleeping,   1 stopped,   2 zombie
%Cpu(s):  1.4 us,  1.4 sy,  0.0 ni, 97.1 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem :  7975212 total,   287504 free,  6635012 used,  1052696 buff/cache
KiB Swap:  8257532 total,  4666700 free,  3590832 used.   957960 avail Mem 

PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND             
16827 root      20   0  150428   5880   4536 S   5.9  0.1   0:00.11 sshd               
1 root      20   0  191212   2792   1796 S   0.0  0.0   3:25.79 systemd           
2 root      20   0       0      0      0 S   0.0  0.0   0:02.04 kthreadd           
3 root      20   0       0      0      0 S   0.0  0.0   0:15.15 ksoftirqd/0       
5 root       0 -20       0      0      0 S   0.0  0.0   0:00.00 kworker/0:0H       
7 root      rt   0       0      0      0 S   0.0  0.0   0:02.01 migration/0
```



```
[root@localhost ~]# ps aux|head -1;ps aux|grep -v PID|sort -rn -k +3|head
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root     21415  7.9  7.9 2714552 633284 ?      Ssl  16:00   1:53 java -Xms1024m -Xmx1024m -cp /app/resources:/app/classes:/app/libs/* com.xxx.xxx.XxxApplication profile=dev ip=127.0.0.1 port=9090
mongod    1178  0.9 14.7 3311956 1176612 ?     SLl   2018 2536:19 /usr/bin/mongod -f /etc/mongod.conf
```



 打印jvm heap的情况
```
[root@localhost  ~]# jmap -heap 17056
Attaching to process ID 17056, please wait...
Debugger attached successfully.
Server compiler detected.
JVM version is 25.144-b01

using thread-local object allocation.
Parallel GC with 4 thread(s)

Heap Configuration:
   MinHeapFreeRatio         = 0
   MaxHeapFreeRatio         = 100
   MaxHeapSize              = 1073741824 (1024.0MB)
   NewSize                  = 89128960 (85.0MB)
   MaxNewSize               = 357564416 (341.0MB)
   OldSize                  = 179306496 (171.0MB)
   NewRatio                 = 2
   SurvivorRatio            = 8
   MetaspaceSize            = 21807104 (20.796875MB)
   CompressedClassSpaceSize = 1073741824 (1024.0MB)
   MaxMetaspaceSize         = 17592186044415 MB
   G1HeapRegionSize         = 0 (0.0MB)

Heap Usage:
PS Young Generation
Eden Space:
   capacity = 84934656 (81.0MB)
   used     = 79655376 (75.96528625488281MB)
   free     = 5279280 (5.0347137451171875MB)
   93.78430401837385% used
From Space:
   capacity = 2097152 (2.0MB)
   used     = 1552272 (1.4803619384765625MB)
   free     = 544880 (0.5196380615234375MB)
   74.01809692382812% used
To Space:
   capacity = 2097152 (2.0MB)
   used     = 0 (0.0MB)
   free     = 2097152 (2.0MB)
   0.0% used
PS Old Generation
   capacity = 179306496 (171.0MB)
   used     = 118373384 (112.88965606689453MB)
   free     = 60933112 (58.11034393310547MB)
   66.01734272917808% used
```

```
[root@localhost ~]# jmap -histo 17056

 num     #instances         #bytes  class name
----------------------------------------------
   1:         97950      158791624  [B
   2:         79799      111157912  [I
   3:        851858       73968040  [C
   4:        584568       18706176  java.util.HashMap$Node
   5:        769986       18479664  java.lang.String
   6:          7168       16415328  [F
   7:        202376       12112680  [Ljava.lang.Object;
   8:         94899        9075800  [Ljava.util.HashMap$Node;
   9:         99321        4767408  java.util.HashMap
  10:         53473        4705624  java.lang.reflect.Method
  ....
Total       4829796      473354584
```
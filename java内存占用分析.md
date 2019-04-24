```linux [root@localhost ~]# free
              total        used        free      shared  buff/cache   available
Mem:        7975212     6635520      289632       16720     1050060      957540
Swap:       8257532     3590836     4666696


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


[root@localhost ~]# ps aux|head -1;ps aux|grep -v PID|sort -rn -k +3|head
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root     21415  7.9  7.9 2714552 633284 ?      Ssl  16:00   1:53 java -Xms1024m -Xmx1024m -cp /app/resources:/app/classes:/app/libs/* com.xxx.xxx.XxxApplication profile=dev ip=127.0.0.1 port=9090
mongod    1178  0.9 14.7 3311956 1176612 ?     SLl   2018 2536:19 /usr/bin/mongod -f /etc/mongod.conf

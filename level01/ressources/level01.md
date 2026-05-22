$ ls -la
total 12
dr-x------ 1 level01 level01  100 Mar  5  2016 .
d--x--x--x 1 root    users    340 Aug 30  2015 ..
-r-x------ 1 level01 level01  220 Apr  3  2012 .bash_logout
-r-x------ 1 level01 level01 3518 Aug 30  2015 .bashrc
-r-x------ 1 level01 level01  675 Apr  3  2012 .profile

$ find / -user level01
(nothing)
$ find / -user flag01
(nothing)

$ ls -l /etc/shadow
-rw-r----- 1 root shadow 4428 Mar  6  2016 /etc/shadow
(no permissions)

$ ls -l /etc/passwd
-rw-r--r-- 1 root root 2477 Mar  5  2016 /etc/passwd
(permissions good)

$ cat /etc/passwd
...
flag01:42hDRfypTqqnw:3001:3001::/home/flag/flag01:/bin/bash
...
(there is one hashed password inside just for the user ... flag01)

-> John The Ripper (out of VM)
$ echo 42hDRfypTqqnw > passwd
$ cd JTR/run
/run$ ./john --show ../../passwd
?:abcdefg

1 password hash cracked, 0 left

$ su flag01
password: abcdefg
$ getflag

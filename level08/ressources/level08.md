$ ls -l
total 16
-rwsr-s---+ 1 flag08 level08 8617 Mar  5  2016 level08
-rw-------  1 flag08 flag08    26 Mar  5  2016 token

$ ./level08
./level08 [file to read]

$ ./level08 token
You may not access 'token'

$ strings level08
[...]
token
You may not access '%s'
[...]

A Check against "token", let's verify with ltrace:
$ ltrace ./level08 token
__libc_start_main(0x8048554, 2, 0xbffff7d4, 0x80486b0, 0x8048720 <unfinished ...>
strstr("token", "token")                                                                                                                           = "token"
printf("You may not access '%s'\n", "token"You may not access 'token'
)                                                                                                       = 27
exit(1 <unfinished ...>
+++ exited (status 1) +++

The executable opens the file passed as argument, then reads its content and prints it to the standard output but it call strstr against "token"

Create a symbolic link, without token in it and read it:
$ ln -s ~/token /tmp/my_file
$ ./level08 /tmp/my_file
quif5eloekouj29ke0vouxean

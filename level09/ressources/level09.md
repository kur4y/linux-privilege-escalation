$ cat token
f4kmm6p|=pnDBDu{

The token looks like crypted and it dont work as passwd for flag09

Some tests:
$ ./level09
You need to provied only one arg.

$ ./level09 token
tpmhr

$ ./level09 blabla
bmcepf

'level09' exec encrypt the string passed as arg by adding to each character its own index

Test with token:
$ ./level09 'f4kmm6p|=pnDBDu{'
f5mpq;vEyxONQ

$ su flag09
Password:
su: Authentication failure

Simple script that will reverse the encrypted file by subtract to each character its own index:

***
import sys

hash = sys.argv[1]
decrypted_hash = ""
for i in range(0, len(hash)):
    decrypted_hash = decrypted_hash + chr(ord(hash[i]) - i)
print(decrypted_hash)
***

$ ./script.py $(cat token)
f3iji1ju5yuevaus41q1afiuq

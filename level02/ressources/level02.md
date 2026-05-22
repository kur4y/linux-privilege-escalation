$ ls -la
----r--r-- 1 flag02  level02 8302 Aug 30  2015 level02.pcap

Download on local machine with scp command:
$ scp -P 4242 level02@127.0.0.1:/home/user/level02/level02.pcap .

*
.pcap files are data files created using the program and they contain the packet data of a network. These files are mainly used in analyzing the network characteristics of a certain data.
*

1. -> cloudshark
2. Upload .pcap file
3. --> Analysis Tools > Follow Stream
...
Password: 
ft_wandr...NDRel.L0L
....

4. --> Hex Dump:
In the ascii-table, the 7f is DEL, so we have to delete one previous character par 7f.

$ su flag02
password: ft_waNDReL0L
$ getflag

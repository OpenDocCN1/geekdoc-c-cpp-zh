```
}
fs = fopen (argv[1], "r");
if (fs == NULL)
{
puts ("Cannot open source file\n");
exit (2);
}
ft = fopen (argv[2], "w");
if (ft == NULL)
{
puts ("Cannot open target file\n");
fclose (fs);
exit (3);
}
if ("argv[3] == 'c' || *argv[3] == 'C')
code();
else
{
if ("argv[3] == 'd' || *argv[3] == 'D')
decode();
else
{
fclose (fs);
fclose (ft);
puts ("Improper usage\n");
exit (4);
```
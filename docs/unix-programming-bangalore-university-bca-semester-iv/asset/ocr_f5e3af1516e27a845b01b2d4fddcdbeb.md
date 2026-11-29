```
ruth   tty21  Sep 12 10:10
pat    tty24  Sep 12 13:07
steve  tty25  Sep 12 13:03
[amrood]$
```

If a command has its output redirected to a file and the file already contains some data, that data will be lost. Consider this example:

```
[amrood]$ echo line 1 > users
[amrood]$ cat users
line 1
[amrood]$
```

You can use >> operator to append the output in an existing file as follows:

```
[amrood]$ echo line 2 >> users
[amrood]$ cat users
line 1
line 2
[amrood]$
```

# Input Redirection

Just as the output of a command can be redirected to a file, so can the input of a command be redirected from a file. As the greater-than character > is used for output redirection, the less-than character < is used to redirect the input to a command.

The commands that normally take their input from standard input can have their input redirected from a file in this manner. For example, to count the number of lines in the file users generated above, you can execute the command as follows:

```
[amrood]$ wc -l users
2 users
[amrood]$
```

Here it produces output 2 lines. You can count the number of lines in the file by redirecting the standard input of the wc command from the file users:

```
[amrood]$ wc < users
2
[amrood]$
```
Displays all the files whose name start with ch and ends with .doc:

```
ch01-1.doc ch010.doc ch02.doc ch03-2.doc
ch04-1.doc ch040.doc ch05.doc ch06-2.doc
ch01-2.doc ch02-1.doc c
```

Here * works as meta character which matches with any character. If you want to display all the files ending with just .doc then you can use following command:

```
[amrood]$ls *.doc
```

# Hidden Files:

An invisible file is one whose first character is the dot or period character (.). UNIX programs (including the shell) use most of these files to store configuration information.

Some common examples of hidden files include the files:

+   * .profile: the Bourne shell ( sh ) initialization script
+   * .kshrc: the Korn shell ( ksh ) initialization script
+   * .cshrc: the C shell ( csh ) initialization script
+   * .rhosts: the remote shell configuration file

To list invisible files, specify the -a option to ls:

```
[amrood]$ ls -a
.  .profile  docs  lib  test_results
..  .rhosts  hosts  pub  users
.emacs  bin  hw1  res.01  work
.exrc  ch07   hw2  res.02
.kshrc ch07.bak  hw3  res.03
[amrood]$
```

+   * Single dot .: This represents current directory.
+   * Double dot ..: This represents parent directory.

Note: I have put stars (*) just to show you the location where you would need to enter the current and new passwords otherwise at your system, it would not show you any character when you would type.
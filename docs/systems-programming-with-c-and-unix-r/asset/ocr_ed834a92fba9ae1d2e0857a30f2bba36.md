```
sh-2.05$ mkdir temp
sh-2.05$ ls
hello.pl  hello.py  hello.sh  temp
sh-2.05$ exit
exit
ahoover@video>
```

In this example, the prompt ahoover@video> is used by the tcsh shell interpreter. Running the program sh starts the Bourne shell, which displays sh-2.05$ as its prompt. Standard shell statements can then be entered with the results displayed interactively. The exit command quits the Bourne shell interpreter, which in the above example returns to the tcsh shell interpreter.

Although scripting languages can be used interactively, they can also be used as programming languages. In this case, a script of statements is written and saved in a file. For example:

```
@filenames=<*>;
$count=@filenames;
if ($count > 5) {
    print "large directory\n";
}
else {
    print "small directory\n";
}
```

This is a Perl script that finds the number of files in the current directory; if the number of files is greater than five, then it reports “large directory”; otherwise, it reports “small directory.” If the above statements are stored in a file named dirsize.pl, then they can be executed as follows:

```
ahoover@video> ls
dirsize.pl hello.pl hello.py hello.sh
ahoover@video> perl < dirsize.pl
Small directory
ahoover@video>
```

Running the script in this manner pipes the statements from the script file into the interpreter. The script can also be executed like this:

```
ahoover@video> perl dirsize.pl
Small directory
ahoover@video>
```
The command line argument to sed in this example says to search for the string “e” and replace it with the string “o”, globally across all occurrences. The sed program can be used with similar commands to insert, append, and delete text; however, the usage just shown is the most common. The awk program is like an advanced version of the cut program; it can be used to parse lines of text, displaying them in the desired format. For example:

```
ahover@video> ls -l
-rw-r--r-- ahover fusion 72 Sep 2 18:05 data2.txt
-rwxr-xr-x ahover fusion 176 Sep 3 15:57 sizes.sh
ahover@video> ls -l | awk '{print $4;}'
72
176
ahover@video>
```

The awk program provides more powerful formatting capabilities than the cut program, similar to those provided by the printf() statement in the C programming language.

From these few examples of shell external programs, it is easy to see the wealth of options available to shell script programmers. A list of dozens of shell external programs is provided in Appendix C. Many of them overlap in what they can accomplish, but the common goal remains the same: save programming time. Once a programmer becomes familiar with a handful of these programs and methods, they can often be a useful tool for repetitive work.

# 9.2.6 Other Features

There are a number of features of Bourne shell programming that were not covered in this section. Features not covered include exit codes, pattern matching (wildcards), exporting variables to other scripts or shells, the case statement, and functions. When combined with the large number of shell external programs available, there are a lot of ways to get tasks accomplished. Collectively they can be thought of as a large set of shortcuts. Individual programmers tend to become familiar with a handful of the available shortcuts, and to use them whenever opportunities arise. It is unlikely that even an advanced shell programmer would ever use all these tools, or even become fluent with the complete syntax of some of the more advanced (e.g., sed and awk). Each shell external program has a man page that can be consulted to find the details of its syntax. The main goal for a programmer is to understand how these programs interact with shell script programming. If a programmer faces performing a repetitive task, it may be
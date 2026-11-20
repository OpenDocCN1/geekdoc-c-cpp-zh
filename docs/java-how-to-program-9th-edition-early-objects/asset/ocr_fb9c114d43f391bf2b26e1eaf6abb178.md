the README.txt file from the Java 2D example that comes with the JDK. In both cases, we specified an absolute path on our computer.

A separator character is used to separate directories and files in the path. On a Windows computer, the separator character is a backslash (\). On a UNIX system, it’s a forward slash (/). Java processes both characters identically in a path name. For example, if we were to use the path

```
c:\Program Files\Java\jdk1.6.0_11\demo\jfc
```

which employs each separator character, Java would still process the path properly. When building Strings that represent path information, use File.separator to obtain the local computer’s proper separator character rather than explicitly using / or \\. This constant returns a String consisting of one character—the proper separator for the system.

> Common Programming Error 17.1
> Using \\ as a directory separator rather than \\\\ in a string literal is a logic error. A single \\ indicates that the \\ followed by the next character represents an escape sequence. Use \\\\ to insert a \\ in a string literal.

# 17.4 Sequential-Access Text Files

Next, we create and manipulate sequential-access files in which records are stored in order by the record-key field. We begin with text files, enabling the reader to quickly create and edit human-readable files. We discuss creating, writing data to, reading data from and updating sequential-access text files. We also include a credit-inquiry program that retrieves specific data from a file.

# 17.4.1 Creating a Sequential-Access Text File

Java imposes no structure on a file—notions such as records do not exist as part of the Java language. Therefore, you must structure files to meet the requirements of your applications. In the following example, we see how to impose a keyed record structure on a file.

The program in Figs. 17.4, 17.5 and 17.8 creates a simple sequential-access file that might be used in an accounts receivable system to keep track of the amounts owed to a company by its credit clients. For each client, the program obtains from the user an account number and the client’s name and balance (i.e., the amount the client owes the company for goods and services received). Each client’s data constitutes a “record” for that client. This application uses the account number as the record key—the file will be created and maintained in account-number order. The program assumes that the user enters the records in account-number order. In a comprehensive accounts receivable system (based on sequential-access files), a sorting capability would be provided so that the user could enter the records in any order. The records would then be sorted and written to the file.

# Class AccountRecord

Class AccountRecord (Fig. 17.4) encapsulates the client record information used by the examples in this chapter. AccountRecord is declared in package com.deitel.ch17 (line 3), so that it can be imported into several of this chapter’s examples for reuse. (Section 8.14 provides information on compiling and using your own packages.) Class AccountRecord contains private instance variables account, firstName, lastName and balance (lines 7–
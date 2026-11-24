# Note

In the previous example and throughout the remainder of this text, commands that you, the user, enter are indicated in boldface.

For Objective-C files, you can choose any name you want; just make sure that the last two characters are .m. This indicates to the compiler that you have an Objective-C program.

After you've entered your program into a file (and we're not showing the edit commands to enter and save your text) and have verified that you have the right tools installed, you can use the LLVM Clang Objective-C compiler, which is called clang, to compile and link your program. This is the general format of the clang command:

![](bbox=[0.04, 0.28, 0.25, 0.3])

```
clang -fobjc-arc files -o program
```

files is the list of files to be compiled. In this example, we have only one such file, and we're calling it main.m. program is the name of the file that will contain the executable if the program compiles without any errors.

We'll call the program prog1; here, then, is the command line to compile your first Objective-C program:

![](bbox=[0.04, 0.44, 0.25, 0.46])

```
$ clang -fobjc-arc main.m -o prog1     Compile main.m & call it prog1
$
```

The return of the command prompt without any messages means that no errors were found in the program. Now you can subsequently execute the program by typing the name prog1 at the command prompt:

```
$ prog1         Execute prog1
sh: prog1: command not found
$
```

This is the result you'll probably get unless you've used Terminal before. The UNIX shell (which is the application running your program) doesn't know where prog1 is located (we don't go into all the details of this here), so you have two options: One is to precede the name of the program with the characters ./ so that the shell knows to look in the current directory for the program to execute. The other is to add the directory in which your programs are stored (or just simply the current directory) to the shell's PATH variable. Let's take the first approach here:

![](bbox=[0.04, 0.79, 0.25, 0.81])

```
$ ./prog1        Execute prog1
2012-09-03 18:48:44.210 prog1[7985:10b] Programming is fun!
$
```

Note that writing and debugging Objective-C programs from the Terminal is a valid approach.

However, it's not a good long-term strategy. If you want to build OS X or iOS applications, there's more to just the executable file that needs to be “packaged” into an application bundle. It's not easy to do that from the Terminal application, and it's one of Xcode's specialties. Therefore, I suggest you
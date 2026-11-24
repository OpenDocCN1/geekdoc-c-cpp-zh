
Reading symbols for shared libraries .. done
(gdb) list main
14
15      return x;
16  }
17
18  int main (void)
19  {
20      struct date today = {10, 11, 2014};
21      int     array[5] = {1, 2, 3, 4, 5};
22      struct date *newdate, foo ();
23      char    *string = "test string";
(gdb) break main           Set breakpoint in main
Breakpoint 1 at 0x1ce8: file p18-5.c, line 20.
(gdb) run                  Start program execution
Starting program: /Users/stevekochan/MySrc/c/a.out
Reading symbols for shared libraries . done

Breakpoint 1, main () at p18-5.c:20
20      struct date today = {10, 11, 2014};
(gdb) step                 Execute line 20
21      int         array[5] = {1, 2, 3, 4, 5};
(gdb) print today
$1 = {
    month = 10,
    day   = 11,
    year  = 2014
}
(gdb) print array          This array hasn't been
initialized yet
$2 = {-1881069176, -1880816132, -1880815740, -1880816132, -
1880846287}
(gdb) step                 Run another line
23      char        *string = "test string";
(gdb) print array          Now try it
$3 = {1, 2, 3, 4, 5}       That's better
(gdb) list 23,28
23      char        *string = "test string";
24      int         i = 3;
25
26      newdate = (struct date *) malloc (sizeof (struct date));
27      newdate->month = 11;
28      newdate->day   = 15;
(gdb) step 5               Execute 5 lines
29      newdate->year = 2014;
(gdb) print string
$4 = 0x1fd4 "test string"

(gdb) print string[1]
$5 = 101 'e'
(gdb) print array[i]			 The program set i to 3
$6 = 4
(gdb) print newdate			 This is a pointer variable
$7 = (struct date *) 0x100140
(gdb) print newdate->month
$8 = 11
(gdb) print newdate->day + i	 Arbitrary C expression
$9 = 18
(gdb) print $7				 Access previous value
$10 = (struct date *) 0x100140
(gdb) info locals			 Show the value of all local
variables =
today =
month = 10,
day = 11,
year = 2014
}
array = {1, 2, 3, 4, 5}
newdate = (struct date *) 0x100140
string = 0x1fd4 "test string"
i = 3
(gdb) break foo			 Put a breakpoint at the start of foo
Breakpoint 2 at 0x1c98: file p18-5.c, line 13.
(gdb) continue				 Continue execution
Continuing.
Breakpoint 2, foo (x={month = 10, day = 11, year = 2014}) at
p18-5.c:13
13	    ++x.day;
(gdb) print today				 Display value of today
No symbol "today" in current context
(gdb) print main::today		 Display value of today from main
$11 = {
month = 10,
day = 11,
year = 2014
}
(gdb) step
15 return x;
(gdb) print x.day
$12 = 12
(gdb) continue
Continuing.
Program exited normally.
(gdb)

Note one feature of `gdb`: After a breakpoint is reached or after single stepping, it lists the line that will be executed next when you resume execution of your program, and not the last executed line. That's why `array` was still not initialized the first time it was displayed. Single stepping one line caused it to be initialized. Also note that declarations that initialize automatic variables are considered executable lines (they actually do cause the compiler to produce executable code).

## Listing and Deleting Breakpoints

Once set, breakpoints remain in a program until `gdb` exits or until you delete them. You can see all the breakpoints that you have set by using the `info break` command, as follows:

```
(gdb) info break
Num Type Disp Enb Address What
1 breakpoint keep y 0x00001c9c in main at p18-5.c:20
2 breakpoint keep y 0x00001c4c in foo at p18-5.c:13
```

You can delete a breakpoint at a particular line with the `clear` command followed by the line number. You can delete a breakpoint at the start of a function by specifying the function's name to the `clear` command instead:

```
(gdb) clear 20 Remove breakpoint from line 20
Deleted breakpoint 1
(gdb) info break
Num Type Disp Enb Address What
2 breakpoint keep y 0x00001c4c in foo at p18-5.c:13
(gdb) clear foo Remove breakpoint on entry into foo
Deleted breakpoint 2
(gdb) info break
No breakpoints or watchpoints.
(gdb)
```

## Getting a Stack Trace

Sometimes, you'll want to know exactly where you are in terms of the hierarchy of function calls when a program gets interrupted. This is useful information when examining a core file. You can take a look at the _call stack_ by using the `backtrace` command, which can be abbreviated as `bt`. The following is an example use of Program 17.5.

```
(gdb) break foo
Breakpoint 1 at 0x1c4c: file p18-5.c, line 13.
```

```
(gdb) run
Starting program: /Users/stevekochan/MySrc/c/a.out
Reading symbols for shared libraries . done

Breakpoint 1, foo (x={month = 10, day = 11, year = 2014}) at
p18-5.c:13
13		++x.day;
(gdb) bt			Print stack trace
#0	foo (x={month = 10, day = 11, year = 2014}) at p18-5.c:13
#1	0x000001d48 in main () at p18-5.c:31
(gdb)
```

When the break is taken on entry to foo(), the backtrace command is entered. The output shows two functions on the call stack: foo() and main(). As you can see, the arguments to the functions are also listed. Various commands (such as up, down, frame, and info args) that are not covered here allow you to work your way around in the stack so that you can more easily examine arguments passed to a particular function or work with its local variables.

## Calling Functions and Setting Arrays and Structures

You can use function calls in gdb expressions as follows:

![](img/53cbcce157d8fbfeb3d05bfec667ca97_465_0.png)

```
(gdb) print foo(*newdate) 	 Call foo with date structure pointed to by newdate
$13 = {
	month = 11,
	day = 16,
	year = 2014
}
(gdb)
```

Here, the function foo() is as defined in Program 17.5.

You can assign values to an array or structure by listing them inside a set of curly braces, as follows:

![](img/53cbcce157d8fbfeb3d05bfec667ca97_465_1.png)

```
(gdb) print array
$14 = {1, 2, 3, 4, 5}
(gdb) set var array = {100, 200}
(gdb) print array
$15 = {100, 200, 0, 0} 	 Unspecified values set to zero
(gdb) print today
$16 = {
	month = 10,
	day = 11,
	year = 2014
}
(gdb) set var today={8, 8, 2014}
(gdb) print today
$17 = {
  month = 8,
  day = 8,
  year = 2014
}
(gdb)
```

## Getting Help with gdb Commands

You can use the built-in help command to get information about various commands or types of commands (called classes by gdb).

The command help, without any arguments, lists all the available classes:

```
(gdb) help
List of classes of commands:

aliases -- Aliases of other commands
breakpoints -- Making program stop at certain points
data -- Examining data
files -- Specifying and examining files
internals -- Maintenance commands
obscure -- Obscure features
running -- Running the program
stack -- Examining the stack
status -- Status inquiries
support -- Support facilities
tracepoints -- Tracing of program execution without stopping the program
user-defined -- User-defined commands
```

Type "help" followed by a class name for a list of commands in that class.

Type "help" followed by command name for full documentation.

Command name abbreviations are allowed if unambiguous.

Now, you can give the help command one of those listed classes, as follows:

```
(gdb) help breakpoints
Making program stop at certain points.

List of commands:
```

- awatch -- Set a watchpoint for an expression
- break -- Set breakpoint at specified line or function
- catch -- Set catchpoints to catch events
- clear -- Clear breakpoint at specified line or function
- commands -- Set commands to be executed when a breakpoint is hit
- condition -- Specify breakpoint number N to break only if COND is true
- delete -- Delete some breakpoints or auto-display expressions
- disable -- Disable some breakpoints
- enable -- Enable some breakpoints
- future-break -- Set breakpoint at expression
- hbreak -- Set a hardware assisted breakpoint
- ignore -- Set ignore-count of breakpoint number N to COUNT
- rbreak -- Set a breakpoint for all functions matching REGEXP
- rwatch -- Set a read watchpoint for an expression
- save-breakpoints -- Save current breakpoint definitions as a script
- set exception-catch-type-regexp -
    Set a regexp to match against the exception type of a caught object
- set exception-throw-type-regexp -
    Set a regexp to match against the exception type of a thrown object
- show exception-catch-type-regexp -
    Show a regexp to match against the exception type of a caught object
- show exception-throw-type-regexp -
    Show a regexp to match against the exception type of a thrown object
- tbreak -- Set a temporary breakpoint
- tcatch -- Set temporary catchpoints to catch events
- thbreak -- Set a temporary hardware assisted breakpoint
- watch -- Set a watchpoint for an expression

Type "help" followed by command name for full documentation. Command name abbreviations are allowed if unambiguous. (gdb)

Alternatively, you can specify a command, such as one from the previous list:

```
(gdb) help break
Set breakpoint at specified line or function.
Argument may be line number, function name, or "*" and an address.
If line number is specified, break at start of code for that line.
```

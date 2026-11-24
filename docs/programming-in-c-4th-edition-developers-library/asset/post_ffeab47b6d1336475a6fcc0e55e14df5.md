
```c
#include <stdio.h>

int main (void)
{
    const int data[5] = {1, 2, 3, 4, 5};
    int i, sum;

    for (i = 0; i >= 0; ++i)
        sum += data[i];

    printf ("sum = %i\n", sum);

    return 0;
}
```

$ gcc -g p18.4.c   Recompile with debugging information for gdb
$ gdb a.out   Start up gdb on the executable file
GNU gdb 5.3-20030128 (Apple version gdb-309) (Thu Dec 4 15:41:30 GMT 2003)
Copyright 2003 Free Software Foundation, Inc.
GDB is free software, covered by the GNU General Public License, and you are
welcome to change it and/or distribute copies of it under certain conditions.
Type "show copying" to see the conditions.
There is absolutely no warranty for GDB. Type "show warranty" for details.
This GDB was configured as "powerpc-apple-darwin".
Reading symbols for shared libraries .. done

(gdb) run
Starting program: /Users/stevekochan/MySrc/c/a.out
Reading symbols for shared libraries . done

Program received signal EXC_BAD_ACCESS, Could not access memory.
0x00001d7c in main () at p18-4.c:9
9            sum += data[i];
(gdb)

(gdb) list 9
   4      {
   5          const int data[5] = {1, 2, 3, 4, 5};
   6          int i, sum;
   7
   8          for (i = 0; i >= 0; ++i)
   9              sum += data[i];
  10
  11         printf ("sum = %i\n", sum);
  12
  13         return 0;
(gdb)

(gdb) print data                                      Show the contents of the data array
$3 = {1, 2, 3, 4, 5}
(gdb) print data[0]                                   Show the value of the first element
$4 = 1

(gdb) quit
The program is running. Exit anyway? (y or n) y
$

(gdb) set var i=5
(gdb) print i
$1 = 5
(gdb) set var i=i*2       You can write any valid expression
(gdb) print i
$2 = 10
(gdb) set var i=$1+20     You can use so-called "convenience variables"
(gdb) print i
$3 = 25

(gdb) print main::i                   Display contents of i in main
$4 = 25
(gdb) set var main::i=0               Set value of i in main

No symbol "var" in current context.

(gdb) set var i=35           Set i to 3
(gdb) p /x i                 Display i in hexadecimal
$1 = 0x23

(gdb) list foo

Display lines for function foo

(gdb) break 12                                          Set breakpoint on line 12
Breakpoint 1 at 0x1da4: file mod1.c, line 12.
(gdb) break main                                          Set breakpoint at start of main
Breakpoint 2 at 0x1d6c: file mod1.c, line 3.
(gdb) break mod2.c:foo                                    Breakpoint in function foo in file mod2.c
Breakpoint 3 at 0x1dd8: file mod2.c, line 4.

```c
#include <stdio.h>
#include <stdlib.h>

struct date {
    int month;
    int day;
    int year;
};

struct date foo (struct date x)
{
    ++x.day;
    return x;
}

int main (void)
{
    struct date today = {10, 11, 2014};
    int     array[5] = {1, 2, 3, 4, 5};
    struct date *newdate, foo ();
    char    *string = "test string";
    int     i = 3;

    newdate = (struct date *) malloc (sizeof (struct date));
    newdate->month = 11;
    newdate->day = 15;
    newdate->year = 2014;

    today = foo (today);

    free (newdate);

    return 0;
}
```

$ gcc -g p18-5.c
$ gdb a.out
GNU gdb 5.3-20030128 (Apple version gdb-309) (Thu Dec 4 15:41:30 GMT 2003)
Copyright 2003 Free Software Foundation, Inc.
GDB is free software, covered by the GNU General Public License, and you are
welcome to change it and/or distribute copies of it under certain conditions.
Type "show copying" to see the conditions.
There is absolutely no warranty for GDB. Type "show warranty" for details.
This GDB was configured as "powerpc-apple-darwin".
Reading symbols for shared libraries .. done
(gdb) list main
14
15	return x;
16	}
17
18	int main (void)
19	{
20		struct date today = {10, 11, 2014};
21		int array[5] = {1, 2, 3, 4, 5};
22		struct date *newdate, foo ();
23		char *string = "test string";
(gdb) break main
	Set breakpoint in main
Breakpoint 1 at 0x1ce8: file p18-5.c, line 20.
(gdb) run
Starting program execution
Starting program: /Users/stevekochan/MySrc/c/a.out
Reading symbols for shared libraries . done
Breakpoint 1, main () at p18-5.c:20
20	struct date today = {10, 11, 2014};

(gdb) step                      Execute line 20
21              int             array[5] = { 1, 2, 3, 4, 5};
(gdb) print today
$1 = {
  month = 10,
  day = 11,
  year = 2014
}
(gdb) print array                 This array hasn't been initialized yet
$2 = { -1881069176, -1880816132, -1880815740, -1880816132, -1880846287}
(gdb) step                        Run another line
23
(gdb) print array                 *string = "test string";
(gdb) print array                 Now try it
$3 = {1, 2, 3, 4, 5}             That's better
(gdb) list 23,28
23              char            *string = "test string";
24              int             i = 3;
25

26              newdate = (struct date *) malloc (sizeof (struct date));
27              newdate->month = 11;
28              newdate->day = 15;
(gdb) step 5                      Execute 5 lines
29              newdate->year = 2014;
(gdb) print string
$4 = 0x1fd4 "test string"
(gdb) print string[1]
$5 = 101 'e'

(gdb) print array[i]                   The program set i to 3
$6 = 4
(gdb) print newdate                    This is a pointer variable
$7 = (struct date *) 0x100140
(gdb) print newdate->month
$8 = 11
(gdb) print newdate->day + i           Arbitrary C expression
$9 = 18
(gdb) print $7                         Access previous value
$10 = (struct date *) 0x100140
(gdb) info locals                      Show the value of all local variables
today = {
    month = 10,
    day = 11,
    year = 2014
}
array = {1, 2, 3, 4, 5}
newdate = (struct date *) 0x100140
string = 0x1fd4 "test string"
i = 3
(gdb) break foo                        Put a breakpoint at the start of foo
Breakpoint 2 at 0x1c98: file p18-5.c, line 13.
(gdb) continue                         Continue execution
Continuing.

Breakpoint 2, foo (x={month = 10, day = 11, year = 2014}) at p18-5.c:13
13              ++x.day; 0x8e in foo:25: {
(gdb) print today                      Display value of today
No symbol "today" in current context
(gdb) print main::today                Display value of today from main
$11 = {
    month = 10,
    day = 11,
    year = 2014
}
(gdb) step
15              return x;
(gdb) print x.day
$12 = 12
(gdb) continue
Continuing.
Program exited normally.
(gdb)

| Num | Type | Disp | Enb | Address | What |
| --- | ---- | ---- | --- | ------- | ---- |
| 1 | breakpoint | keep | y | 0x000001c9c | in main at p18-5.c:20 |
| 2 | breakpoint | keep | y | 0x000001c4c | in foo at p18-5.c:13 |

(gdb) clear 20       Remove breakpoint from line 20
Deleted breakpoint 1
(gdb) info break
Num Type         Disp Enb Address    What
2 breakpoint     keep y   0x00001c4c in foo at p18-5.c:13
(gdb) clear foo      Remove breakpoint on entry into foo
Deleted breakpoint 2
(gdb) info break
No breakpoints or watchpoints.
(gdb)

(gdb) break foo
Breakpoint 1 at 0x1c4c: file p18-5.c, line 13.
(gdb) run
Starting program: /Users/stevekochan/MySrc/c/a.out
Reading symbols for shared libraries . done

Breakpoint 1, foo (x={month = 10, day = 11, year = 2014}) at p18-5.c:13
13      ++x.day;
(gdb) bt           Print stack trace
#0  foo (x={month = 10, day = 11, year = 2014}) at p18-5.c:13
#1  0x00001d48 in main () at p18-5.c:31
(gdb)

(gdb) print foo(*newdate) Call foo with date structure pointed by newdate
$13 = {
month = 11,
day = 16,
year = 2014
}
(gdb)

(gdb) print array
$14 = {1, 2, 3, 4, 5}
(gdb) set var array = {100, 200}
(gdb) print array
$15 = {100, 200, 0, 0}        Unspecified values set to zero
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

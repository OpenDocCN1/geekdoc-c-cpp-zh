```
>> dbstop testifelse 6
>> testifelse(-2)
5
 disp('In middle of range')
K>> x
x =
-2
-2 < x
K0> 3 < x
ans =
0
K0> 3 < x < 6
ans =
1
K0> dbcont
In middle of range
end
>>
```

By typing the expressions 3 < x and then 3 < x < 6 we can determine that the expression 3 < x will return either 0 or 1. Both 0 and 1 are less than 6, so the expression will always be true, regardless of the value of x! Once in the debug mode, instead of using dbcont to continue the execution, dbstep can be used to step through the rest of the code one line at a time.

Breakpoints can also be set and cleared through the Editor. When a file is open in the Editor, in between the line numbers on the left and the lines of code is a thin gray strip which is the breakpoint alley. In this, there are underscores marks next to the executable lines of code (as opposed to comments, for example). Clicking the mouse in the alley next to a line will create a breakpoint at that line (and then clicking on the red dot that indicates a breakpoint will clear it).

# PRACTICE 6.7

The following script is bad code in several ways. Use checkcode first to check it for potential problems, and then use the techniques described in this section to set breakpoints and check values of variables.

```
debugthis.m
for i = 1:5
  i = 3;
  disp(i)
end
for j = 2:4
  vec(j) = j
end
```
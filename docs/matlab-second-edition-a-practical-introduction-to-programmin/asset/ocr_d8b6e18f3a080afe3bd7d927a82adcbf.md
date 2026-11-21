execution, and dbquit can be used to quit the debug mode. Note that the prompt becomes K>> in debug mode.

```
>> dbstop testifelse 5
>> testifelse(-2)
5
K>> disp('In middle of range')
x =
= -2

K>> 3 < x
ans =
0

K>> 3 < x < 6
ans =
1

K>> dbcont
In middle of range
end
>>
```

By typing the expressions 3 < x and then 3 < x < 6, we can determine that the expression 3 < x will return either 0 or 1. Both 0 and 1 are less than 6, so the expression will always be true, regardless of the value of x!

# 6.5.4 Function stubs

Another common debugging technique that is used when there is a script main program that calls many functions is to use function stubs. A function stub is a place holder, used so that the script will work even though that particular function hasn't been written yet. For example, a programmer might start with a script main program that consists of calls to three functions that accomplish all of the tasks.

```
mainscript.m
% This program gets values for x and y, and
% calculates and prints z
[x, y] = getvals;
z = calcz(x,y);
printall(x,y,z)
```

The three functions have not yet been executed, however, so function stubs are put in place so that the script can be executed and tested. The function stubs consist of the proper function headers, followed by a simulation of what the
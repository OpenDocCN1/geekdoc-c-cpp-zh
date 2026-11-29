Assuming an average of 3 machine code instructions for every source code statement gives a 66% chance (ignoring the issue of sequence points within the statement) of a C statement being partially executed when a signal occurs.

# C++

> > *When the processing of the abstract machine is interrupted by receipt of a signal, the value of any objects with type other than volatile sig_atomic_t are unspecified, and the value of any object not of volatile sig_atomic_t that is modified by the handler becomes undefined.* [1.9p9]

This additional wording closely follows that given in the description of the signal function in the library clause of the C Standard.

# Common Implementations

To improve performance modern processors hold a pipeline of instructions at various stages of completion. On some such processors, a signal is not processed until the pipeline has completed executing all of the instructions it contained when the signal was first received. For such processors it might not even be possible to associate a signal with a given, previous sequence point. Roberts[1991] and Gehani[1988] describe various implementation and application issues associated with signal handling.

processor pipeline

# Coding Guidelines

Because a signal handler does not have any knowledge of where a signal is likely to be raised, it cannot assume anything about the values of objects it references. Through knowledge of the source code and the host environment, a developer may be able to narrow down the locations where certain signals might be expected to be raised. Because it is not possible to say anything with certainty and the difficulty of performing automatic checking a guideline review recommendation is made.

Rev. 191.1

> > When designing and implementing programs that operate in the presence of signals no assumptions shall be made about the values of objects modified by statements in the vicinity of the flow of control where a caught signal could be raised.

# Example

In the following:

```
~~~c
1  #include <signal.h>
2  #include <stdio.h>
3
4  extern volatile sig_atomic_t flag;
5  extern double value,
6                 A, B;
7
8  void sig_handler(int sig_number)
9  {
10   if (flag == 1)
11     printf("Need not be after A / B\n");
12 }
13
14 void f(void)
15 {
16   signal(SIGFPE, sig_handler);
17
18   flag = 0;
19   value = A / B;
20   flag = 1;
21 }
~~~
```
For instance, you have several steps that must be performed in their entirety or not at all. The way to do this is

```
val = setbreakintr(0)
...
(critical code) ...
(void) setbreakintr(val)
```

The first line stores in val the current break-key processing mode and then sets the mode to break-key suspension. The critical code then runs. If the user presses Break during the execution of the critical code, that will be ignored. Finally, the code restores the previous break-key processing mode.

# Break-key polling

In coding large, interactive systems, you may wish to adopt the break-key polling style of coding rather than interrupt-on-break. In this alternative style of coding, you turn off interrupt-on-break:

```
val = setbreakintr(0)
```

and, from then on in your code, wherever you are willing to interrupt your code, you ask (poll) whether the break key has been pressed:

```
if (breakkey()) {
...
}
...
```

In this style of coding, you must decide where and when you are going to reset the break key, because once the break key has been pressed, breakkey() will continue to return 1 every time it is called. To reset the break key, code:

```
breakkeyreset()
```

You can also adopt a mixed style of coding, using interrupt-on-break in some places and polling in others. Function querybreakintr() can then be used to determine the current mode.

# Conformability

```
setbreakintr(val):
    val:  1 x 1
    result:  1 x 1

querybreakintr(), breakkey():
    result:  1 x 1

breakkeyreset():
    result:  void
```
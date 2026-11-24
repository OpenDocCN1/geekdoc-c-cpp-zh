earlier assignment

```
*ip = 7;
```

changed the value pointed to by ip, but this more recent assignment ip = &j;

has changed what variable ip points to. It's true that “what ip points to” has changed, but this time, it has changed for a different reason. Neither i (which is still 7) nor j (which is still 3) has changed. (What has changed is ip’s value.) If we again call

```
printf("%d\n", *ip);
```

this time it will print 3.

We can also assign pointer values to other pointer variables. If we declare a second pointer variable:

```
int *ip2;
```

then we can say

```
ip2 = ip;
```

Now ip2 points where ip does; we’ve essentially made a “copy” of the arrow:

![](bbox=[0.03, 0.72, 0.27, 0.95])
Now, if we set ip to point back to i again: ip = &i;
the two arrows point to different places:

![](bbox=[0.05, 0.12, 0.28, 0.36])

We can now see that the two assignments
ip2 = ip;
and
*ip2 = *ip;

do two very different things. The first would make ip2 again point to where ip points (in other words, back to i again). The second would store, at the location pointed to by ip2, a copy of the value pointed to by ip; in other words (if ip and ip2 still point to i and j respectively) it would set j to i's value, or 7.

It's important to keep very clear in your mind the distinction between *a pointer* and *what it points to*. You can't mix them. You can't “set ip to 5” by writing something like

```
ip = 5; /* WRONG */
```
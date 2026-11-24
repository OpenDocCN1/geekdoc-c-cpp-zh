```
Initial value
while (execution condition)
{
statement set 1;
if(condition) continue;
statement set 2;
}
```

![](bbox=[0.453, 0.093, 0.765, 0.305])

> "Increment" of a while loop can be in either statement set 1 or statement set 2

# Figure 5.97: Continue in while loops.

```
do
{
statement set 1;
if(condition) continue;
statement set 2;
}while(execution condition);
```

![](bbox=[0.453, 0.385, 0.765, 0.575])

> "Increment" of a do-while loop can be in either statement set 1 or statement set 2

# Figure 5.98: Continue in do-while loops.

Now let us take a look at the program implementation of the “partial sum” problem shown in Figure 5.99. It is worth noting that i++ is executed in a for loop regardless of execution of continue. However, whether continue is executed affects the execution of i++ in a while loop, thus the logic of the program is imperfect. Readers can try to revise it on their own.

# 5.10 Free jump mechanism

# 5.10.1 Concept of free jump

One day, Mr. Brown went to the new campus of another university in his city for the first time to join a seminar. He drove across the gate and was about to ask a passerby about the direction. However, a sign showing the route was on the roadside.
```
switch ( score/10 )
{
    case 10:
    case 9: printf("%d----\n", score); break;
    case 8: printf("%d----\n", score); break;
    case 7: printf("%d----\n", score); break;
    case 6: printf("%d----\n", score); break;
    case 5: printf("%d----\n", score); break;
    case 4:
    case 3:
    case 2:
    case 1:
    case 0: printf("%d----\n", score); break;
    default: printf("Input error\n");
}
```

# Example 5.7 Convert if statements into switch statement

Rewrite the following statements using switch statement (a is an integer).

```
if ( a<5 ) && (a>=0)
{
    if (a>2)
    {
        if (a<4)
            x=1;
        else x=2;
    }
    else x=3;
}
```

# [Analysis]

# 1. Program analysis

We want to use the switch statement to show what the value of x is given various values of a, so we should find the relation between a and x first. The given statements have poor readability, therefore, it is better to use a coordinate system and make a relation table of a and x as shown in figure 5.31. It is easier to write switch statements in this way.

![](bbox=[0.11, 0.67, 0.35, 0.78])

| a | x |
|---|---|
| 0 | 3 |
| 1 | 3 |
| 2 | 3 |
| 3 | 1 |
| 4 | 2 |

Figure 5.31: Relation between a and x.

# 2. Program implementation

```
switch ( a)
{
    case 0:
```
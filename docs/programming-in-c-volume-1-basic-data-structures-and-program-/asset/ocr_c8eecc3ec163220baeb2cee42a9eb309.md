```
switch ( score/10 )
{
    case 10:
    case 9: printf("%d----\\A\n", score); break;
    case 8: printf("%d----\\B\n", score); break;
    case 7: printf("%d----\\C\n", score); break;
    case 6: printf("%d----\\D\n", score); break;
    case 5:
    case 4:
    case 3:
    case 2:
    case 1:
    case 0: printf("%d----\\E\n", score); break;
    default: printf("Input error\n");
}
```

# Note:

(1) The result of score/10 is integer as score is integer.

(2) When score = 100, score/10 = 10, the program jumps to the branch case 10. Because there is no statement in this branch, the program executes the statement below, namely printf ("%d----\A", score) as per grammar of switch statement. The program jumps out of the switch when a break is encountered.

(3) The program works similarly for the case score < 60.

# 3. Testing and refinement

Based on data characteristics of this problem, we can design the following test cases as shown in Figure 5.30.

| score | score/10 |
|---|---|
| >=110 | default |
| 100<=score<110 | default |
| 100 | 10 |
| 90<= score<100 | 9 |
| 80<= score<90 | 8 |
| 70<= score<80 | 7 |
| 60<= score<70 | 6 |
| 0<= score<60 | 5/4/3/2/0 |
| score<0 | default |

Figure 5.30: Test cases of grade conversion problem.

When using these test cases to verify the result, we found an error: when 100 < score < 110, score/10 = 10, and the program outputs "A".

# 4. Refined program

Part of the refined program is given below:

```
scanf("%d", &score);
if (score>100 && score<110) score=110;//Treat numbers between 100 and 110 as 110
```
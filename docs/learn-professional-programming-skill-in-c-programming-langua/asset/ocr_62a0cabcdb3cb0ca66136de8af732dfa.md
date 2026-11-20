```
{
Body of Loop-n
}
Body of Loop3
}
Body of Loop2
}
Body of Loop1
}
```

For example, if we have two for loops then we can nest them as described below:

```
for(Start_Expression1; Test_Expression1; Count_Expression1)
{
for(Start_Expression2; Test_Expression2; Count_Expression2)
{
Body of inner loop
}
Body of outer loop
}
```

# Program # 18

| | Output |
|---|---|
| #include<iostream> | i j |
| #include<conio.h> | 1 0 |
| using namespace std; | 1 1 |
| int main() | 1 2 |
| { | 2 0 |
| int i, j; | 2 1 |
| for(i = 1; i <= 3; i++) | 2 2 |
| { | 3 0 |
| for(j = 0; j <= 2; j++) | 3 1 |
| { | 3 2 |
| cout<<i<<""<<j<<"\n"; | |
| } | |
| getch(); | |
| return 0; | |
| } | |
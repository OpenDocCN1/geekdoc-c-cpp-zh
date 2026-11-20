```
int main () {
int i = 10;
int j = 20;
switch(i) {
case 10:
printf("the value of i evaluated in outer switch: %d\n",i);
case 20:
switch(j) {
case 20:
printf("The value of j evaluated in nested switch: %d\n",j);
}
}
printf("Exact value of i is : %d\n", i );
printf("Exact value of j is : %d\n", j );
return 0;
}
```

Output:

![](bbox=[0.26, 0.69, 0.73, 0.76])

# 4.4: If-Else vs. Switch Conditions

**There is a resemblance between if-else and switch**

For both if-else and switch statements serve as decision-making statements in the program. The term "decision-making
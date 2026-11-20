2. In the switch situation, the break statement is not required. If no breakpoint is detected in the instance, all of the cases that are present following the matched case will be performed. A C switch statement's state transition is referred to as a fall-through state transition.

3. In the switch statement, the case values could only be utilized within the switch clause.

4. Integer or character constants must be used as the case value in the first place.

Please use the following examples to help you better grasp what I'm saying. We are in work with the assumption that the following variables exist:

```
int x,y,z;
char a,b;
float f;
```

| Valid Switch | Invalid Switch | Valid Case | Invalid Case |
|---|---|---|---|
| switch(x) | switch(f) | case 3; | case 2.5; |
| switch(func(x, y)) | - | case 'x'>'y'; | case 1,2,3; |
| switch(x>y) | switch(x+2.5) | case 'a'; | case x; |
| switch(a+b-2) | - | case 1+2; | case x+2; |

# The Operation of the Switch Case

It is first necessary to evaluate the integer phrase supplied in the switch statement. This amount is equivalent one by one to the fixed values that have been provided in each of the circumstances. If a match is discovered, then all of the statements stated in that case, as well as all of the cases that follow that case, along with the default declaration, are performed. There can be no two situations with the same values. If the selected case includes a debugging tool, then
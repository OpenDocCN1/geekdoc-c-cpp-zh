+   • Modulus Equals to the Assignment Operator: It finds the modulus of the left and right operand and stores the value in the left operand.

+   • Example: a %= b means (a = a%b)

Given below is a program to have more clarity:10

```
int a = 10;
int b = 5;
a += b; //1
Console.WriteLine(a);
a -= b; //2
Console.WriteLine(a);
a /= b; //3
Console.WriteLine(a);
a *= b; //4
Console.WriteLine(a);
a %= b; //5
Console.WriteLine(a);
```

+   • Output:

The first value will return 15, i.e., a = a + b.
The second operator will return 10, i.e., a = a-b.
The third operator will return 2, i.e., a /=b.
The fourth operator will return 50, i.e., a = a*b.
The fifth operator will return 0, i.e., a = a%b.
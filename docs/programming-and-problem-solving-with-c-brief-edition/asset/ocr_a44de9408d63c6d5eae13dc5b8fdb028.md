```
{
   cin >> angleB >> angleC;
   if (IsTriangle(angleA, angleB, angleC))
      cout << "The 3 angles form a valid triangle." << endl;
   else
   {
      cout << "The 3 angles do not form a triangle." << endl;
      cout << "Enter 3 angles: ";
      cin >> angleA;
   }
   return 0;
}
//**********************************************************
```

```
bool IsTriangle(float angle1, float angle2, float angle3)
{
   return (fabs(angle1 + angle2 + angle3 - 180.0) < 0.0000001);
}
```

Here is the output:

![](bbox=[0.21, 0.47, 0.96, 0.71])

In the main function of the Triangle program, the If statement is much easier to understand with the function call than it would be if the entire condition were coded directly. When a conditional test is at all complicated, a Boolean function is in order.
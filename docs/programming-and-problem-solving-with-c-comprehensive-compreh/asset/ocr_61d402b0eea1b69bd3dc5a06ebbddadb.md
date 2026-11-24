lowercase letters, and the compiler will not recognize them if you capitalize them differently.

# F.4 Formatting Lines and Expressions

C++ allows you to break a long statement in the middle and continue onto the next line. (However, you cannot split a line in the middle of an identifier, a literal constant, or a string.) When you must split a line, it's important to choose a breaking point that is logical and readable. Compare the readability of the following code fragments:

```
cout << "For a radius of " << radius << " the diameter of the cir"
cout << "cle is " << diameter << endl;
cout << "For a radius of " << radius
<< " the diameter of the circle is " << diameter << endl;
```

When you must split an expression across multiple lines, try to end each line with an operator. Also, try to take advantage of any repeating patterns in the expression.

```
meanOfMaxima = (Maximum(set1Value1, set1Value2, set1Value3) +
Maximum(set2Value1, set2Value2, set2Value3) +
Maximum(set3Value1, set3Value2, set3Value3)) / 3.0;
```

When writing expressions, also keep in mind that spaces improve readability. Usually you should include one space on either side of the = operator and most other operators. Occasionally, spaces are left out to emphasize the order in which operations are performed. Here are some examples:

```
if (x > y > yz)
    maximum = x + y;
else
    maximum = y + z;
hypotenuese = sqrt(a*a + b*b);
```

# F.5 Indentation

The purpose of indenting statements in a program is to provide visual cues to the reader and to make the program easier to debug. When a program is properly indented, the way the statements are grouped is immediately obvious. Compare the following program fragments:

```
while (count <= 10)
{
cin >> num;
if (num == 0)
{
count++;
num = 1;
}
cout << num << endl;
cout << count << endl;
}
```

```
while (count <= 10)
{
    cin >> num;
    if (num == 0)
    {
        count++;
        num = 1;
    }
    cout << num << endl;
    cout << count << endl;
}
```
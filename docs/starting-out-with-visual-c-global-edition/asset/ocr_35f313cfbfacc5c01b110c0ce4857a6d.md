For example, the strings "Joe" and "joe" are not equal because the case of the first character is different in each. You can pass the Boolean value true as an optional third argument to the String.Compare method if you want it to perform a case insensitive comparison. Here is an example:

```
1 string str1 = "JOE";
2 string str2 = "joe";
3
4 if (String.Compare(str1, str2, true) == 0)
5 {
6     MessageBox.Show(str1 + " and " + str2 + " are equal.");
7 }
8 else
9 {
10    MessageBox.Show(str1 + " and " + str2 + " are NOT equal.");
11 }
```

Notice that the if statement in line 4 passes true as the third argument to the String.Compare method. This specifies that we want a case insensitive comparison. As a result, the method will return 0 and the statement in line 6 will display JOE and joe are equal.

# Checkpoint

4.20 If the following code were part of a complete program, what would it display?

```
if (String.Compare("z", "a") < 0)
{
    MessageBox.Show("z is less than a.");
}
else
{
    MessageBox.Show("z is not less than a.");
}
```

4.21 If the following code were part of a complete program, what would it display?

```
string s1 = "New York";
string s2 = "Boston";
if (String.Compare(s1, s2) > 0)
{
    MessageBox.Show(s2);
    MessageBox.Show(s1);
}
else
{
    MessageBox.Show(s1);
    MessageBox.Show(s2);
}
```

# 4.7 Preventing Data Conversion Exceptions with the TryParse Methods

CONCEPT: Exceptions should be prevented when possible. You can use the TryParse methods to prevent exceptions as a result of the user entering invalid data.

In Chapter 3, you learned that the Parse methods throw an exception when you try to use them to convert nonnumeric data to a numeric data type. If you use one of the Parse
# Programming Tip 3.4

# Avoid Duplication in Branches

Look to see whether you duplicate code in each branch. If so, move it out of the if statement. Here is an example of such duplication:

```
if (Floor > 13)
{
    actual_floor = floor - 1;
    cout << "Actual Floor: " << actual_floor << endl;
}
else
{
    actual_floor = floor;
    cout << "Actual Floor: " << actual_floor << endl;
}
```

The output statement is exactly the same in both branches. This is not an error—the program will run correctly. However, you can simplify the program by moving the duplicated statement, like this:

```
if (Floor > 13)
{
    actual_floor = floor - 1;
}
else
{
    actual_floor = floor;
}
cout << "Actual Floor: " << actual_floor << endl;
```

Removing duplication is particularly important when programs are maintained for a long time. When there are two sets of statements with the same effect, it can easily happen that a programmer modifies one set but not the other.

# 3.2 Comparing Numbers and Strings

Relational operators (< <= > >= == !=) are used to compare numbers and strings.

Every if statement contains a condition. In many cases, the condition involves comparing two values. For example, in the previous examples we tested Floor > 13. The comparison > is called a relational operator. C++ has six relational operators (see Table 1). As you can see, only two C++ relational operators (> and <) look as you would expect from the mathematical notation. Computer keyboards do not have keys for ≥, ≤, or ≠, but the >= , <= , and != operators are easy to remember because they look similar. The == operator is initially confusing to most newcomers to C++. In C++, == already has a meaning, namely assignment.

![](bbox=[0.56, 0.645, 0.89, 0.845])

In C++, you use a relational operator to check whether one value is greater than another.
Be careful if you utilize this feature of the assignment operator. We pointed out in an earlier section of the notes the common mistake of accidentally substituting the assignment operator (=) when you meant to use the equal comparison operator (==), like the following example:

```
if (x = 1)
cout << "Will always happen!" << endl;
```

This mistake can be avoided if you practice a simple technique whenever you write an equal comparison:

*When comparing a variable to a constant value, always write the constant value first.*

```
if (1 = x)
cout << "Syntax error!!" << endl;
```

This version of the comparison will cause a syntax error from the compiler, whereas the previous version will not cause a syntax error and produce an error in logic at program runtime.
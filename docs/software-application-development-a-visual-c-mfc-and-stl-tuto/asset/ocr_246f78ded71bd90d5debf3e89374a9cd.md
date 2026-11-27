```
x_vec[1] = 1; // initial guess
break;
default:
    cout << "\n MyMathProblem(), incorrect problem_type value.\n";
    valid = 0;
    break;
}
if(valid != 0)
{
    // Newton's Method to determine x that satisfied F(x) = 0.
    //ProbObj.newt(x_vec, n, &check, funcv);
    ProbObj.newt(x_vec, n, &check);
    cout << "\n MyMathProblem(), x_vec: \n";
    ProbObj.printVector(x_vec,n);
}
// FREE MEMORY
if(x_vec != NULL)
{
    delete [ ] x_vec;
    x_vec = NULL;
}
return valid;
}
```

```
// Assert coded manually as a fn.
int AssertManualFn(bool expr, char *file_name, int line)
{
    // Check truth of expr.
    if(!(expr))
    {
        // Print a msg to user
        PrintAssertMsg(file_name, line);
        // Native code generation for the fn.
        __asm(int 3);
    }
    return 0;
}
```

```
void PrintAssertMsg(char *file_name, int line)
{
    FILE *ofp = NULL; // outfile pointer
    // Print msg. to user
    printf("\n PrintAssertMsg()\n Assertion failed:\n File = %s\n Line = %d\n", file_name, line);
    // Open file for writing
    ofp = fopen("assert_log.txt", "w*");
    // Warn if file could not be opened
    if(ofp == NULL)
    {
        cerr << "PrintAssertMsg(): WARNING! 'assert_log.txt' file could not be opened\n";
        cout << "\a"; // sound the alarm
    }
}
```
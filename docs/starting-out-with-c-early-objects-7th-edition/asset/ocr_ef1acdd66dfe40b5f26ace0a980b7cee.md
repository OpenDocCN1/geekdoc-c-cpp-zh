In Program 6.21 `numVar` is defined and initialized to 0 in line 23. It is incremented in line 26 once each time the `someStatic` function is called, and because it is a static variable, it retains its value between calls. You might think that every time the function is called, `numVar` would be reinitialized to 0. But this does not happen because a variable is only initialized when it is first created, and static variables are created only once at the start of the running of the program. If we had not initialized `numVar`, it would automatically have been initialized to 0 because numeric static local variables, like global variables, are initialized to 0 if the programmer does not initialize them.

# Checkpoint

6.16 What is the difference between a static local variable and a global variable?
6.17 What is the output of the following program?

```
Function declaration
using namespace std;
// Function prototype
int main(void)
{
    int num_var = 10;
    some_func();
    some_func();
    some_func();
    return 0;
}
// definition of function somefunc
void somefunc(void)
{
    static int var = 30;
    var = var * 30;
    cout << var << endl;
}
```

6.18 What is the output of the following program?

```
Function declaration
using namespace std;
```
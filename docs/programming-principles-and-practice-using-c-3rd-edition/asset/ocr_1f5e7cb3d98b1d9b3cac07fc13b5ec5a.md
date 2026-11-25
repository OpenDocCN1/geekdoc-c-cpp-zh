# 4.5.3 Error reporting

Let’s consider a slightly different question: Once you have checked a set of arguments and found an error, what should you do? Sometimes you can return an “error value.” For example:

```
char ask_user(string question)
// ask user for a yes-or-no answer;
// return 'b' to indicate a bad answer (i.e., not yes or no)
{
    cout << question << "? (yes or no)";
    string answer;
    cin >> answer;
    if (answer=="y" || answer=="yes")
        return 'y';
    if (answer=="n" || answer=="no")
        return 'n';
    return 'b'; // 'b' for "bad answer"
}
```

```
int area(int length, int width)
// calculate area of a rectangle;
// return -1 to indicate a bad argument
{
    if (length<=0 || width<0)
        return -1;
    return length-width;
}
```

That way, we can have the called function do the detailed checking, while letting each caller handle the error as desired. This approach seems like it could work, but it has a couple of problems that make it unusable in many cases:

+   - Now both the called function and all callers must test. The caller has only a simple test to do but must still write that test and decide what to do if it fails.
+   - A caller can forget to test. That can lead to unpredictable behavior further along in the program.
+   - Many functions do not have an “extra” return value that they can use to indicate an error. For example, a function that reads an integer from input (such as cin’s operator>>) can obviously return any int value, so there is no int that it could return to indicate failure.

The second case above – a caller forgetting to test – can easily lead to surprises. For example:

```
int(int x, int y, int z)
{
    int area1 = area(x,y);
    if (area1<0)
        error("non-positive area");
    int area2 = framed_area(1,z);
    int area3 = framed_area(y,z);
    double ratio = double(area1)/area3;
    // ...
}
```
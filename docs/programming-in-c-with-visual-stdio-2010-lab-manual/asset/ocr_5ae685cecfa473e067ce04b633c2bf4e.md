+   • In the Task List window, double-click TODO Exercise 2, Task 4.

+   3. Remove the TODO Exercise 2, Task 4 comment and add a test method called FindGCDEuclidTest1.

Your code should resemble the following code example.

```
...
[TestMethod()]
public void FindGCDEuclidTest1()
{
}
...
```

+   4. In the FindGCDEuclidTest1 method, declare four variables called a, b, c, and expected, and assign them values 7396, 1978, 1204, and 86 respectively.

Your code should resemble the following code example.

```
[TestMethod()]
public void FindGCDEuclidTest1()
{
    int a = 7396;
    int b = 1978;
    int c = 1204;
    int expected = 86;
}
```

+   5. Declare a variable called actual, and assign it the result of a call to the FindGCDEuclid method call. Use the variables a, b, and c as arguments.

Your code should resemble the following code example.

```
[TestMethod()]
public void FindGCDEuclidTest1()
{
    int a = 7396;
    int b = 1978;
    int c = 1204;
    int expected = 86;
    int actual = GCDAlgorithms.FindGCDEuclid(a, b, c);
}
```

+   6. Call the AreEqual static method of the Assert class, and pass the expected and actual variables as arguments.
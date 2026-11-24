```
[TestMethod()]
public void FindGCDEuclidTest1()
{
    int a = 7396;
    int b = 1978;
    int c = 1204;
    int expected = 86;
    int actual = GCDAlgorithms.FindGCDEuclid(a, b, c);
    Assert.AreEqual(expected, actual);
}
```

+   7. Repeat steps 4–6 to create two more test methods to test the other FindGCDEuclid method overloads. Create test methods called FindGCDEuclidTest2 and FindGCDEuclidTest3. Use the values 7396, 1204, and 430 for the FindGCDEuclidTest2 method, and the values 7396, 1978, 1204, 430, and 258 for the FindGCDEuclidTest3 method. The result should be 86 in both cases.

Your code should resemble the following code example.

```
...
[TestClass()]
public class GCDAlgorithmsTest
{
    ...
    // Add unit tests for the new methods
    [TestMethod()]
    public void FindGCDEuclidTest1()
    {
        int a = 7396;
        int b = 1978;
        int c = 1204;
        int expected = 86;
        int actual = GCDAlgorithms.FindGCDEuclid(a, b, c);
        Assert.AreEqual(expected, actual);
    }

    [TestMethod()]
    public void FindGCDEuclidTest2()
    {
        int a = 7396;
        int b = 1978;
        int c = 1204;
        int d = 430;
        int expected = 86;
```
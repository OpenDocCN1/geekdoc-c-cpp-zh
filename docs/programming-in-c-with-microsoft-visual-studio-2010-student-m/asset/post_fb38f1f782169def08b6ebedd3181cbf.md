
```
// gcd(0, v) = v, because everything divides zero,
// and v is the largest number that divides v.
// Similarly, gcd(u, 0) = u. gcd(0, 0) is not typically
// defined, but it is convenient to set gcd(0, 0) = 0.
if (u == 0 || v == 0)
    return u | v;

// Step 2.
// If u and v are both even, then gcd(u, v) = 2·gcd(u/2, v/2),
// because 2 is a common divisor.
for (k = 0; ((u | v) & 1) == 0; ++k)
{
    u >>= 1;
    v >>= 1;
}

// Step 3.
// If u is even and v is odd, then gcd(u, v) = gcd(u/2, v),
// because 2 is not a common divisor.
// Similarly, if u is odd and v is even,
// then gcd(u, v) = gcd(u, v/2).
while ((u & 1) == 0)
    u >>= 1;

// Step 4.
// If u and v are both odd, and u >= v,
// then gcd(u, v) = gcd((u - v)/2, v).
// If both are odd and u < v, then gcd(u, v) = gcd((v - u)/2, u).
// These are combinations of one step of the simple
// Euclidean algorithm,
// which uses subtraction at each step, and an application
// of step 3 above.
// The division by 2 results in an integer because the
// difference of two odd numbers is even.
do
{
    while ((v & 1) == 0)  // Loop x
        v >>= 1;

    // Now u and v are both odd, so diff(u, v) is even.
    // Let u = min(u, v), v = diff(u, v)/2.
    if (u < v)
    {
        v -= u;
    }
    else
    {
        int diff = u - v;
        u = v;
v = diff;
}
v >>= 1;
// Step 5.
// Repeat steps 3-4 until u = v, or (one more step)
// until u = 0.
// In either case, the result is (2^k) * v, where k is
// the number of common factors of 2 found in step 2.
} while (v != 0);
u <<= k;
return u;
}
```

## Task 3: Test the FindGCDStein method

- 1. Open the MainWindow.xaml.cs file:
  - In Solution Explorer, double-click MainWindow.xaml.cs.

- 2. In the MainWindow class, in the FindGCD_Click method, locate the TODO Exercise 3, Task 2 comment. Remove this comment and replace the statement that sets the Content property of the resultStein label with code that calls the FindGCDStein method by using the variables firstNumber and secondNumber as arguments. Display the results in the resultStein label control. The result should be formatted as the following code example shows.

> Stein: result

Your code should resemble the following code example.

```
if (sender == findGCD) // Euclid for two integers
{
    // Do the calculations

    this.resultEuclid.Content =
        String.Format("Euclid: {0}",
        GCDAlgorithms.FindGCDEuclid(firstNumber, secondNumber));
    // Call the method that implements Stein's algorithm and display
    // the results

    this.resultStein.Content =
        String.Format("Stein: {0}",
        GCDAlgorithms.FindGCDStein(firstNumber, secondNumber));
    ...
}
```

- 3. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

- 4. Run the GreatestCommonDivisor application:
  - On the Debug menu, click Start Debugging

- 5. In the GreatestCommonDivisor application, in the MainWindow window, in the first two boxes, type the values 298467352 and 569484 and then click Find GCD (2 Integers).
  - Verify that the value 4 is displayed in both labels.

- 6. Close the GreatestCommonDivisor application:
  - On the Debug menu, click Stop Debugging.

- 7. Open the GCDAlgorithmsTest.cs file:
  - In Solution Explorer, double-click GCDAlgorithmsTest.cs.

- 8. At the end of the GCDAlgorithmsTest class, locate the TODO Exercise 3, Task 2 comment, remove the comment, and then add a test method called FindGCDSteinTest.
  - Your code should resemble the following code example.

```
[TestMethod()]
public void FindGCDSteinTest()
{
...}
```

- 9. In the FindGCDSteinTest method, declare three variables called u, v, and expected, and assign them values 298467352, 569484, and 4 respectively.
  - Your code should resemble the following code example.

```
[TestMethod()]
public void FindGCDSteinTest()
{
int u = 298467352;
int v = 569484;
int expected = 4;
}
```

- 10. Declare a variable called actual, and assign it the result of a call to the FindGCDStein method call. Use the variables u and v as arguments.
  - Your code should resemble the following code example.

```
[TestMethod()]
public void FindGCDSteinTest()
{
    int u = 298467352;
    int v = 569484;
    int expected = 4;
    int actual = GCDAlgorithms.FindGCDStein(u, v);
}
```

- 11. Call the static AreEqual method of the Assert class, and pass the expected and actual variables as arguments.
  - Your code should resemble the following code example.

```
[TestMethod()]
public void FindGCDSteinTest()
{
    int u = 298467352;
    int v = 569484;
    int expected = 4;
    int actual = GCDAlgorithms.FindGCDStein(u, v);
    Assert.AreEqual(expected, actual);
}
```

- 12. Open the Test View window and refresh the display if the unit test is not listed:
  - a. On the Test menu, point to Windows, and then click Test View.
  - b. In the Test View window, click the Refresh button.

- 13. Run the FindGCDSteinTest test, and verify that the test ran successfully:
  - a. In the Test View window, right-click the FindGCDSteinTest test, and then click Run Selection.
  - b. In the Test Results window, verify that the test passed.

## Task 4: Add code to test the performance of the algorithms

- 1. Open the GCDAlgorithms.cs file:
  - In Solution Explorer, double-click GCDAlgorithms.cs.

- 2. In the GCDAlgorithms class, locate the FindGCDEuclid method that accepts two parameters, and modify the method signature to take an out parameter called time of type long.
  - Your code should resemble the following code example.

```
...
static public int FindGCDEuclid(int a, int b, out long time)
{
...

```

- 3. At the start of the FindGCDEuclid method, add code to initialize the time parameter to zero, create a new Stopwatch object called sw, and start the stop watch.
  - The Stopwatch class is useful for timing code. The Start method starts an internal timer running. You can subsequently use the Stop method to halt the timer, and establish how long the interval was between starting and stopping the timer by querying the ElapsedMilliseconds or ElapsedTicks properties.
  - Your code should resemble the following code example.

```
...
static public int FindGCDEuclid(int a, int b, out long time)
{
time = 0;
Stopwatch sw = new Stopwatch();
sw.Start();
...
```

- 4. At the end of the FindGCDEuclid method, before the return statement, add code to stop the Stopwatch object, and set the time parameter to the number of elapsed ticks of the Stopwatch object.
  - Your code should resemble the following code example.

```
...
sw.Stop();
time = sw.ElapsedTicks;
return a;
}
...
```

- 5. Comment out the other FindGCDEuclid method overloads.

- 6. Modify the FindGCDStein method to include the time output parameter, and add code to record the time each method takes to run. Note that the FindGCDStein method contains two return statements, and you should record the time before each one.
  - Your code should resemble the following code example.

```
...
static public int FindGCDStein(int u, int v, out long time)
{
time = 0;
Stopwatch sw = new Stopwatch();
sw.Start();
int k;
// Step 1.
// gcd(0, v) = v, because everything divides zero, and
// v is the largest number that divides v.
// Similarly, gcd(u, 0) = u. gcd(0, 0) is not typically
// defined, but it is convenient to set gcd(0, 0) = 0.
if (u == 0 || v == 0)
{
sw.Stop();
time = sw.ElapsedTicks;
return u | v;
}
...
sw.Stop();
time = sw.ElapsedTicks;
return u;
}
...
```

- 7. Open the MainWindow.xaml.cs file:
  - In Solution Explorer, double-click MainWindow.xaml.cs.

- 8. In the FindGCD_Click method, modify each of the calls to the FindGCD_Euclid method and the FindGCD_Stein method to use the updated method signatures, as follows:
  - a. For calling the Euclid algorithm, create a long variable called timeEuclid.
  - b. For calling the Stein algorithm, create a long variable called timeStein.
  - c. Format the results displayed in the labels as the following code example shows.

```
[Euclid]
Euclid: result, Time (ticks): result
[Stein]
Stein: result, Time (ticks): result
```

  - Your code should resemble the following code example.

```
...
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    long timeEuclid;
    long timeStein;
    // Do the calculations
    this.resultEuclid.Content =
    String.Format("{Euclid: {0}, Time (ticks): {1}",
    GCDAlgorithms.FindGCD_Euclid(firstNumber, secondNumber,
    out timeEuclid), timeEuclid);
    this.resultStein.Content = String.Format("{Stein: {0}, Time
    (ticks): {1}", GCDAlgorithms.FindGCD_Stein(firstNumber,
    secondNumber, out timeStein), timeStein);
}
```

- 9. Comment out the code that calls the overloaded versions of the FindGCD_Euclid method.
  - Your code should resemble the following code example.

```
...
else if (sender == findGCD3) // Euclid for three integers
{
    // this.resultEuclid.Content = String.Format("{Euclid: {0}",
    // GCDAlgorithms.FindGCD_Euclid(firstNumber,
    // secondNumber, thirdNumber);
    // this.resultStein.Content = "N/A";
}
else if (sender == findGCD4) // Euclid for four integers
```

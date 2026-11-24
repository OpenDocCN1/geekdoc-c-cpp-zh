

## 任务 11：测试解决方案

update the heartBeatTimeStamp label with the text ‘HeartBeat Timestamp: timestamp’ where timestamp is the value of the args.TimeStamp property.

Hint: Set the Content property of a label to modify the text that the label displays.

Your code should resemble the following code example.

```
...
device.HeartBeat += (o, args) =>
{
    heartBeatTimeStamp.Content =
        string.Format("HeartBeat Timestamp: {0}", args.TimeStamp);
};
...
```

- 1. Build the project and correct any errors:
  - On the Build menu, click Build Solution.

- 2. Start the application:
  - On the Debug menu, click Start Debugging

- 3. Click Start Collecting, and verify that values begin to appear as before. Also note that the HeartBeat Timestamp value now updates once per second.

- 4. Click Stop Collecting, and verify that the RawData list box no longer updates. Note that the timestamp continues to update, because your code does not terminate the timestamp heartbeat when you stop collecting.

- 5. Click Dispose Object, and verify that the timestamp no longer updates.

- 6. Close the application, and then return to Visual Studio.

- 7. Close Visual Studio:
  - In Visual Studio, on the File menu, click Exit.

## 使用集合和构建泛型类型

### 实验室 A：使用集合

## 练习 1：通过缓存数据优化方法

## 任务 1：打开 Collections 解决方案

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.

- 2. Open Microsoft Visual Studio 2010:
  - Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.

- 3. Open the Collections solution in the E:\\Labfiles\\Lab 12\\Lab A\\Ex1\\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\\Labfiles\\Lab 12\\Lab A\\Ex1\\Starter folder, click Collections.sln, and then click Open.

## 任务 2：修改 Gauss 类以实现记忆化模式

- 1. In the TestHarness project, display the MainWindow.xaml window:
  - In Solution Explorer, expand the TestHarness project, and then double-click MainWindow.xaml.

The MainWindow window implements a simple test harness to enable you to test the method that you will use to perform Gaussian elimination. This is a Windows® Presentation Foundation (WPF) application that enables a user to enter the coefficients for four simultaneous equations that consist of four variables (w, x, y, and z). It then uses Gaussian elimination to find a solution for these equations. The results are displayed in the lower part of the screen.

- 2. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

- 3. In the task list, locate the TODO - Add a static Hashtable task, and then double-click this task.

This task is located in the GaussianElimination project, in the Gauss class.

- 4. At the top of the Gauss.cs file, at the end of the list of using statements, add a statement to bring the System.Collections namespace into scope.

Your code should resemble the following code example.

```
...
using System.Text;
using System.Collections;
namespace GaussianElimination
...
```

- 5. Remove the comment, and then add code to define a static Hashtable object named results.

Your code should resemble the following code example.

```
...
public static class Gauss
{
    static Hashtable results;

    /// <summary>
    ...
}
...
```

- 6. At the beginning of the SolveGaussian method, before the statements that create a deep copy of the parameters, add code to ensure that the results Hashtable object is initialized. Create a new instance of this object if it is currently null.

Your code should resemble the following code example.

```
...
public static double[] SolveGaussian
    (double[,] coefficients, double[] rhs)
{
    if (results == null)
    {
        results = new Hashtable();
    }
}
...
```

- 7. Add code to generate a hash key that is based on the method parameters by performing the following tasks:
  - a. Define a new StringBuilder object named hashString.
  - b. Iterate through the coefficients array, and append each value in the array to the hashString StringBuilder object.
  - c. Iterate through the rhs array, and append each value in the array to the hashString StringBuilder object.
  - d. Define a new string object named hashValue, and initialize it to the value that the hashString.ToString method returns.

Hint: This procedure generates a hash key by simply concatenating the values that are passed into the method. You can use more advanced hashing algorithms to generate better hashes. The System.Security.Cryptography namespace includes many classes that you can use to implement hashing.

Your code should resemble the following code example.

```
...
public static double[] SolveGaussian
(double[] coefficients, double[] rhs)
{
    ...
    StringBuilder hashString = new StringBuilder();
    foreach (double coefficient in coefficients)
    {
        hashString.Append(coefficient);
    }
    foreach (double value in rhs)
    {
        hashString.Append(value);
    }
    string hashValue = hashString.ToString();
    ...
}
...
```

- 8. Add code to check whether the results object already contains a key that has the value in the hashValue string. If it does, return the value that is stored in the Hashtable collection class that corresponds to the hashValue key. If the results object does not contain the hashValue key, the method should use the existing logic in the method to perform the calculation.

> Hint: A HashTable object stores and returns values as objects. You must cast the value that is returned from a HashTable object to the appropriate type before you work with it. In this case, cast the returned value to an array of double values.

Your code should resemble the following code example.

```
...
public static double[] SolveGaussian
    (double[,] coefficients, double[] rhs)
{
    ...
    string hashValue = hashString.ToString();
    if (results.Contains(hashValue))
    {
        return (double[])results[hashValue];
    }
    else
    {
        // Make a deep copy of the parameters
        ...
        return rhsCopy;
    }
}
...
```

- 9. In the task list, locate the TODO - Store the result of the calculation in the Hashtable task, and then double-click this task.

This task is located near the end of the SolveGaussian method.

- 10. Remove the comment, and then add code to the method to store the rhsCopy array in the HashTable object, specifying the hashValue object as the key.

Your code should resemble the following code example.

```
...
public static double[] SolveGaussian
    (double[][] coefficients, double[][] rhs)
{
    ...
    else
    {
        ...
        System.Threading.Thread.Sleep(5000);
        results.Add(hashValue, rhsCopy);
        return rhsCopy;
    }
}
...
```

## 任务 3：测试解决方案

- 1. Build the solution and correct any errors:
  - On the Build menu, click Build Solution. Correct any errors.

- 2. Run the application:
  - On the Debug menu, click Start Without Debugging.

- 3. In the MainWindow window, enter the following equations, and then click Solve:

Note: Enter a value of zero in the corresponding text if no value is specified for w, x, y, or z in the equations below.

- 2w + x - y + z = 8
- -3w - x + 2y + z = -11
- -2w + x - 2y = -3
- 3w - x + 2y - 2z = -5

Observe that the operation takes approximately five seconds to complete.

- 4. Verify that the following results are displayed:
  - w = 4
  - x = -17
  - y = -11
  - z = 6

- 5. Modify the third equation to match the following equation, and then click Solve again:
  - -2w + x - 2y + 3z = -3

Observe that this operation also takes approximately five seconds to complete.

- 6. Verify that the following results are displayed:
  - w = -2
  - x = 25
  - y = 7
  - z = -6

- 7. Undo the change to the third equation so that all of the equations match those in Step 3, and then click Solve. Observe that this time, the operation takes much less time to complete because it uses the solution that was generated earlier.

- 8. Close the application, and then close Visual Studio:
  - In Visual Studio, on the File menu, click Exit.


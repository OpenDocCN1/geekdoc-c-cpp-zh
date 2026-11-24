
- 6. Add the following code, which writes the current value for the RegisterData property and uses the indexer to write the first eight bits of the ControlRegister object to the console.

> Note: A code snippet is available, called Mod10WriteRegisterData, that you can use to add this code.

```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- To use the Mod10WriteRegisterData snippet, on a blank line, type Mod10WriteRegisterData and then press the TAB key.

- 7. Add a statement to write the message “Set Bit 1 to 1” to the console.
  Your code should resemble the following code example.

```
ControlRegister register = new ControlRegister();
register.RegisterData = 8;

Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();

Console.WriteLine("Set Bit 1 to 1");
```

- 8. Add a statement to set the bit at index 1 in the register object to 1.
  Your code should resemble the following code example.

...

```
Console.WriteLine("Set Bit 1 to 1");
register[1] = 1;
```

- 9. Add code to write a blank line to the console.
  Your code should resemble the following code example.

```
...
Console.WriteLine("Set Bit 1 to 1");
register[1] = 1;
Console.WriteLine();
```

- 10. Add the following code, which writes the current value for the RegisterData property and uses the indexer to write the first eight bits of the ControlRegister object to the console.

Note: You can use the Mod10WriteRegisterData code snippet to add this code.

```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- To use the Mod10WriteRegisterData snippet, on a blank line, type Mod10WriteRegisterData and then press the TAB key.

- 11. Add a statement to write the message “Set Bit 0 to 1” to the console.
  Your code should resemble the following code example.

```
Console.WriteLine("Set Bit 1 to 1");
register[1] = 1;
Console.WriteLine();
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
Console.WriteLine("Set Bit 0 to 1");
```

- 12. Add code to set the bit at index 0 in the register object to 1.

  Your code should resemble the following code example.

- ...

```
Console.WriteLine("Set Bit 0 to 1");
register[0] = 1;
```

- 13. Add code to write a blank line to the console.

  Your code should resemble the following code example.

- ...

```
Console.WriteLine("Set Bit 0 to 1");
register[0] = 1;
Console.WriteLine();
```

- 14. Add the following code, which writes the current value for the RegisterData property and uses the indexer to write the first eight bits of the ControlRegister object to the console.

> Note: You can use the Mod10WriteRegisterData code snippet to add this code.

```
Console.WriteLine("RegisterData: {0}", register.RegisterData);
Console.WriteLine("Bit 0: {0}", register[0].ToString());
Console.WriteLine("Bit 1: {0}", register[1].ToString());
Console.WriteLine("Bit 2: {0}", register[2].ToString());
Console.WriteLine("Bit 3: {0}", register[3].ToString());
Console.WriteLine("Bit 4: {0}", register[4].ToString());
Console.WriteLine("Bit 5: {0}", register[5].ToString());
Console.WriteLine("Bit 6: {0}", register[6].ToString());
Console.WriteLine("Bit 7: {0}", register[7].ToString());
Console.WriteLine();
```

- To use the Mod10WriteRegisterData snippet, on a blank line, type Mod10WriteRegisterData and then press the TAB key.

- 15. Build the solution and correct any errors:
  On the Build menu, click Build Solution. Correct any errors.

## Task 3: Test the ControlRegister class by using the test harness

- 1. Start the Exercise2TestHarness application:
  On the Debug menu, click Start Without Debugging.

- 2. Verify that the output from the console appears correctly. The output should resemble the following code example.

```
RegisterData : 8
Bit 0: 0
Bit 1: 0
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 1 to 1

RegisterData : 10
Bit 0: 0
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0

Set Bit 7 to 1

RegisterData : 11
Bit 0: 1
Bit 1: 1
Bit 2: 0
Bit 3: 1
Bit 4: 0
Bit 5: 0
Bit 6: 0
Bit 7: 0
```

- 3. Close the Exercise2TestHarness window.

- 4. Close Visual Studio:
  - In Visual Studio, on the File menu, click Exit.

## Lab C: Overloading Operators

### Exercise 1: Defining the Matrix and MatrixNotCompatibleException Types

#### Task 1: Open the starter project

- 1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$w0rd.

- 2. Open Microsoft Visual Studio 2010:
  - Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.

- 3. Open the Module10 solution in the E:\\Labfiles\\Lab 10\\Lab C\\Ex1\\Starter folder:
  - a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.
  - b. In the Open Project dialog box, move to the E:\\Labfiles\\Lab 10\\Lab C\\Ex1\\Starter folder, click Module10.sln, and then click Open.

#### Task 2: Create a Matrix class

- 1. Review the task list:
  - a. If the task list is not already visible, on the View menu, click Task List.
  - b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.

- 2. Open the Matrix.cs file:
  - In Solution Explorer, double-click Matrix.cs.

- 3. Remove the comment TODO: Add the Matrix class and add a public Matrix class to the MatrixOperators namespace.
  Your code should resemble the following code example.

```
namespace MatrixOperators
{
    public class Matrix
    {
       // TODO Add an addition operator to the Matrix class.
       // TODO Add a subtraction operator to the Matrix class.
       // TODO Add a multiplication operator to the Matrix class.
    } // TODO Add the MatrixNotCompatibleException exception class.
}
```

- 4. Add a two-dimensional array of integers named data to the Matrix class. Your code should resemble the following code example.

```
public class Matrix
{
   int[,] data;
   // TODO Add an addition operator to the Matrix class.
   // TODO Add a subtraction operator to the Matrix class.
   // TODO Add a multiplication operator to the Matrix class.
}
```

- 5. Add a public constructor to the Matrix class. The constructor should take a single integer parameter called size and initialize the data array to a square array by using the value passed to the constructor as the size of each dimension of the array. Your code should resemble the following code example.

```
public class Matrix
{
   int[,] data;
   public Matrix(int size)
   {
      data = new int[size, size];
   }
   ...
}
```

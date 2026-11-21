To modify the build and search program so that the sublist inclusion cutoff is a variable:

+   1. Open the BuildAndSearchListWithCars.cs file in your text editor. Immediately save it as BuildAndSearchListWithCar2.cs.

+   2. Change the class name to BuildAndSearchListWithCar2.

+   3. Following the class header and before the Main() method header, add a declaration for max: static double max;

+   4. Following the line that displays the second set of asterisks in the program, add these lines to prompt for and receive the maximum value for the search: Console.Write("Enter a maximum value for the search >> "); max = Convert.ToDouble(Console.ReadLine());

+   5. Revise the call to FindAll() to call a method named LowerThan() instead of LowerThan2000(): sublist = items.FindAll(LowerThan);

+   6. Modify the statement that displays “Items under 2000” to the following more flexible version: Console.WriteLine("Items under {0}", max);

+   7. Change the header of the LowerThan2000() method so that the method name is just LowerThan(): public static bool LowerThan(Car car)

+   8. Within the method, change the if statement to use a variable instead of the constant 2000: if (car.Price < max)

+   9. Either add the text of the Car.cs file to the end of the BuildAndSearchListWithCar2.cs program file or add an import statement to include it in the program. Save and compile the BuildAndSearchListWithCar2.cs file and execute the program. Figure 20-35 shows a typical execution in which you can enter any cutoff value for the FindAll() search.

![](bbox=[0.52, 0.57, 0.96, 0.88])

Figure 20-35 Typical execution of the BuildAndSearchListWithCar2 program
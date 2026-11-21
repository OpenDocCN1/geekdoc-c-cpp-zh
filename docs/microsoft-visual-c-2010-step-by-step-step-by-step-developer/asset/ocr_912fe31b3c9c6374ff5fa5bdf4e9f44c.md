# Define and call a method that takes optional parameters

1. Using Visual Studio 2010, open the DailyRate project in the \Microsoft Press\Visual CSharp Step by Step\Chapter 3\DailyRate Using Optional Parameters folder in your Documents folder.

2. In Solution Explorer, double-click the file Program.cs to display the code for the program in the Code and Text Editor window.

3. In the Program class, add the calculateFee method below the run method. This is the same version of the method that you implemented in the previous set of exercises except that it takes two optional parameters with default values. The method also prints a message indicating the version of the calculateFee method that was called. (You add overloaded implementations of this method in the following steps.)

```
```csharp
private double calculateFee(double dailyRate = 500.0, int noOfDays = 1)
{
    Console.WriteLine("calculateFee using two optional parameters");
    return dailyRate * noOfDays;
}
```
```

4. Add another implementation of the calculateFee method to the Program class as shown next. This version takes one optional parameter, called dailyRate, of type double. The body of the method calculates and returns the fee for a single day.

```
```csharp
private double calculateFee(double dailyRate = 500.0)
{
    Console.WriteLine("calculateFee using one optional parameter");
    int defaultNoOfDays = 1;
    return dailyRate * defaultNoOfDays;
}
```
```

5. Add a third implementation of the calculateFee method to the Program class. This version takes no parameters and uses hardcoded values for the daily rate and number of days.

```
```csharp
private double calculateFee()
{
    Console.WriteLine("calculateFee using hardcoded values");
    double defaultDailyRate = 400.0;
    int defaultNoOfDays = 1;
    return defaultDailyRate * defaultNoOfDays;
}
```
```

6. In the run method, add the following statements that call calculateFee and display the results:

```
```csharp
public void run()
{
    double fee = calculateFee();
    Console.WriteLine("Fee is {0}", fee);
}
```
```
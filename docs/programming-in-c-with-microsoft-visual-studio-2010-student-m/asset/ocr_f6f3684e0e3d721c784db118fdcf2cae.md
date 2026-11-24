the statements that set the Content property of the resultEuclid label to "N/A". Call the appropriate FindGCDEuclid overload by using the firstNumber, secondNumber, thirdNumber, fourthNumber, and fifthNumber variables as arguments. Display the results in the resultEuclid label control.

Your code should resemble the following code example.

```
...
private void FindGCD_Click(object sender, RoutedEventArgs e)
{
    ...
    // TODO Exercise 2, Task 3
    // Call the overloaded methods for 3, 4 and 5 integers
    else if (sender == findGCD3) // Euclid for three integers
    {
        this.resultEuclid.Content =
            String.Format("Euclid: {0}",
            GCDAlgorithms.FindGCDEuclid(
            firstNumber, secondNumber, thirdNumber));
        this.resultStein.Content = "N/A";
    }
    else if (sender == findGCD4) // Euclid for four integers
    {
        this.resultEuclid.Content =
            String.Format("Euclid: {0}",
            GCDAlgorithms.FindGCDEuclid(
            firstNumber, secondNumber, thirdNumber, fourthNumber));
        this.resultStein.Content = "N/A";
    }
    else if (sender == findGCD5) // Euclid for five integers
    {
        this.resultEuclid.Content =
            String.Format("Euclid: {0}",
            GCDAlgorithms.FindGCDEuclid(firstNumber, secondNumber,
            thirdNumber, fourthNumber, fifthNumber));
        this.resultStein.Content = "N/A";
    }
}
...
```

+   4. Build the solution and correct any errors:

+   On the Build menu, click Build Solution. Correct any errors.

+   5. Run the GreatestCommonDivisor application:

+   On the Debug menu, click Start Debugging
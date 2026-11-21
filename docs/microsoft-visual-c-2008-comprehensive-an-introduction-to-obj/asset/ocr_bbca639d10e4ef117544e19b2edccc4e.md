```
using System;
public class FindPriceWithForLoop
{
    public static void Main()
    {
        int[] validValues = {101, 108, 201, 213, 266,
            304, 311, 409, 411, 412};
        double[] prices = {0.89, 1.23, 3.50, 0.69, 5.79,
            3.19, 0.99, 0.89, 1.26, 8.00};
        int itemOrdered;
        double itemPrice = 0;
        bool isValidItem = false;
        Console.Write("Please enter an item ");
        itemOrdered = Convert.ToInt32(Console.ReadLine());
        for(int x = 0; x < validValues.Length; ++x)
        {
            if(itemOrdered == validValues[x])
            {
                isValidItem = true;
                itemPrice = prices[x];
            }
        }
        if(isValidItem)
            Console.WriteLine("Price is {0}", itemPrice);
        else
            Console.WriteLine("Sorry - item not found");
    }
}
```

Figure 5-2 The FindPriceWithForLoop program

second position in the prices array. In the program in Figure 5-2, the variable used as a subscript, x, is set to 0 and the Boolean variable isValidItem is false. In the shaded portion of the figure, while the subscript remains smaller than the length of the array of valid item numbers, the subscript is continuously increased so that subsequent array values can be tested. When a match between the user’s item and an item in the array is found, isValidItem is set to true and the price of the user’s item is stored in itemPrice.

Figure 5-3 shows two typical program executions.

Within the code shown in Figure 5-2, you compare every itemOrdered with each of the 10 validValues. Even when an itemOrdered is equivalent to the first value in the validValues

> NOTE If you initialize parallel arrays, it uses the same number of subscripts to use corresponding values visually align on the screen or printed page.

> NOTE In the fourth statement of the Main() method in Figure 5-2, itemPrice is set to 0. Setting this variable is required, because its value is later altered only if an item number match is found in the validValues array. When C# determines that a variable’s value is only set depending on an if statement, C# will not allow you to display the variable, because the compiler assumes the variable might not have been set to a valid value.
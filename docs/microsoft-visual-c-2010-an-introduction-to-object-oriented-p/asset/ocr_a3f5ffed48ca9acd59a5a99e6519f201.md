With the added parentheses, if age is 12 or less OR 65 or greater, the expression is evaluated as if(true && rating == 'G'). When the age value qualifies a patron for a discount, then the rating value must also be acceptable. Figure 4-15 shows the if within a complete program; note that the discount age limits now are represented as named constants. Figure 4-16 shows the execution before the parentheses were added to the if statement, and Figure 4-17 shows the output after the inclusion of the parentheses.

```
using System;
public class MovieDiscount
{
    public static void Main()
    {
        int age = 10;
        char rating = 'R';
        const int CHILD_AGE = 12;
        const int SENIOR_AGE = 65;
        Console.WriteLine("When age is {0} and rating is {1}",
            age, rating);
        if(age <= CHILD_AGE || age >= SENIOR_AGE) &&
            rating == 'G')
        Console.WriteLine("Discount applies");
        else
            Console.WriteLine("Full price");
    }
}
```

Figure 4-15 Movie ticket discount program using parentheses to alter precedence of Boolean evaluations

![](bbox=[0.3, 0.66, 0.83, 0.86])

Figure 4-16 Incorrect results when MovieDiscount program is executed without added parentheses
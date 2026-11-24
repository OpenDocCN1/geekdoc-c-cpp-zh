Framework. If you want to try C#, visit www.visualstudio.com/en-US/products/visual-studio-express-vs to download a free express version of the full product.

# Program 18.4 Working with Fractions in C#

Click here to view code image

```
using System;

class Fraction
{
    private int numerator;
    private int denominator;

    public int Numerator
    {
        get
        {
            return numerator;
        }

        set
        {
            numerator = value;
        }
    }

    public int Denominator
    {
        get
        {
            return denominator;
        }

        set
        {
            denominator = value;
        }
    }

    public void print ()
    {
        Console.WriteLine("The value of the fraction is
{0}/{1}",
        numerator, denominator);
    }
}
```
> **DON'T** Programmers sometimes define their classes as sealed classes. A sealed class cannot be extended.

your new method, but that would duplicate a lot of the work already done when the first class was created. In these cases, the best option is to write an extension method. **Extension methods** are methods you can write to add to any type.

For example, you have used the prewritten Int32 class throughout this book to declare integers. Suppose you work for a company that frequently uses customer account numbers, and that the company has decided to add an extra digit to each customer number. For simplicity, assume all account numbers are two digits and that the new, third number should be the rightmost digit in the sum of the first two digits. You could handle this problem by creating a class named AccountNumber, including a method to produce the extra digit, and redefining every instance of a customer's account number in your applications as an AccountNumber object. However, if you already have a lot of applications that define the account number as an integer, you might prefer to create an extension method that extends the Int32 class.

> **DO** In Chapter 2 you learned that each C# intrinsic type, such as int, is an alias for a class in the System namespace, such as Int32.

> **COMMON PROGRAMMING ERROR** When organizations append extra digits to account numbers, the extra digits are called check digits. Check digits help assure that all the digits in account numbers and other numbers are entered correctly. Check digits are calculated using different formulas. If a digit used to calculate the check digit is incorrect, then the resulting check digit is probably incorrect as well.

Figure 8-35 contains a method that extends the Int32 class. The first parameter in an extension method specifies the type extended and must begin with the keyword this. For example, the first (and in this case, only) parameter in the GetCheckDigit() method is this int num, as shown in the shaded portion of the figure. Extension methods must be static methods. Within the GetCheckDigit() method in Figure 8-35, the first digit is extracted from the two-digit account number by dividing by 10 and taking the resulting whole number, and the second digit is extracting by taking the remainder. Those two digits are added, and the last digit of that sum is returned from the method. For example, if 49 is passed into the method, first becomes 4, second becomes 9, and third becomes the last digit of 13, or 3. Then the original number (49) is multiplied by 10 and added to the third digit, resulting in 493.

```
public static int GetCheckDigit(this int num)
{
   int first = num / 10;
   int second = num % 10;
   int third = (first + second) % 10;
   int result = num * 10 + third;
   return result;
}
```

Figure 8-35 The GetCheckDigit() extension method

When you write an extension method, it must be stored in a static class. For example, the DemoExtensionMethod program in Figure 8-36 shows an application that is declared static in the first shaded statement and uses the extension method in the second shaded statement.
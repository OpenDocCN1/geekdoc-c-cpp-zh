
Here, Java's default behavior is to format the number so that the inaccuracy is hidden. Thus, the output from this program is simply 0.1. You can see the inaccuracy, however, if you use the NumberFormat class to format the number with ten significant digits, like this:

```
float val = 0.1f;
NumberFormat nf = NumberFormat.getNumberInstance();
nf.setMinimumFractionDigits(10);
System.out.println(nf.format(val));
```

If you run this code, the value displayed on the console is 0.1000000015.

Note that in this example, I used a float instead of a double to illustrate the problem. With a double, the value of 0.1 is much closer to 0.1 than it is with a float because a double has twice as many bits to work with. Trust me, though — the inaccuracy is still there.

## Another example

The inaccuracy of double arithmetic is especially bad in programs that do financial calculations. Imagine trying to balance your checkbook if every once in a while, your calculator makes a 1¢ error while doing simple addition or subtraction. (Actually, I think it might happen at my house. Maybe my calculator uses an embedded Java program.)

Listing 6-2 shows a simple program that lets you enter a number, calculates 5 percent sales tax, and then displays the total and asks whether you want to enter another number. Here is a sample of its console:

```
Welcome to the sales tax calculator.

Enter subtotal: 19.95
Subtotal: $19.95
Sales tax: $1.00
Total: $20.95

Again? (Y or N) y

Enter subtotal: 3.49
Subtotal: $3.49
Sales tax: $0.17
Total: $3.66

Again? (Y or N) y

Enter subtotal: 0.70
Subtotal: $0.70
Sales tax: $0.03
Total: $0.74

Again? (Y or N) n
```

All is well with the first two entries, but the third one has an embarrassing arithmetic error: 70 plus 3 is not 74.

## Listing 6-2: Bad Tax!

```
import java.text.*;
import java.util.*;

public class BadTax
{
   static Scanner sc = new Scanner(System.in);
   static NumberFormat cf =
      NumberFormat.getCurrencyInstance();

   public static void main(String[] args)
   {
      double subTotal, salesTax, invoiceTotal;
      double taxRate = 0.05;

      System.out.println(
         "Welcome to the sales tax calculator.");
      do
      {
         System.out.print("\nEnter subtotal: ");
         subTotal = sc.nextDouble();
         sc.nextLine();

         salesTax = subTotal * taxRate;
         invoiceTotal = subTotal + salesTax;

         System.out.print("Subtotal: ");
         System.out.println(cf.format(subTotal));
         System.out.print("Sales tax: ");
         System.out.println(cf.format(salesTax));
         System.out.print("Invoice total: ");
         System.out.println(cf.format(invoiceTotal));
      } while (getAnother());
   }

   static boolean getAnother()
   {
      System.out.print("\nAgain? (Y or N) ");
      if (sc.nextLine().equalsIgnoreCase("Y"))
         return true;
      else
         return false;
   }
}
```

The moral of the story is that you should _never_ use double to represent decimal values in any application that needs decimal arithmetic to be accurate. That caveat includes most applications that have anything to do with money. You don't want to send a customer an inaccurate invoice, do you?

## BigDecimal to the Rescue!

If you can’t use double for decimal values when you need accurate results, what can you use? Fortunately, the Java designers have provided a class that solves the problem for you. The BigDecimal class accurately represents a decimal number and provides methods you can use to perform arithmetic and do comparisons with the value.

Internally, the BigDecimal class represents decimal values by using integers. Because integer arithmetic isn’t prone to the same conversion errors that floating-point arithmetic is, the BigDecimal class can provide accurate results. In addition, the BigDecimal class uses some fancy coding tricks to store numbers of virtually any size. In fact, the BigDecimal class is quite capable of representing the national debt down to the penny.

Like strings, BigDecimal objects are immutable. After you create one, you can’t change its value. Many of the BigDecimal methods, however, perform some operation on the value (such as addition or subtraction) and return the result. Thus, you often find yourself writing statements like this one

```
totalSales = totalSales.add(quarterlySales);
```

Here, the add method of the BigDecimal totalSales is called, and the return value, which is a new BigDecimal object, is assigned back to totalSales.

## Creating BigDecimal Objects

To create a BigDecimal object, you call one of the constructors listed in Table 6-1. Each of these constructors takes a value and converts it to a BigDecimal object.

| Constructor | Explanation |
| :--- | :--- |
| BigDecimal(double val) | Creates a BigDecimal from the double value. |
| BigDecimal(float val) | Creates a BigDecimal from the float value. |
| BigDecimal(int val) | Creates a BigDecimal from the int value. |
| BigDecimal(long val) | Creates a BigDecimal from the long value. |
| BigDecimal(String val) | Creates a BigDecimal from the String value. The string must contain a valid representation of a decimal number. |

## This round goes to C#

As you probably know, C# is Microsoft's answer to Java. If you take a casual look at C#, it looks a lot like Java, and if you take a really close look at C#, it still looks a lot like Java. The class libraries used by Java and C# are similar, but C#'s class library (called the .NET Framework) and Java's API have plenty of differences. The languages themselves are very similar, however.

Because C# is intended to compete with Java, computer prognosticians frequently compare the two languages. Java usually comes out on top, primarily because it's open-source, so you're not tied to one vendor if you use it.

C#, however, has a seemingly minor feature that Java really should have had from the start: a native decimal type. In C#, you can write code like this:

```
public decimal calculateOrderTax(decimal subTotal, decimal taxRate)
{
    decimal tax = subTotal * taxRate;
    return subTotal + tax;
}
```

No matter how you slice it, that's much easier to code and understand than Java's BigDecimal class. Also, it's much more efficient, because decimal is a primitive type.

Unfortunately, there's little chance that we'll ever get a primitive decimal type in Java. Adding a new primitive type to the Java Virtual Machine would be a major undertaking. Perhaps in the next version of Java, we'll get the ability to overload mathematical operators for classes. Then BigDecimal can be enhanced to support the arithmetic operators directly instead of via cumbersome methods such as add and subtract.

Although you can create BigDecimal values from a double or float value, I recommend against it. The whole point of using BigDecimal is to avoid the accuracy errors that are inherent with double and float values, and the only way to do that is to avoid using double and float altogether. As the old computer saying reminds you, "Garbage In, Garbage Out."

Take these statements, for example:

```
BigDecimal value = new BigDecimal( 0.01 );
System.out.println( value );
```

Here's what gets printed on the console:

```
0.010000000000000000208166817117216851129410937762780859375
```

The best way to create a BigDecimal object with an initial decimal value is via a string, like this:

```
BigDecimal value = new BigDecimal( "0.01" );
```

Here, value has a value of exactly 0.01.

If the initial value is an integer, you can safely pass it to the constructor. Remember that integers don't have the same accuracy problems that doubles and floats do. Also, as you see later in the chapter, you can convert a BigDecimal to a double solely for the purpose of using the NumberFormat class to format the result. As long as you don't use the double in any calculations, you won't have to worry about floating-point inaccuracies.

Note: The BigDecimal class has no default constructor because you can't have a BigDecimal object without a value.

## Doing BigDecimal Arithmetic

The worst part about using the BigDecimal class is that you can't use normal arithmetic operators with BigDecimal objects. The following code, for example, won't compile:

```
BigDecimal subTotal, taxRate, tax, total;
subTotal = new BigDecimal("32.50");
taxRate = new BigDecimal("0.05");
tax = subTotal * taxRate; // error: won't compile
total = subTotal + tax // this won't compile either
```

Instead, you have to call methods of the BigDecimal class to perform basic arithmetic. All these methods return the result of the calculation as BigDecimal objects. Here's how you can perform the preceding tax calculation:

```
BigDecimal subTotal, taxRate, tax, total;
subTotal = new BigDecimal("32.50");
taxRate = new BigDecimal("0.05");
tax = subTotal.multiply(taxRate);
total = subTotal.add(tax);
```

Table 6-2 lists all the arithmetic methods for the BigDecimal class. As you can see, the class has methods for basic operations such as add, subtract, multiply, and divide, as well as some additional operations such as abs (absolute value), pow (raising the number to a power), and negative (changes the sign of the number).

| Method | Explanation |
| :--- | :--- |
| BigDecimal abs() | Returns the absolute value of this BigDecimal. |
| BigDecimal add | Adds the specified BigDecimal to this BigDecimal and returns the result. |

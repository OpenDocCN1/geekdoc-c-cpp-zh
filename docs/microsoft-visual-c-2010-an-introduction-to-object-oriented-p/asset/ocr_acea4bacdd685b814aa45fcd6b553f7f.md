Instead of storing a method's returned value in a variable, you can use it directly, as in either of the following statements:

```
Console.WriteLine("My gross pay is {0}",
    CalcPay(myHours, myRate).ToString("C"));
double tax = CalcPay(myHours, myRate) * TAX_RATE;
```

In the first statement, the call to the CalcPay() method is made within the WriteLine() method call. In the second, CalcPay's returned value is used in an arithmetic statement. Because CalcPay() returns a double, you can use the method call CalcPay() in the same way you would use any double value. The method call CalcPay() has a double value in the same way a double variable has a double value.

As an additional example, suppose you have a method named GetPrice() whose header is as follows:

```
double GetPrice(int itemNumber)
```

The method accepts an integer item number and returns its price. Further suppose that you want to ask the user to enter an item number from the keyboard so you can pass it to the GetPrice() method. You can get the value from the user, store it in a string, convert the string to an integer, pass the integer to the GetPrice() method, and store the returned value in a variable named price in four or five separate statements. Or, you can write the following:

```
price = GetPrice(Convert.ToInt32(Console.ReadLine()));
```

This statement contains a method call to ReadLine() within a method call to Convert.ToInt32(), within a method call to GetPrice(). When method calls are placed inside other method calls, the calls are **nested method calls**. When you write a statement with three nested method calls like the previous statement, the innermost method executes first. Its return value is then used as an argument to the intermediate method, and its return value is used as an argument to the outer method. There is no limit to how “deep” you can go with nested method calls.

Now that you have seen how to write methods that accept arguments, you might guess that the method header for the Console.ReadLine() method is public static string ReadLine(). You know the method returns a string, and you know it takes no parameters.

# Writing a Method that Returns a Boolean Value

When a method returns a value that is type bool, the method call can be used anywhere you can use a Boolean expression. For example, suppose you have written a method named isPreferredCustomer() that returns a Boolean value indicating whether a customer is a preferred customer who qualifies for a discount. Then you can write an if statement such as the following:

```
if(isPreferredCustomer())
    price = price - DISCOUNT;
```
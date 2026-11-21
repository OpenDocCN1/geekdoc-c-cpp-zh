# # Writing a Method That Returns a Value

A method can return, at most, one value to a method that calls it. The return type for a method can be any type used in the C# programming language, which includes the basic built-in types int, double, char, and so on, as well as class types (including class types you create). Of course, a method also can return nothing, in which case the return type is void.

In addition to the primitive types, a method can return a class type. If a class named BankLoan exists, a method might return a BankLoan, as in public BankLoan ApprovalProcess(). In other words, a method can return anything from a simple int to a complicated BankLoan object that contains 20 data fields. You will create classes like BankLoan in the chapter Using Classes and Objects. You also will learn that when an object such as BankLoan is returned, its memory address is returned.

For example, a method that returns true or false depending on whether an employee worked overtime hours might be defined as:
public bool IsOvertimeEarned()

This method is public and returns a bool value; in other words, the method's type is bool.

Suppose you want to create a method to accept the hours an employee worked and the hourly pay rate, and to return a calculated gross pay value. The header for this method could be:
public static double CalcPay(double hours, double rate)

Figure 7-10 shows this method.

```
public static double CalcPay(double hours, double rate)
{
    double gross;
    gross = hours * rate;
    return gross;
}
```

Figure 7-10 The CalcPay() method

Notice the return type double that precedes the method name in the method header. Also notice the return statement, which is the last statement within the method. A return statement causes a value to be sent back to the calling method; in the CalcPay() method, the value stored in gross is sent back to any method that calls the CalcPay()
# UNDERSTANDING IMPLICITLY TYPED VARIABLES

Implicitly typed variables are a new feature in C# 3. An implicitly typed variable has a data type that is inferred from the expression used to initialize the variable. To create an implicitly typed variable, you use a variable declaration with var as the data type. When you use an implicitly typed variable, the C# compiler decides on a data type for you. This process is called type inference. When you use an implicitly typed variable, an object’s set of allowed properties and methods is not fixed when the code is written but is determined when the program executes.

> TIP Using var to create implicitly typed variables is also called duck typing because it fits the phrase, “If it walks like a duck and quacks like a duck, I would call it a duck.” The phrase is attributed to an American writer and poet, James Whitcomb Riley, who lived from 1849 to 1916.

For example, in the following statement, money is implicitly typed as a double because the value assigned to the variable is a double:

```
var money = 1.99;
```

Because money is a double, you can, for example, perform arithmetic with it. If the declaration had been var money = “a dollar ninety-nine”;, then money would be a string and you could not perform arithmetic with it. The statement var money = 1.99; has exactly the same meaning as the following:

```
double money = 1.99;
```

Other examples of assigning values to implicitly typed variables include the following:

+   >> var age = 30; has the same meaning as int age = 30;
+   >> var name = "Roxy"; has the same meaning as string name = "Roxy";
+   >> var book = new Book(); has the same meaning as Book book = new Book();
+   >> var emp = new Employee(101, "Smith", 15.00); has the same meaning as Employee emp = new Employee(101, "Smith", 15.00);

> NOTE Although each of these uses of var is technically valid, you should not use var simply to avoid declaring a data type. The var keyword should be used only in specific situations, such as with LINQ statements.

In Chapter 5 you learned to use the foreach statement to process array elements. For example, the following code displays each double in the payRate array:

```
double[] payRate = {6.00, 7.35, 8.12, 12.45, 22.22};
foreach(double money in payRate)
Console.WriteLine("{0}", money.ToString("C"));
```

In this example, money is declared as a double and is used as the iteration variable—the variable that is used to hold each successive value in the array. Alternatively, you can declare the iteration variable in a foreach statement to be an implicitly typed local variable. In this
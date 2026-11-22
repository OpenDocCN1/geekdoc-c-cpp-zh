# Using switch Statement

When there are several options and you have to choose only one option from them, you can use the `switch` statement. Depending on the selected option, a particular task is performed. Task here represents one or more statements. Following is the general syntax for using the `switch` statement:

```
switch (variable) {
    case value 1: statements 1;
    case value 2: statements 2;
    case value 3: statements 3;
    :
    case value n : statements n;
    [default : default_statements;]
}
```

In the preceding syntax, depending on the value of the variable, a particular task (statement) is executed. If the variable value is equal to `value1`, statements1 will be executed. If the variable value is `value2`, statements2 will be executed, and so on. If the variable value is not equal to `value1`, `value2`, ... then none of the statements will execute. In that case, control comes to the `default` clause and the set of `default_statements` gets executed. In the preceding syntax, the default statement is enclosed in square bracket, `[]` because it is optional. It should be remembered that you cannot use all data types with switch statement. We can use `char`, `int`, `byte`, `short`, and `string` types only. Listing 16 shows how to use the switch statement in the `SwitchDemo.java` file (you can find the `SwitchDemo.java` file on the CD in the code/chapter 4 folder):

+   Listing 16: Using the switch Statement

```
class SwitchDemo {
    public static void main(String args[]) {
        char country='i'; // country is set to 'i'
        switch(country) {
            case 'a': System.out.println("America");
            case 'c': System.out.println("Canada");
            case 'i': System.out.println("India");
            case 'e': System.out.println("England");
            default: System.out.println("No Country");
        }
    }
}
```

In Listing 16, a variable of `char` type named `country` is declared and is initialized to `i`. Depending on the value stored in the variable `country`, `America` is displayed when the value is `a`; `Canada` is displayed when the value is `c`; `India` is displayed when the value is `i`; and `England` is displayed when the value is `e`. If the value of a country is neither of the specified values-`a`, `c`, `i` or `e`, then the value in the default statement is displayed. Figure 16 shows the output of Listing 16:
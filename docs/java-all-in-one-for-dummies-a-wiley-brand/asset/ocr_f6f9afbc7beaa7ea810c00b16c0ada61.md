# Intentionally Leaving Out a Break Statement

Although the most common cause of problems with the `switch` statement is accidentally leaving out a `break` statement at the end of a case group, sometimes you need to do it on purpose. Many applications have features that are progressively added based on a control variable. Your local car wash, for example, may sell several packages with different services, as in this table:

| Package | Services |
| :--- | :--- |
| A | Wash, vacuum, and hand-dry |
| B | Package A + wax |
| C | Package B + leather/vinyl treatment |
| D | Package C + tire treatment |
| E | Package D + new-car scent |

Listing 6-3 shows an application that displays all the products you get when you order a specific package. It works by testing the package codes in a `switch` statement in reverse order (starting with package E) and adding the products that come with each package to the `details` variable. None of the case groups except the last includes a `break` statement. As a result, control falls through each case group to the next group. Thus, once a case group has tested true, the rest of the case groups in the `switch` statement are executed.

# Listing 6-3: The Car Wash Application

```
import java.util.Scanner;

public class CarWashApp
{
    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        System.out.print(
            "The Car Wash application\n\n");
        System.out.print("Enter the package code: ");
        String s = sc.next();
        char p = s.charAt(0);

        String details = "";

        switch (p)
        {
            case 'E':
                details += "\nNew Car Scent, plus . . .\n";
```
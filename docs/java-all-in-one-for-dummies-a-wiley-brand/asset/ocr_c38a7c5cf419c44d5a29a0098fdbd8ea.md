+   4. Cast obj to a variable of your class; then compare the fields you want to base the return value on, and return the result.

Here's an example:

```
Employee emp = (Employee) obj;
return this.lastName.equals(emp.getLastName())
        && this.firstName.equals(emp.getFirstName());
```

Notice that the field comparisons for the String values use the equals method rather than ==. This is because you can't trust == to compare strings. If you need to compare primitive types, you can use ==. But you should use equals to compare strings and any other reference types.

Putting it all together, Listing 6-1 shows a program that compares two Employee objects by using a properly constructed equals method.

# Listing 6-1: Comparing Objects

```
public class TestEquality2
{
    public static void main(String[] args)
    {
        Employee emp1 = new Employee(
                "Martinez", "Anthony");
        Employee emp2 = new Employee(
                "Martinez", "Anthony");
        if (emp1.equals(emp2))
        {
            System.out.println(
                    "These employees are the same.");
        }
        else
        {
            System.out.println(
                    "These are different employees.");
        }
    }
}

class Employee
{
    private String lastName;
    private String firstName;

    public Employee(String lastName, String firstName)
    {
        this.lastName = lastName;
        this.firstName = firstName;
    }

    public String getLastName()
    {
        return this.lastName;
    }
```
```
/** Gets the employee's first name.
 * @return A string representing the employee's first
 * name.
 */
public String getFirstName()
{
    return this.firstName;
}
```

```
/** Sets the employee's first name.
 * @param firstName A String containing the
 * employee's first name.
 */
public void setFirstName(String firstName)
{
    this.firstName = firstName;
}
```

```
/** Gets the employee's salary.
 * @return A double representing the employee's salary.
 */
public double getSalary()
{
    return this.salary;
}
```

```
/** Sets the employee's salary.
 * @param lastName A double containing the employee's
 * salary.
 */
public void setSalary(double salary)
{
    this.salary = salary;
}
```

# Using the javadoc command

The javadoc command has a few dozen options you can set, making it a complicated command to use. However, you can ignore all these options to create a basic set of documentation pages. Just specify the complete path to all the Java files you want to create documentation for, like this:

```
javadoc com\loweWriter\payroll\*.java
```
```
Employee Employee::operator+(double raise)
{
    Employee temp;
    temp.idNum = idNum;
    temp.salary = salary + raise;
    return temp;
}
```

Figure 9-13 The operator+() function that adds an Employee and a double

When you add the operator+() function from Figure 9-8 to the Employee class and declare an Employee object named aClerk, then you can write a statement such as aClerk = aClerk + 50.00;. This statement increases the aClerk's salary by $50. Alternatively, the statement anotherClerk = aClerk + 50.00; retains the aClerk salary at its original value. Within the operator+() function, the temporary Employee object is assigned the aClerk's idNum and salary plus $50.00. The temporary object is returned to the calling function, where it is assigned to anotherClerk. In other words, the addition statement sets anotherClerk's idNum to aClerk's idNum, and anotherClerk's salary to $50.00 more than aClerk's salary. The aClerk object on the left side of the + in each expression is this object within the operator+() function. You can think of the aClerk object to the left of the + as “driving” the function. When the function returns the temp Employee object, then an Employee with an increased salary is returned to the calling function.

> When you write an operator function, you define the operator to mean whatever it should in your applications. For example, you might write an Employee class operator+() function to increase the idNum instead of the salary, or you might write it to increase the values in both fields.

You cannot overload operators that use only C++'s built-in data types. For example, you cannot overload the + that works with two doubles; a + operator between two doubles can only add two doubles. However, you can overload operators whose first operand is an object that is a built-in type and whose second operand is an object. For example, you can write a function that allows you to code aClerk = 50.00 + aClerk;, where the double is the driving operand in front of the + operator, but because you cannot modify the built-in data type's operations, you must make the operator function a friend function.

For example, Figure 9-14 shows an Employee class that includes a friend operator+() function; the shaded prototype shows that it accepts a double and an Employee as parameters and returns a double. The shaded function implementation shows how the double parameter and the salary field of the Employee parameter are added to produce a sum, which is the return value. In the main() function at the bottom of the figure, a double is added to an Employee. Figure 9-15 shows the output: the result is the sum of the double and the Employee's salary.
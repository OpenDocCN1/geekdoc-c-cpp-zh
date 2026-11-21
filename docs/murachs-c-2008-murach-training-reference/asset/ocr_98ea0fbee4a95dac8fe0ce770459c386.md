# The syntax of a for each loop

```
for each (type elementName in arrayName)
{
    statements
}
```

# Code that displays the numbers array in a message box

```
String^ numbersString = "";
for each (int number in numbers)
{
    numbersString += number + " ";
}
MessageBox::Show(numbersString, "Numbers Test");
```

![](bbox=[0.156, 0.31, 0.283, 0.415])

# Code that computes the average of the totals array

```
double sum = 0.0;
for each (double total in totals)
    sum += total;
double average = sum/totals->length;
```

# Code that displays the totals array in a message box

```
String^ totalsString = "";
for each (double total in totals)
    totalsString += total + "\n";
MessageBox::Show("The totals are: \n" + totalsString + "\n" +
    "Sum: " + sum + "\n" + "Average: " + average,
    "Totals Test");
```

![](bbox=[0.156, 0.65, 0.283, 0.83])

# Description

+   • You can use a for each loop to access each element of an array. You can also use for each loops to work with collections like the ones you'll learn about later in this chapter.
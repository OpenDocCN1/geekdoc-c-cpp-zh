```
int scale0 = num0.scale();
int scale1 = num1.scale();
int scale2 = num2.scale();
int scale3 = num3.scale();

System.out.println("Scale of " + num0 + " is " + scale0);
System.out.println("Scale of " + num1 + " is " + scale1);
System.out.println("Scale of " + num2 + " is " + scale2);
System.out.println("Scale of " + num3 + " is " + scale3);
```

When you run this code, the following lines appear on the console:

```
Scale of 1 is 0
Scale of 1.0 is 1
Scale of 1.00 is 2
Scale of 1.000 is 3
```

When you use addition and subtraction, the scale of the result is the largest scale between the two values that were added. If you add 25.0 to 1.625, the result is 26.625 with a scale of 3, because the result has three digits to the right of the decimal point.

With multiplication, the resulting scale is the sum of the scales of the two numbers. Thus 1.25 times 1.75 is 2.1875 with a scale of 4. Note that the scales are added even if the number ends with zeros. The result of 1.00 times 2.50, for example, is 2.5000 with a scale of 4.

With division, the scale is exactly what it needs to be to hold the result. The result of 25 divided by 5 is 5 with a scale of 0, but the result of 25 divided by 8 is 3.125 with a scale of 3.

# The how-to of rounding

Now that you know about scale, you can see how it plays an important role in rounding. When you say that you want to round a number to two decimal places, what you mean is that you want the result to have a scale of 2 — and that any digits past the second decimal digit should be used to decide whether to round the result up or down.

The BigDecimal class accomplishes this task by using the setScale method. The name of this method is a little misleading, so don’t be confused. Remember that BigDecimal objects are immutable, so calling the setScale method doesn’t change the scale of an existing BigDecimal object; instead, it creates a new BigDecimal object whose scale is different from that of the original. Here’s an example:

```
BigDecimal value1 = new BigDecimal("1.0000");
BigDecimal value2 = value1.setScale(2);
```

Here value2 is assigned the value 1.00 with the scale set to 2.
# # BigDecimal to the Rescue!

If you can’t use double for decimal values when you need accurate results, what can you use? Fortunately, the Java designers have provided a class that solves the problem for you. The BigDecimal class accurately represents a decimal number and provides methods you can use to perform arithmetic and do comparisons with the value.

Internally, the BigDecimal class represents decimal values by using integers. Because integer arithmetic isn’t prone to the same conversion errors that floating-point arithmetic is, the BigDecimal class can provide accurate results. In addition, the BigDecimal class uses some fancy coding tricks to store numbers of virtually any size. In fact, the BigDecimal class is quite capable of representing the national debt down to the penny.

Like strings, BigDecimal objects are immutable. After you create one, you can’t change its value. Many of the BigDecimal methods, however, perform some operation on the value (such as addition or subtraction) and return the result. Thus, you often find yourself writing statements like this one

```
totalSales = totalSales.add(quarterlySales);
```

Here, the add method of the BigDecimal totalSales is called, and the return value, which is a new BigDecimal object, is assigned back to totalSales.

# # Creating BigDecimal Objects

To create a BigDecimal object, you call one of the constructors listed in Table 6-1. Each of these constructors takes a value and converts it to a BigDecimal object.

| Constructor | Explanation |
| :--- | :--- |
| BigDecimal(double val) | Creates a BigDecimal from the double value. |
| BigDecimal(float val) | Creates a BigDecimal from the float value. |
| BigDecimal(int val) | Creates a BigDecimal from the int value. |
| BigDecimal(long val) | Creates a BigDecimal from the long value. |
| BigDecimal(String val) | Creates a BigDecimal from the String value. The string must contain a valid representation of a decimal number. |
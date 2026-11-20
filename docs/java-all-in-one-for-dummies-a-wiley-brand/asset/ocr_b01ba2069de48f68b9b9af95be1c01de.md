After these statements execute, the value of c is 3.

You can also use the remainder method to get the remainder from a division:

```
c = a.remainder(b);
```

Here the value of c is 2 . 5.

A common mistake among new users of the BigDecimal class is forgetting to assign the result of an arithmetic operation. You might stare at this code loop for hours, wondering why it doesn't seem to work:

![](bbox=[0.11, 0.26, 0.18, 0.34])

```
BigDecimal totalWinnings = new BigDecimal("1000.00");
BigDecimal winningsThisGame = new BigDecimal("200.00");
totalWinnings.add(winningsThisGame);
System.out.println(totalWinnings);
```

The third statement adds winningsThisGame to totalWinnings but discards the result. What you probably meant was this:

```
totalWinnings = totalWinnings.add(winningsThisGame);
```

# # BigDecimal reminds me of COBOL

I hate to admit it, but long ago, in a galaxy far away, I was a COBOL programmer. Call me crazy, but something about the arithmetic methods of BigDecimal reminds me of COBOL.

COBOL had separate statements for doing basic arithmetic operations. Thus you could write statements like this:

```
MULTIPLY SUBTOTAL BY TAX-RATE GIVING TAX.
ADD TAX TO SUBTOTAL GIVING TOTAL.
```

Many COBOL programs had long sections with page after page of statements like that.

The fact that you can't use BigDecimal in arithmetic expressions makes you spell out

calculations step by step, the way you had to in COBOL, as in this example:

```
tax = subTotal.multiply(taxRate);
total = subTotal.add(tax);
```

Sure, there are differences. COBOL was written in uppercase letters, and statements ended with periods; Java uses lowercase letters and semicolons. Oh, and there's the whole object-oriented thing, though I hear that the most recent versions of COBOL support it too.

Anyway, it takes me back to the days of Welcome Back, Kotter and disco. Sigh.
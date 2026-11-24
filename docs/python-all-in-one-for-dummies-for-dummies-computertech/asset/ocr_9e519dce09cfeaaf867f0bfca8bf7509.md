Here is how this code looks when executed:

```
Subtotal: $1,499.70
```

Perfect! That's exactly the format we want. So any time you want to show a number with commas in the thousands places and exactly two digits after the decimal point, use an f-string with the format string ,.2f.

# Formatting percent numbers

Now, suppose your app applies sales tax. This app needs to know the sales tax rate, which should be expressed as a decimal number. So if the sales tax rate is 6.5 percent, then it has to be written as 0.065 (or .065, if you prefer) in your code, like this:

```
sales_tax_rate = 0.065
```

It's the same amount with or without the leading zero, so just use whichever format works for you.

This number format is ideal for Python, and you wouldn't want to mess with that. But if you want to show that number to a human, simply displaying it with a print() function shows it exactly as Python stores it:

```
sales_tax_rate = 0.065
print(f"Sales Tax Rate {sales_tax_rate}")
Sales Tax Rate 0.065
```

When displaying the sales tax rate for people to read, you'll probably want to use the more familiar 6.5 percent rather than .065. You can use the same idea as with fixed numbers (.2f); however, don't use the f for "fixed numbers." Instead replace that with a % sign, like this:

```
print(f"Sales Tax Rate {sales_tax_rate: 2%}")
```

Running this code multiplies the sales tax rate by 100 and follows it with a % sign, as you can see in Figure 1-7.

In both of the preceding examples, we used 2 for the number of digits. But of course you can display any number of digits you want, from zero (none) to whatever level of precision you need. For example, using 1 .% as in the following:

```
print(f"Sales Tax Rate {sales_tax_rate: .1%}")
```
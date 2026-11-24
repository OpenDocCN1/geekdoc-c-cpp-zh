then format the width and alignment on this string. For example, here is how we could do the subtotal variable:

```
s_subtotal = "$" + f"{subtotal:, 2f}"
```

The subtotal is a number calculated by multiplying the quantity times the unit_price. The s"{subtotal:, 2f}" formats that number in the fixed two-decimal-places format with commas in the thousands places, like this:

```
1,596.40
```

This is a string rather than a number, because an f-string always produces a string. The app sticks a dollar sign on the front of that string using "$"+. So you end up with a string that looks like $1,596.40. We put this in a new variable named s_subtotal. (We added the leading s_ to remind us that this is the string equivalent of the subtotal number, not the original number.) Later in the format string we just give this a width and right-align it to that width using >9, like this:

```
Subtotal: {s_subtotal:>9}
```

When you use + with strings you concatenate (join together) the two strings. The + only does addition with numbers, not strings.

Figure 1-11 shows the whole kit-and-caboodle, including the output from running the code. All the numbers are right-aligned with the dollar signs in the usual place.

```
# Numbers add normally
unit_price = 40.95
quantity = 39
sales_tax_rate = 0.065
subtotal = quantity * unit_price
sales_tax = subtotal * sales_tax_rate
total = subtotal + sales_tax
# Known problem: floating point math with leading dollar signs
s_subtotal = "$" + f"{subtotal:, 2f}"
s_sales_tax = "$" + f"{sales_tax:, 2f}"
s_total = "$" + f"{total:, 2f}"
# Added the string with dollar sign already attached
print("Subtotal:", s_subtotal)
print("Sales Tax:", s_sales_tax)
print("Total:", s_total)
# Output:
Subtotal: $1,596.40
Sales Tax: $103.77
Total: $1,700.17
```

FIGURE 1-11: All the dollar amounts neatly aligned.
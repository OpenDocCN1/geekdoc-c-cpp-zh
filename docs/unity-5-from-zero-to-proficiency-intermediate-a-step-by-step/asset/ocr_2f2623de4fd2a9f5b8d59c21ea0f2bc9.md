```
const float VAT_RATE = 0.21f;
float priceBeforeVat = 23.0f
float priceAfterVat = pricebeforeVat * VAT_RATE;
```

In the previous code:

+   - We declare a **constant** float variable for the vat rate.
+   - We declare a **float** variable for the item's price before the vat.
+   - We calculate the item's price after adding tax.

> It is a very good coding practice to use constants for values that don't change across your programme. Using constants makes your code more readable; it saves work when you need to change a value in your code, and it also decreases possible occurrences of errors (e.g., for calculations).
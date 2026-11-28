compactly write extremely big or small numbers. A thorough discussion of scientific notation is beyond the scope of this book, but you can think of it as writing the zeroes in a number as a power of ten. Instead of 200, we could write $2 \times 10^{2}$. Instead of 200000, we could write $2 \times 10^{5}$. As the exponent grows by 1, the number of total digits also increases by 1. The exponent tells us the scale of the number.

The same technique can be used for very tiny numbers, though the exponent is negative. Instead of 0.02, we could write $2 \times 10^{-2}$. Instead of 0.00002, we could write $2 \times 10^{-5}$.

Now imagine what the numbers $2 \times 10^{30}$ and $2 \times 10^{-20}$ would look like when written the traditional way. With that image in your mind, let's look at what ranges the floating-point types can represent.

A **float** can store numbers as small as $3.4 \times 10^{-45}$ and as large as $3.4 \times 10^{38}$. That is small enough to measure quarks and large enough to measure the visible universe many times over. A **float** has 6 to 7 digits of precision, depending on the number, meaning it can represent the number 10000 and the number 0.0001, but does not quite have the resolution to differentiate between 10000 and 10000.0001.

A **double** can store numbers as small as $5 \times 10^{-324}$ and as large as $1.7 \times 10^{308}$, with 15 to 16 digits of precision.

A **decimal** can store numbers as small as $1.0 \times 10^{-28}$ and as large as $7.9 \times 10^{28}$, with 28 to 29 digits of precision.

I'm not going to write out all of those numbers in normal notation, but it is worth taking a moment to imagine what they might look like.

All three floating-point representations are similar in size, but seeing the exponents, you should have a feel for how they compare to each other. The **float** type uses the fewest bytes, and its range and precision are good enough for almost everything. The **double** type can store the biggest big numbers and the smallest small numbers with even more precision than a **float**. The **decimal** type's range is the smallest of the three but is the most precise and is great for calculations where accuracy matters (like financial or monetary calculations).

The table below summarizes how these types compare to each other:

| Type | Bytes | Range | Digits of Precision | Hardware Supported |
| :--- | :--- | :--- | :--- | :--- |
| **float** | 4 | $\pm 1.0 \times 10^{-45}$ to $\pm 3.4 \times 10^{38}$ | 7 | Yes |
| **double** | 8 | $\pm 5 \times 10^{-324}$ to $\pm 1.7 \times 10^{308}$ | 15-16 | Yes |
| **decimal** | 16 | $\pm 1.0 \times 10^{-28}$ to $\pm 7.9 \times 10^{28}$ | 28-29 | No |

Creating variables of these types is the same as any other type, but it gets more interesting when you make **float**, **double**, and **decimal** literals:

```
double number1 = 3.5623;
float  number2 = 3.5623f;
decimal number3 = 3.5623m;
```

If a number literal contains a decimal point, it becomes a **double** literal instead of an integer literal. Appending an **f** or **F** onto the end (with or without the decimal point) makes it a **float** literal. Appending an **m** or **M** onto makes it into a **decimal** literal. (The "m" is for "monetary" or "money." Financial calculations often need incredibly high precision.)
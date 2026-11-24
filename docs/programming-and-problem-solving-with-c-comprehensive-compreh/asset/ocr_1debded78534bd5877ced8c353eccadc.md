When an int variable or constant is defined, the interpretation of the number stored in that place is straightforward. When a float variable or constant is defined, the number stored there has both a whole number part and a fractional part, so it must be coded to represent both parts.

Let's see what such coded numbers might look like. The range of whole numbers we can represent with five digits is -99,999 through +99,999:

![](bbox=[0.125, 0.24, 0.52, 0.265])

![](bbox=[0.125, 0.285, 0.42, 0.31])

![](bbox=[0.125, 0.33, 0.52, 0.355])

Our precision (the number of digits we can represent) is five digits, and each number within that range can be represented exactly.

> Precision The maximum number of significant digits.

What happens if we allow one of those digits (the leftmost one, for example) to represent an exponent?

![](bbox=[0.125, 0.53, 0.36, 0.555])

Then +82345 represents the number +2345 x 10^8. The range of numbers we now can represent is much larger: -9999 x 10^9 through 9999 x 10^9 or

-9,999,000,000,000 through +9,999,000,000,000

However, our precision is now only four digits; that is, only four-digit numbers can be represented exactly in our system. What happens to numbers with more digits? The four leftmost digits are represented correctly, and the rightmost digits, or least significant digits, are lost (assumed to be 0). FIGURE G.1 shows what happens. Note that 1,000,000 can be represented exactly but -4,932,416 cannot, because our coding scheme limits us to four significant digits.
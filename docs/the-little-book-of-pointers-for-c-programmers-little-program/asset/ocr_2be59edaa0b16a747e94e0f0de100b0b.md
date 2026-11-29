# %p or %d?

It is generally considered that the ‘correct’ way to display pointer values or addresses in formatted strings is to use %p to show a hexadecimal value. However, in my examples I sometimes use %d to show decimal values. I do that because most people understand decimal values more easily than hexadecimal values.

This becomes more important later in the book when we need to see how many bytes separate one address from another. For example, look at these two hexadecimal values which represent memory addresses: 006FFE18, 006FFE2C. Unless you are very familiar with hexadecimal, it may not be obvious exactly how many bytes separate the second address from the first address.

Now look at these two decimal values which are exact equivalents of the hexadecimal values: 7339544, 7339564. It should be immediately clear that the second number is 20 greater than the first number. As these are addresses, we can see that the second address is separated by 20 bytes from the first address. When it is not important to count the bytes in this way, I may show the more conventional hexadecimal values.
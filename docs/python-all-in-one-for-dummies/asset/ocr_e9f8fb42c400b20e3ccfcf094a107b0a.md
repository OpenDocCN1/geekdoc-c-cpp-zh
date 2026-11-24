If you work with very large scientific numbers, you can put an `e` in a number to indicate the power of 10. For example, `23e1000` is a valid number, and will be treated as a float even if there's no decimal point. If you're familiar with scientific notation, you know `234e3` is `234,000` (replace the `e3` with three zeroes). If you're not familiar with scientific notation, don't worry about it. If you're not using it in your day-to-day work, chances are you'll never need it in Python either.

If you're not familiar with huge numbers, `234e1000` means `234 x 10^1000` (the letter `e` means "exponent." Also, when typing numbers greater than `999`, never include commas. For example, `1000` is correct, but `1,000` won't work. Similarly, `100000` would work for a million, but `1,000,000` would fail because of the commas.

# Complex numbers

Just about any kind of number can be expressed as an integer or a float, so being familiar with those is sufficient for just about everyone. Note, though, that Python also supports _complex numbers_. These bizarre little charmers always end with the letter `j`, which is the imaginary part of the number. If you have no idea what we're talking about, you're normal — only people deep in math land care about complex numbers. If you've never heard of them before now, chances are you won't be using them in your computer work or Python programming. But if you see something like `z = 2+3j`, that `j` after the `3` indicates that `3` is to be treated as imaginary.

# Words (strings)

Strings are sort of the opposite of numbers. With numbers, you can add, subtract, multiply, and divide because the numbers represent quantities. Strings are for just about everything else. A name, address, or kind of text you see every day would be a string in Python (and in computers in general). It's called a _string_ because it's a string of characters (letters, spaces, punctuation marks, and maybe some numbers). To us, a string usually has some meaning, such as a person's name or address. But computers don't have eyes to see with or brains to think with or any awareness that humans even exist, so to a computer, if a piece of information is not something on which it can do arithmetic, it's just a string of characters.

Unlike numbers, a string must always be enclosed in quotation marks. You can use either double (`"`) or single (`'`) quotation marks. All the following are valid strings:

```
"Hi there, I am a string"
'Hello world'
"123 Oak Tree Lane"
```
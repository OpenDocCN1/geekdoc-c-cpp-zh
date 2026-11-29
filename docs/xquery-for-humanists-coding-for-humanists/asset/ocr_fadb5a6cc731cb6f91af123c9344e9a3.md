# Chapter 8

+   1. As we noted at the beginning of this book, the primary reason that some seasoned programmers have become frustrated with XQuery is that they do not take the time to explore functional programming. They continually run up against limits imposed to the functional paradigm without understanding why those limits exist, and they become understandably aggravated. If you are already a programmer, we hope this chapter will prevent you from becoming one of those untutored coders.
+   
+   2. For that reason, it might be better to call variables identifiers since they do not vary. But we will stick with the traditional appellation since it is also used in the official XQuery specification.
+   
+   3. For a comprehensive book on regular expressions, see Jeffrey Friedl, *Mastering Regular Expressions*, 3rd. edition (Sebastopol, CA: O’Reilly Media, 2009).
+   
+   4. In fact, XQuery’s for clause was purportedly designed to look like a `for` loop in an imperative programming language.
+   
+   5. Of course, if we really need a counter, we could get one by adding at `$i` to the FLWOR expression, rewriting it as `for $seq at $i in 1 to 6`. As we have seen previously, the keyword `at` here creates a positional variable containing the position of an item in a sequence.
+   
+   6. See www.w3.org/TR/xquery-31/#dt-bindings-sequence.
+   
+   7. Specifically, if the sequence of words in our paragraph were bound to the variable `$words`, the expression `fn:sum($words ! string-length()) div fn:count($words)` would yield the answer. If you want to study a real-world (but more complex) example of a fold function, take a look at this implementation in XQuery of the Luhn algorithm: https://gist.github.com/CliffordAnderson/5879867. What is the Luhn algorithm? Have you ever wondered how a website knows whether your credit card number is valid or invalid before checking with the bank? That’s the Luhn algorithm in practice; see https://en.wikipedia.org/wiki/Luhn_algorithm. Our XQuery implementation depends on the `fn:fold-left()` function.
+   
+   8. We rounded the actual result to the nearest hundredth, here, since the actual number had eighteen decimal places. There’s no built-in function that lets us round to the nearest hundredth. To round a number to the hundredth, first multiply it by 100, apply the `fn:round()` function (which rounds to the closest number with no fractional part), and then divide back by 100.
+   
+   9. These numbers are the letters’ Unicode code points—a unique number that the Unicode standard gives to each character, and is used for sorting, among other things.
+   
+   10. It would also be possible to use a regular expression to capture the first and last letter without converting them to code points.
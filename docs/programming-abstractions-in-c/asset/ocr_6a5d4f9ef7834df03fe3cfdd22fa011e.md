Once you have coded and tested this function, write an overloaded version `string replaceAll(string str, string s1, string s2);` that replaces all instances of the string s1 with the replacement string s2.

+   11. The concept of a palindrome is often extended to full sentences by ignoring punctuation and differences in the case of letters. For example, the sentence

> > Madam, I'm Adam.

is a sentence palindrome, because if you only look at the letters and ignore any distinction between uppercase and lowercase letters, it reads identically backward and forward.

Write a predicate function `isSentencePalindrome(str)` that returns `true` if the string `str` fits this definition of a sentence palindrome. For example, you should be able to use your function to write a main program capable of producing the following sample run:

![](bbox=[0.38, 0.41, 0.82, 0.56])

+   12. Write a function `createRegularPlural(word)` that returns the plural of `word` formed by following these standard English rules:

+   a. If the word ends in s, x, z, ch, or sh, add es to the word.

+   b. If the word ends in a y preceded by a consonant, change the y to ies.

+   c. In all other cases, add just an s.

Write a test program and design a set of test cases to verify that your program works.

+   13. Like most other languages, English include two types of numbers. The **cardinal numbers** (such as *one, two, three,* and *four*) are used in counting; the **ordinal numbers** (such as *first, second, third,* and *fourth*) are used to indicate a position in a sequence. In text, ordinals are usually indicated by writing the
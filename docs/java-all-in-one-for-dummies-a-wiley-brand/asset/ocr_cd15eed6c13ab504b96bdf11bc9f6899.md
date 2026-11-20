# # Chapter 3: Using Regular Expressions

# ## In This Chapter

+   - Introducing regular expressions
+   - Trying out regular expressions with a helpful program
+   - Creating simple expressions that match patterns of characters
+   - Using regular expression features such as custom classes, quantifiers, and groups
+   - Using regular expressions with the String class
+   - Using the Pattern and Matcher classes for more-extensive regular expressions

**R**egular expressions are not expressions that have a lot of fiber in their diet. Instead, a _regular expression_ is a special type of pattern-matching string that can be very useful for programs that do string manipulation. Regular expression strings contain special pattern-matching characters that can be matched against another string to see whether the other string fits the pattern. Regular expressions are very handy for doing complex data validation — for making sure that users enter properly formatted phone numbers, e-mail addresses, or Social Security numbers, for example.

Regular expressions are also useful for many other purposes, including searching text files to see whether they contain certain patterns (can you say, Google?), filtering e-mail based on its contents, or performing complicated search-and-replace functions.

In this chapter, you find out the basics of using regular expressions. I emphasize size validation and focus on comparing strings entered by users against patterns specified by regular expressions to see whether they match up. For more complex uses of regular expressions, you have to turn to a more extensive regular expression reference. You can find several in-depth tutorials using a search engine such as Google; search for **regular expression tutorial**.

Regular expressions are constructed in a simple but powerful mini-language, so they’re like little programs unto themselves. Unfortunately, this mini-language is terse — very terse — to the point of sometimes being downright arcane. Much of it depends on single characters packed with meaning that’s
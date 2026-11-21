# How to include special characters in strings

Figure 4-9 shows two techniques that you can use to include certain types of special characters within a string. In particular, this figure shows how to include backslashes, quotation marks, and control characters such as new lines, tabs, and returns.

One technique you can use to include these characters in a string is to use the escape sequences shown in this figure. Although these escape sequences are the ones you’ll use most often, C# provides other escape sequences for hexadecimal and Unicode characters.

If you’re assigning a string literal to a string, you may prefer to use a verbatim string literal instead of escape sequences. To use a verbatim string literal, you code an @ sign before the opening quote for the string. Then, you can enter backslashes, tabs, and new line characters between the opening and closing quotes. For example, you can use the Enter key to enter one or more new line characters. Then, the verbatim string literal will span two or more lines.

Although verbatim string literals work well for literals that include backslashes and single quotes, a complication occurs when you need to include a double quote in the literal. That’s because double quotes are used to indicate the beginning and end of the literal. To include a double quote in a verbatim string literal, then, you must enter two double quotes.

At this point, you may be wondering when you should use escape sequences to include special characters in a string and when you should use verbatim string literals. The answer is that each technique is appropriate for certain types of coding situations. For example, verbatim string literals work well for coding file locations. On the other hand, it’s often easier to use escape sequences to include new line characters and tabs in a string. Because of that, you’ll want to become familiar with both techniques. Then, you can decide which technique works best for a given situation.
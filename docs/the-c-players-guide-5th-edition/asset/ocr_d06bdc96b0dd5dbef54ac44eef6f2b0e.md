it apart, and transforming it into other data is called parsing. The Convert class is a great starting point for parsing text, though we will also learn additional parsing tools over time.

# Parse Methods

Some C# programmers prefer an alternative to the Convert class. Many of these types have a Parse method to convert a string to the type. For example:

```
int number = int.Parse("9000");
```

Some people prefer this style over the mostly equivalent Convert.ToInt32. I'll generally use the Convert class in this book. But feel free to use this second approach if you prefer it.

| Knowledge Check | Type System | 25 XP |
| :--- | :--- | :---: |

Check your knowledge with the following questions:

1. True/False. The int type can store any possible integer.
2. Order the following by how large their range is, from smallest to largest: short, long, int, byte.
3. True/False. The byte type is signed.
4. Which can store higher numbers, int or uint?
5. What three types can store floating-point numbers?
6. Which of the options in question 5 can hold the largest numbers?
7. Which of the options in question 5 is the most precise?
8. What type does the literal value "8" (including the quotes) have?
9. What type stores true or false values?

Answers: (1) false. (2) byte, short, int, long. (3) false. (4) uint. (5) float, double, decimal. (6) double. (7) decimal. (8) string. (9) bool.

The following page contains a diagram that summarizes the C# type system. It includes everything we have discussed in this level and quite a few other types and categories we will discuss in the future.
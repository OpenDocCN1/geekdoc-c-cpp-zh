**note** The for-in loop in some languages (for example JavaScript) has a bad reputation for being very slow to run. This is not the case in Object Pascal, where is takes about the same time of a corresponding standard for loop. To prove this, I added to the LoopTest application project some timing code, which first creates a string of 30 million elements and later scans it with both types of loops (doing a very simple operation at each iteration. The difference in speed is about 10% in favor of the classic for loop (62 milliseconds vs. 68 milliseconds on my Windows machine).

# # While and Repeat Statements

The idea behind the while-do and the repeat-until loops is repeating the execution of a code block over and over until a given condition is met. The difference between these two words is that condition is checked at the beginning or at the end of the loop. In other words, the code block of the repeat statement is always executed at least once.

**note** Most other programming languages have only one type of open looping statement, generally called and behaving like a while loop. The C language syntax has the same two option as the Pascal syntax, with the while and do-while cycles. Notice, though, that they use the same logical condition, differently from the repeat-until loop that has a reverse condition.

You can easily understand why the repeat loop is always executed at least once, by looking at a simple code example:

```
while (I <= 100) and (J <= 100) do
begin
  // use I and J to compute something...
  I := I + 1;
  J := J + 1;
end;

repeat
  // use I and J to compute something...
  I := I + 1;
  J := J + 1;
until (I > 100) or (J > 100);
```

**note** You will have noticed that in both the while and repeat conditions I have enclosed the “sub-conditions” in parentheses. It is necessary in this case, as the compiler will execute or before performing the comparisons (as I covered in the section about operators of Chapter 2).

If the initial value of I or J is greater than 100, the while loop is completely skipped, while statements inside the repeat loop are executed once anyway.
# Checkpoint

4.23 The following truth table shows various combinations of the values true and false connected by a logical operator. Complete the table by indicating if the result of such a combination is true or false.

| Logical Expression | Result (true or false) |
|---|---|
| true && false | |
| true && true | |
| false && false | |
| true || false | |
| true || true | |
| false || false | |
| !true | |
| !false | |

4.24 If a = 2, b = 4, and c = 6, indicate whether each of the following conditions is true or false:
A) (a == 4) || (b > 2)
B) (6 <= c) && (a > 3)
C) (1 != b) && (c != 3)
D) (a >= -1) || (a <= b)
E) !(a > 2)

4.25 If a = 2, b = 4, and c = 6, is the following expression true or false?
(b > a) || (b > c) && (c == 5)

4.26 Rewrite the following using the ! operator so that the logic remains the same.
if (activeEmployee == false)

# 4.8 Validating User Input

**CONCEPT:** As long as the user of a program enters bad input, the program will produce bad output. Programs should be written to filter out bad input.

A famous saying of the computer world is “garbage in, garbage out.” The integrity of a program’s output is only as good as its input, so you should try to make sure garbage does not go into your programs. Input validation is the process of inspecting information given to a program by the user and determining if it is valid. A good program should give clear instructions about the kind of input that is acceptable, but still not assume the user has followed those instructions. Here are just a few examples of input validations performed by programs:

+   • Numbers are checked to ensure they are within a range of possible values. For example, there are 168 hours in a week. It is not possible for a person to be at work longer than 168 hours in one week.
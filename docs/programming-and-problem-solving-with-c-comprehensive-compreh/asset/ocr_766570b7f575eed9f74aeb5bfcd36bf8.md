![](bbox=[0.39, 0.13, 0.61, 0.27])

In most cases, you can write a logical expression directly from an English statement or mathematical term in an algorithm. But you have to watch out for some tricky situations. Remember our sample logical expression: `midtermGrade == 'A' || finalGrade == 'A'`

In English, you would be tempted to write this expression: “Midterm grade or final grade equals A.” In C++, you can’t write the expression as you would in English. That is, `midtermGrade || finalGrade == 'A'`

won’t work because the `||` operator is connecting a **char** value (`midtermGrade`) and a logical expression (`finalGrade == 'A'`). The two operands of `||` should be logical expressions. (Note that this expression is wrong in terms of logic, but it isn’t “wrong” to the C++ compiler. Recall that the `||` operator may connect two expressions of any data type, so this example won’t generate a syntax error message. The program will run, but it won’t work the way you intended.) A variation of this mistake is to express the English assertion “_i_ equals either 3 or 4” as follows: `i == 3 || 4`

Again, the syntax is correct but the semantics are not. This expression always evaluates to **true**. The first subexpression, `i == 3`, may be **true** or **false**. But the second subexpression, `4`, is nonzero and, therefore, is coerced to the value **true**. Thus the `||` operator causes the entire expression to be **true**. We repeat: Use the `||` operator (and the `&&` operator) only to connect two logical expressions. Here’s what we want: `i == 3 || i == 4`

In math books, you might see a notation like this:
12 < y < 24

which means “_y_ is between 12 and 24.” This expression is legal in C++ but gives an unexpected result. First, the relation `12 < y` is evaluated, giving the result **true** or **false**. The computer then coerces this result to 1 or 0 to compare it with the number 24. Because both 1 and 0 are less than 24, the result is always **true**. To write the expression correctly in C++, you must use the `&&` operator as follows: `12 < y && y < 24`

# Relational Operators with Floating-Point Types

So far, we’ve talked about comparing **int**, **char**, and **string** values. Here we look at **float** values.

Do not compare floating-point numbers for equality. Because small errors in the rightmost decimal places are likely to arise when calculations are performed
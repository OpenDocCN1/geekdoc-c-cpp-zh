(11)
E => E_i
----------------
E '-=' E => V '-=' E_1

(12)
E => E_i
----------------
V '*' E => V '*' E_1

(13)
E => E_1
----------------
'( E ')' => '( E_1 ')'

(14)
E => E_1, E => E_2
---------------------
E => E_2

Rules 1 through 6 are all axioms. Rules 1 and 2 express the reduction of digits and numbers to values: '0' => 0 states that the **character** '0' (a syntactic expression) reduces to the **value** 0 (a semantic entity). Rules 3, 4, and 5 say that whenever we have an expression that consists of two values and an operator symbol, we can reduce that expression to a value by applying the appropriate operation whose symbol appears in the expression. Rule 6 says that if an expression consists of a pair of parentheses surrounding a value, then the parentheses can be dropped.

The remainder of the reduction rules are inferences that allow the reduction machine to combine separate remainders together to achieve further reductions. Rules 7, 8, and 9 express the fact that, in an expression that consists of an operation applied to other expressions, the left subexpression may be reduced by itself and that reduction substituted into the larger expression. Rules 10 through 12 express the fact that, once a value is obtained for the left subexpression, the right subexpression may be reduced. Rule 13 says that we can first reduce the inside of an expression consisting of parentheses surrounding another expression. Finally, rule 14 expresses the general fact that reductions can be performed stepwise (sometimes called the **transitivity** rule for reductions).

Let us see how these reduction rules can be applied to a complicated expression to derive its value. Take, for example, the expression 2 * (3 + 4) - 5. To show each reduction step clearly, we surround each character with quotation marks within the reduction steps.
We first reduce the expression 3 + 4 as follows:
'3' '+' '4' => 3 '+' '4'                   (Rules 1 and 7)
=> 3 '+' 4                               (Rules 1 and 10)
=> 3 + 4 = 7                             (Rule 3)

Hence by rule 14, we have '3' + '+' '4' => 7. Continuing,
'( '3' '+' '4' ')' => '( 7 )'             (Rule 13)
=> 7                                     (Rule 6)

Now we can reduce the expression 2 * (3 + 4) as follows:
'2' '*' '( '3' '+' '4' ')' => 2 '*' '( '3' '+' '4' ')'   (Rules 1 and 9)
=> 2 '*' '7'                                         (Rule 12)
=> 2 * 7 = 14                                        (Rule 5)
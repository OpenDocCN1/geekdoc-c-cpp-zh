The advantage of switch over if is that it leads to a more structured program and the level of indentation is manageable, more so, if there are multiple statements within each case of a switch.

+   (g) We can check the value of any expression in a switch. Thus, the following switch statements are legal:

```
switch( i + j * k )
switch( 23 + 45 % 5 * 6 )
switch( j + 45 & 8 + 3 )
```

Expressions can also be used in cases provided they are constant expressions. Thus, case 3 + 7 is correct, however, case a + b is incorrect.

+   (h) The break statement when used in a switch takes the control outside the switch. However, use of continue will not take the control to the beginning of switch, as one is likely to believe.

+   (i) In principle, a switch may occur within another, but in practice, this is rarely done. Such statements would be called nested switch statements.

+   (j) The switch statement is very useful while writing menu driven programs. This aspect of switch is illustrated in Programs section of this chapter.

# switch versus if-else Ladder

There are some things that you simply cannot do with a switch. These are:

+   (a) A float expression cannot be tested using a switch.

+   (b) Cases can never have variable expressions as in case a + 3 :.

+   (c) Multiple cases cannot use same expressions. Thus the following switch is illegal:

```
switch( a )
case 3:
case 4:
default:
break;
```
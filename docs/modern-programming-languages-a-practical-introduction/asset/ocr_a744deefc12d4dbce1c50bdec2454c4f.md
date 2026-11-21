```
errorMessage = "Expected a number.";
else errorMessage =
"Expected a " + (char) token + ".";
return;
}
// Now advance to the next token.
lexer.advance();
errorMessage = lexer.getErrorMessage();
}
```

```
/**
* Parse an expression. If any error occurs we
* return immediately.
*
* @return the double value of the expression
* or garbage in case of errors.
*/
private double parseExpression() {
// <expression> :=
// <mulexp> { ('+' <mulexp>) | ('-' <mulexp>) }
double result = parseMulexp();
if (errorMessage != null) return result;
while (true) {
if (lexer.nextToken() == '+') {
match('+');
if (errorMessage != null) return result;
result += parseMulexp();
if (errorMessage != null) return result;
}
else if (lexer.nextToken() == '-') {
match('-');
if (errorMessage != null) return result;
result -= parseMulexp();
if (errorMessage != null) return result;
}
else return result;
}
}
```

```
/**
* Parse a mulexp, a subexpression at the precedence level
* of * and /. If any error occurs we return immediately.
*
```
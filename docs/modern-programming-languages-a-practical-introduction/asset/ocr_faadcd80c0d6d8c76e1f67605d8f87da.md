```
// <rootexp> ::= number

else if (lexer.nextToken() == CalcLexer.NUMBER_TOKEN) {
    result = lexer.getNum();
    if (errorMessage != null) return result;
    match(CalcLexer.NUMBER_TOKEN);
    if (errorMessage != null) return result;
}

else {
    errorMessage =
        "Expected a number or a parenthesis.";
}

return result;
}
```

Although this calculator works, it would benefit from the use of exception handling. As you see when you read the code, it uses the error-flagging technique. In many places a method is invoked and then a check is made afterward to see whether an error occurred.

Modifying both CalcParser and CalcLexer so that they handle errors internally by throwing checked exceptions. To get started, create a new class CalcError that extends Exception. Whenever an error is first detected, modify the code to make it throw new CalcError(message), where message is the error message you want to use. Do not change the interface CalcParser presents to its clients; the client of CalcParser should not receive CalcError exceptions and should still use the getErrorMessage method of the CalcParser to check for errors. But internally, you should be able to eliminate almost all other references to the errorMessage instance variable in CalcParser, and you should be able to entirely eliminate the errorMessage instance variable in CalcLexer. Hint: The program should become noticeably shorter and simpler as a result. If not—if it seems to be getting longer and more complicated—you are doing something wrong.

You can test your CalcParser and CalcLexer by adding a simple main method to CalcParser, such as this one:

```
public static void main(String[] args) {
    CalcParser p = new CalcParser(args[0]);
    if (p.getErrorMessage() == null)
        System.out.println(p.getValue());
    else System.out.println(p.getErrorMessage());
}
```
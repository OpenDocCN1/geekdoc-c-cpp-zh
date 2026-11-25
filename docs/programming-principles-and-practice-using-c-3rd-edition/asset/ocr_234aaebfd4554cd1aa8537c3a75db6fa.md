program until we have it in a state suitable for someone else to take over maintenance. Except for the almost total absence of comments, the calculator code really isn't that bad, but let's do a bit of cleanup.

# 6.6.1 Symbolic constants

Looking back, we find the use of '8' to indicate a Token containing a numeric value odd. It doesn't really matter what value is used to indicate a number Token as long as the value is distinct from all other values indicating different kinds of Tokens. However, the code looks a bit odd and we had to keep reminding ourselves in comments:

```
case '8':
    return t.value;    // we use '8' to represent a number
case '-':
    return -primary();
```

To be honest, we also made a few mistakes, typing '0' rather than '8', because we forgot which value we had chosen to use. In other words, using '8' directly in the code manipulating Tokens was sloppy, hard to remember, and error-prone; '8' is one of those "magic constants" we warned against in §3.3.1. What we should have done was to introduce a symbolic name for the constant we used to represent a number.

```
constexpr char number = '8'; // t.kind=number means that t is a number Token
```

The constexpr modifier (§3.3.1) simply tells the compiler that we are defining an object that is not supposed to change: for example, an assignment number='0' would cause the compiler to give an error message. Given that definition of number, we don't have to use '8' explicitly anymore. The code fragment from primary above now becomes

```
case number:
    return t.value;    // return the number's value
case '-':
    return -primary();
```

This requires no comment. We should not say in comments what can be clearly and directly said in code. Repeated comments explaining something are often an indication that the code should be improved.

Similarly, the code in Token_stream::get() that recognizes numbers becomes

```
case '-':
    case '0': case '1': case '2': case '3': case '4':
    case '5': case '6': case '7': case '8': case '9':
    {
        cin.putback(ch);    // put digit back into the input stream
        double val;
        cin >> val;    // read a floating-point number
        return Token{number,val};
    }
```

We could consider symbolic names for all tokens, but that seems overkill. After all, '(' and '+' are about as obvious a notation for ( and + as anyone could come up with. Looking through the tokens, only ';' for "print" (or "terminate expression") and 'q' for "quit" seem arbitrary. Why not 'p' and
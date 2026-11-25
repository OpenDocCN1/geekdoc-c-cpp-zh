# ## 7.6 Cleaning up the code

We have made several changes to the code. They are, we think, all improvements, but the code is beginning to look a bit messy. Now is a good time to review the code to see if we can make it clearer and shorter, add and improve comments, etc. In other words, we are not finished with the program until we have it in a state suitable for someone else to take over maintenance. Except for the almost total absence of comments, the calculator code really isn’t that bad, but let’s do a bit of cleanup.

# ### 7.6.1 Symbolic constants

Looking back, we find the use of ‘8’ to indicate a Token containing a numeric value odd. It doesn’t really matter what value is used to indicate a number Token as long as the value is distinct from all other values indicating different kinds of Tokens. However, the code looks a bit odd and we had to keep reminding ourselves in comments:

```
```cpp
case '8':
    return t.value;    // we use '8' to represent a number
case '-':
    return -primary();
```
```

To be honest, we also made a few mistakes, typing ‘0’ rather than ‘8’, because we forgot which value we had chosen to use. In other words, using ‘8’ directly in the code manipulating Tokens was sloppy, hard to remember, and error-prone; ‘8’ is one of those “magic constants” we warned against in §4.3.1. What we should have done was to introduce a symbolic name for the constant we used to represent a number:

```
```cpp
const char number = '8';    // t.kind==number means that t is a number Token
```
```

The const modifier simply tells the compiler that we are defining an object that is not supposed to change; for example, an assignment number=‘0’ would cause the compiler to give an error message. Given that definition of number, we don’t have to use ‘8’ explicitly anymore. The code fragment from primary above now becomes

```
```cpp
case number:
    return t.value;    // return the number's value
case '-':
    return -primary();
```
```

This requires no comment. We should not say in comments what can be clearly and directly said in code. Repeated comments explaining something are often an indication that the code should be improved.
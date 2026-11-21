
## A property of the regular expression validator

| Property | Description |
|---|---|
| ValidationExpression | A string that specifies a regular expression. The regular expression defines a pattern that the input data must match to be valid. |

## The Regular Expression Editor dialog box

![](img/5cb033197cf93d63092d2de16fc45438_280_0.png)

## A regular expression validator that validates five-digit numbers

```asp
<asp:TextBox ID="txtZipCode" runat="server"></asp:TextBox>
<asp:RegularExpressionValidator ID="revZipCode" runat="server"
    ControlToValidate="txtZipCode" CssClass="text-danger"
    ValidationExpression="\\d{5}"
    ErrorMessage="Must be a five-digit U.S. zip code.">
</asp:RegularExpressionValidator>
```

## A regular expression validator that validates U.S. phone numbers

```asp
<asp:TextBox ID="txtPhone" runat="server"></asp:TextBox>
<asp:RegularExpressionValidator ID="revPhone" runat="server"
    ControlToValidate="txtPhone" CssClass="text-danger"
    ValidationExpression="((\\\(\\d{3}\\\)) ?)|(\\\(\\d{3}-)\\\))?\\d{3}-\\d{4}"
    ErrorMessage="Must be a valid U.S. phone number.">
</asp:RegularExpressionValidator>
```

## Description

- The regular expression validator matches the user’s entry with the pattern specified by the regular expression in the ValidationExpression property. If the entry doesn’t match the pattern, the validation fails. If the user doesn’t enter a value, the validation test passes.
- ASP.NET provides some common regular expressions that you can access from the Regular Expression Editor. To display its dialog box, select the validation control in the Designer, select the ValidationExpression property in the Properties window, and click its ellipsis button.
- You can also use the Regular Expression Editor to create a custom expression that’s based on a standard expression. To do that, select the standard expression and then edit it in the Validation Expression text box.

## How to create regular expressions

Figure 7-8 presents the basic elements of regular expressions. Although the .NET Framework provides many other elements that you can use in regular expressions, you can create expressions of considerable complexity using just the ones shown here. In fact, all of the standard expressions provided by ASP.NET use only these elements.

To start, you can specify any ordinary character, such as a letter or a decimal digit. If a character must be an A, for example, you just include that character in the expression. To include a character other than an ordinary character, you must precede it with a backslash. For example, \( specifies that the character must be a left parenthesis, \] specifies that the character must be a right bracket, and \\ specifies that the character must be a backslash. A backslash that's used in this way is called an escape character.

You can also specify a character class, which consists of a set of characters. For example, \d indicates that the character must be a decimal digit, \w indicates that the character must be a word character, and \s indicates that the character must be a whitespace character. The uppercase versions of these elements—\D, \W, and \S—match any character that is not a decimal digit, word character, or whitespace character.

To create a list of possible characters, you enclose them in brackets. For example, [abc] specifies that the character must be the letter a, b, or c, and [a-z] specifies that the character must be a lowercase letter. One common construct is [a-zA-Z], which specifies that the character must be a lowercase or uppercase letter.

You can also use quantifiers to indicate how many of the preceding element the input data must contain. To specify an exact number, you just code it in braces. For example, \d{5} specifies that the input data must be a five-digit number. You can also specify a minimum number and a maximum number of characters. For example, \w{6,20} specifies that the input data must contain from six to twenty word characters. You can also omit the maximum number to require just a minimum number of characters. For example, \w{6,} specifies that the input data must contain at least 6 word characters. You can also use the *, ?, and + quantifiers to specify zero or more, zero or one, or one or more characters.

If the input data can match one or more patterns, you can use the vertical bar to separate elements. For example, \w+|\s{1} means that the input data must contain one or more word characters or a single whitespace character.

To create groups of elements, you use parentheses. Then, you can apply quantifiers to the entire group or you can separate groups with a vertical bar. For example, (AB)|(SB) specifies that the input characters must be either AB or SB. And (\d{3}-)? specifies that the input characters must contain zero or one occurrence of a three-digit number followed by a hyphen.

This of course is just an introduction to regular expressions. For more information, try searching the Internet. The information is plentiful, and you can probably find an example of an expression that does just what you're looking for.

## Common regular expression elements

| Element | Description |
|---|---|
| Ordinary character | Matches any character other than . , $, ^, [, {, (, \|, ), *, +, ?, or \\. |
| \\ | Matches the character that follows. |
| \\d | Matches any decimal digit (0-9). |
| \\D | Matches any character other than a decimal digit. |
| \\w | Matches any word character (a-z, A-Z, and 0-9). |
| \\W | Matches any character other than a word character. |
| \\s | Matches any white space character (space, tab, new line, etc.). |
| \\S | Matches any character other than a whitespace character. |
| [abcd] | Matches any character included between the brackets. |
| [^abcd] | Matches any character that is not included between the brackets. |
| [a-z] | Matches any characters in the indicated range. |
| {n} | Matches exactly n occurrences of the preceding element or group. |
| {n, } | Matches at least n occurrences of the preceding element or group. |
| {n,m} | Matches at least n but no more than m occurrences of the preceding element. |
| * | Matches zero or more occurrences of the preceding element. |
| ? | Matches zero or one occurrence of the preceding element. |
| + | Matches one or more occurrences of the preceding element. |
| \| | Matches any of the elements separated by the vertical bar. |
| ( ) | Groups the elements that appear between the parentheses. |

## Examples of regular expressions

| Expression | Example | Description |
|---|---|---|
| \\d{3} | 289 | A three digit number. |
| \\w{8,20} | Frankenstein | At least eight but no more than twenty word characters. |
| \\d{2}-\\d{4} | 10-3944 | A two-digit number followed by a hyphen and a four-digit number. |
| \\w{1,8}\\.\\w{1,3} | freddy.jpg | Up to eight letters or numbers, followed by a period and up to three letters or numbers. |
| (AB) | (SB)-\\d{1,5} | SB-3276 | The letters AB or SB, followed by a hyphen and a one- to five-digit number. |
| \\d{5} (-\\d{4})? | 93711-2765 | A five-digit number, optionally followed by a hyphen and a four-digit number. |
| \\w*\\d\\w* | arm01 | A text entry that contains at least one numeral. |
| [xyz]\\d{3} | x023 | The letter x, y, or z, followed by a three-digit number. |

## Description

- For more information and for specific types of expressions, you can search the Internet.

## How to use a custom validator

If none of the other validators provide the data validation that your program requires, you can use a custom validator. Then, you can code your own validation routine that's executed when the page is submitted to the server.

Figure 7-9 shows how you use a custom validator. In this example, a custom validator is used to check that a value entered by the user is a prime number. To do that, the code includes an event handler for the ServerValidate event of the custom validator. This event occurs whenever validation is performed on the server, which means it's done when the form is submitted

When the ServerValidate event occurs, the event handler receives an argument named args that you can use to validate the data the user entered. The Value property of this argument contains the user's entry. Then, the event handler can perform the tests that are necessary to determine if this value is valid. If it is valid, the event handler assigns a True value to the IsValid property of the args argument so the validator passes its test. If it isn't valid, the event handler assigns a False value to the IsValid property of this argument so the validator doesn't pass its test. This causes the error message specified by the validator to be displayed in the browser.

In this figure, for example, the event handler calls a private method named IsPrimeNumber that returns a Boolean value. Although this method isn't shown here, all you need to know is that it does some calculations to determine if the number it receives is a prime number. If it is, this method returns a value of True. Otherwise, it returns a value of False. In either case, the returned value is assigned to the IsValid property of the args argument.

In addition to writing validation code that's executed on the server, you can include optional client-side validation code for a custom validator. That way, a round trip to the server isn't required for the validation to be done.

To use client-side validation, you start by coding a JavaScript function that tests if a value is valid. This is illustrated in the third example in this figure. Then, you identify that function on the ClientValidationFunction property of the validator.

Notice here that the JavaScript function must accept two arguments just like the C# event handler. Then, you can use the Value property of the second argument to get the value the user entered, and you can use the IsValid property to indicate whether the value passes the test. Also notice that this function and the function it calls are coded within a script element. This element can be coded in the head element along with the other script elements. Alternatively, you can store the JavaScript in a separate file. Then, this file must be identified by a script tag in the aspx file just like the other JavaScript files.

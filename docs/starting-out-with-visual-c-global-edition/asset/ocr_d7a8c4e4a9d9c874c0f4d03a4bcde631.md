# Table 8-1 Some of the character testing methods (continued)

| Method | Description |
| :--- | :--- |
| `char.IsUpper(ch)` | The argument `ch` is a character. The method returns `true` if `ch` is an uppercase letter or `false` otherwise.<br>Example:<br>`string str = "Hello World";`<br>`if (char.IsUpper(str[0]))`<br>`{`<br>` MessageBox.Show("Character 0 is " +`<br>` "uppercase.");`<br>`}` |
| `char.IsUpper(str, index)` | The argument `str` is a string, and `index` is the position of a character within `str`. The method returns `true` if the specified character is an uppercase letter or `false` otherwise.<br>Example:<br>`string str = "Hello World";`<br>`if (char.IsUpper(str, 0))`<br>`{`<br>` MessageBox.Show("Character 0 is " +`<br>` "uppercase.");`<br>`}` |
| `char.IsWhiteSpace(ch)` | The argument `ch` is a character. The method returns `true` if `ch` is a white-space character or `false` otherwise. (White-space characters are the space, tab, linefeed, carriage-return, formfeed, vertical-tab, and newline characters.)<br>Example:<br>`string str = " ";`<br>`if (char.IsWhiteSpace(str[0]))`<br>`{`<br>` MessageBox.Show("Character 0 is " +`<br>` "whitespace.");`<br>`}` |
| `char.IsWhiteSpace(str, index)` | The argument `str` is a string, and `index` is the position of a character within `str`. The method returns `true` if the specified character is a white-space character or `false` otherwise. (White-space characters are the space, tab, linefeed, carriage-return, formfeed, vertical-tab, and newline characters.)<br>Example:<br>`string str = " ";`<br>`if (char.IsWhiteSpace(str, 0))`<br>`{`<br>` MessageBox.Show("Character 0 is " +`<br>` "whitespace.");`<br>`}` |

In Tutorial 8-1, you use several of the character testing methods in an application that validates passwords.
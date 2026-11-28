```
84    // Validate the password.
85    if (password.Length >= MIN_LENGTH &&
86        NumberUpperCase(password) >= 1 &&
87        NumberLowerCase(password) >= 1 &&
88        NumberDigits(password) >= 1)
89    {
90        MessageBox.Show("The password is valid.");
91    }
92    else
93    {
94        MessageBox.Show("The password does not meet " +
95            "the requirements.");
96    }
97    }
98
99    private void exitButton_Click(object sender, EventArgs e)
100    {
101        // Close the form.
102        this.Close();
103    }
104 }
105 }
```

# Character Case Conversion

The char data type also provides the ToLower and ToUpper methods listed in Table 8-2 for converting the case of a character. Each method accepts a char argument and returns a char value.

# Table 8-2 Character case conversion methods

| Method | Description |
| :--- | :--- |
| char.ToLower(ch) | The argument ch is a character. The method returns the lowercase equivalent of ch. |
| char.ToUpper(ch) | The argument ch is a character. The method returns the uppercase equivalent of ch. |

If the ToLower method's argument is an uppercase character, the method returns the lowercase equivalent. For example, look at the following code. The statement in line 2 assigns the character 'a' to the letter variable.

```
1 string str = "ABC";
2 char letter = char.ToLower(str[0]);
```

If the argument is already lowercase, the ToLower method returns it unchanged.

If the ToUpper method's argument is a lowercase character, the method returns the uppercase equivalent. For example, look at the following code. The statement in line 2 assigns the character 'A' to the letter variable.

```
1 string str = "abc";
2 char letter = char.ToUpper(str[0]);
```

If the argument is already uppercase, the ToUpper method returns it unchanged.
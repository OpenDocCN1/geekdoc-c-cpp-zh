```
elif position == 4 and string[position] != "" :
    valid = False
elif position == 8 and string[position] != "" :
    valid = False
elif not string[position].isdigit() :
    valid = False
else :
    position = position + 1
if valid :
    print("The string contains a valid phone number.")
else :
    print("The string does not contain a valid phone number.")
```

As an alternative, we can combine the four logical conditions into a single expression to produce a more compact loop:

```
valid = True
position = 0
while valid and position < len(string) :
    if (position == 0 and string[position] != "(")
        or (position == 4 and string[position] != ")")
        or (position == 8 and string[position] != "-")
        or not string[position].isdigit() :
        valid = False
    else :
        position = position + 1
```

# 4.8.5 Building a New String

One of the minor annoyances of online shopping is that many web sites require you to enter a credit card without spaces or dashes, which makes double-checking the number rather tedious. How hard can it be to remove dashes or spaces from a string?

![](bbox=[0.56, 0.51, 0.9, 0.62])

You build a string by concatenating. Individual characters.

As you learned in Chapter 2, the contents of a string cannot be changed. But nothing prevents us from building a new string. For example, if the user enters a string that contains a credit card number in the format "4123-5678-9012-3450", we can remove the dashes by building a new string that only contains the digits that start with an empty string and append to it each character in the original string that is not a space or dash. In Python, characters can be appended to a string using the string concatenation operator:

```
newString = newString + "x"
```

Here is a loop that builds a new string containing a credit card number with spaces and dashes removed:

```
userInput = input("Enter a credit card number: ")
creditCardNumber = ""
for char in userInput :
    if char != " " and char != "-" :
        creditCardNumber = creditCardNumber + char
```

If the user enters "4123-5678-9012-3450", creditCardNumber will contain the string "4123567890123450" after the loop executes.
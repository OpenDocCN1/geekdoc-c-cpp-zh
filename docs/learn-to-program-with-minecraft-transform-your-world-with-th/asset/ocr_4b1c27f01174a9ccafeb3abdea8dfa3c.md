# # JOINING STRINGS

Often, you'll need to print a combination of strings. This is called joining, or concatenating, strings, and Python makes it easy.

In Chapter 3 we used the addition operator (+) to add numbers, but you can also use it to concatenate strings. For example:

```
```
firstName = "Charles"
lastName = "Christopher"
print(firstName + lastName)
```
```

The output of print() will be "CharlesChristopher". If you want a space character between the values, you can add a space by using the addition operator like this:

```
```
print(firstName + " " + lastName)
```
```

Python often provides multiple ways to achieve the same result. In this case, you could use a comma to create the space instead:

```
```
print(firstName, lastName)
```
```

Both of these statements will output "Charles Christopher". You can concatenate hardcoded strings with variables that happen to be strings too. Just write the value like you would write any other string:

```
```
print("His name is " + firstName + " " + lastName)
```
```

This will output "His name is Charles Christopher". Putting together blocks of text is useful, but sometimes you'll want to join strings to another data type, like an integer. Python will not let you concatenate a string with an integer; in this case, you need to tell Python to first convert the integer to a string. Let's try it.

# # CONVERTING NUMBERS TO STRINGS

Converting one variable type to another is handy. For example, imagine you store the number of golden apples you have, which is an integer, in a variable called myGoldenApples. You want to brag to your friends about how many golden apples you have, because they're rare and you like to brag. You could print a message like "My not-so-secret golden apple stash: " followed by the value stored in myGoldenApples. But before you can include the value of myGoldenApples in the printed message, you have to tell Python to change the integer in myGoldenApples to a string.

The str() function converts non-string data types, like integers and floats, into strings. To convert to a string, put the value you want to convert inside the parentheses of the str() function.
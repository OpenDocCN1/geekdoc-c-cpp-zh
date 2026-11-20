# Using a Constructor Function

You can also create a string object using the following constructor function:

```
new String('hello')
<< (String: 'hello')
```

This will create a new string that is the same as the string literal hello, although it will be classed as an object rather than a primitive data type. For this reason it is preferable to use the string literal notation, not to mention it requires less typing to use literals!

The same string literal can be created using single quote marks:

```
'hello'
```

If you want to use double quote marks inside a string literal, you need to use single quote marks to enclose the string. And if you want to use an apostrophe in your string, you will need to use double quote marks to enclose the string, otherwise the apostrophe will terminate the string, causing an error:

```
'It's me' // causes an error
"It's me" // this works
```

Another option is to escape the quotation mark. You place a backslash before the apostrophe so it appears as an apostrophe inside the string instead of terminating the string:

```
'It\'s me'
```
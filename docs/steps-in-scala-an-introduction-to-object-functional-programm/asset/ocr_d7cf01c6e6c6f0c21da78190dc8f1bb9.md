```
```
println(a.indexOf("a"))
println(a.indexOf("ra"))
```
```

will print the numbers 6 and 2.

# ## lastIndexOf

Returns the index within this string object of the last occurrence of its Char or string argument. In the case of strings, the rightmost empty string "" is considered to occur at the index value that is equal to the length of the string. For instance, the command that follows

```
```
println(a.lastIndexOf("a"))
println(a.indexOf("a"))
```
```

will print the numbers 3 and 3.

# ## substring

Returns a new string that is a substring of this string. It may take one or two arguments. In the case that the method takes one argument, then the substring begins with the character at the specified index and extends to the end of this string. In the case that the method takes two arguments, the substring begins at the index specified by the first argument and extends to the character at the index specified by the second argument. For example, the commands that follow

```
```
println(a.substring(2))
println(a.substring(2,4))
```
```

will print таля and та, respectively.

# ## concat

This method appends its argument to this string. For instance, the commands that follow

```
```
A = A.concat("Дерiвна"); println(A)
```
```

will print Haraпья Дерiвна.

# ## contains

With this method we can examine whether a string contains a particular substring or not. For example, the code snippet

```
```
if (a.contains("ra")) println("OK")
```
```

will print the word OK

# ## replace

This method takes two arguments and returns a new string resulting from replacing all occurrences of the first argument in this string with the second argument. For example, the code

```
```
println(a.replace('a', 'o'))
```
```

will print Нототя.

# ## toLowerCase

This method converts all of the characters in this string to lower case. The command

```
```
println(a.toLowerCase())
```
```

prints the string Наталя.
# ## 10.1 if, else, and else if

The most popular conditional is the if statement. An if statement looks like this:

```
```
if(variable == variable2)
{
    // Code here executes only when
    // the value of variable is the same as variable2
}
```
```

The keyword if is used to start the statement. Parentheses are used to contain the conditional expression. If the expression inside the parentheses is true, then the following expression will be executed.

# ### 10.1.1 A small digression on expressions

Note that curly braces merely surround expressions to become a single expression. The act of surrounding expressions creates a code block. However, having only one expression within a code block is the same as not having it in a code block.

```
```
if (variable == variable2)
{
    cout << "Yes!";
}
```
```

is the same as

```
```
if (variable == variable2)
    cout << "Yes!";
```
```

It is not recommended to go without braces for mere brevity at the cost of making mistakes later on. For example, suppose you have some code for baking bread, like the following.

```
```
if (breadType == 10)
    ovenFanOn = true;
```
```

Then later you are told that bread type 10 needs to be cooked at 350 °F. So you make the following change:

```
```
if (breadType == 10)
    ovenFanOn = true;
    ovenTemp = 350;
```
```
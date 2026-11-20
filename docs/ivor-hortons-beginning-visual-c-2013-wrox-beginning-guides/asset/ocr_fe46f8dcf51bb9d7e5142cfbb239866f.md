```
if('y' == coffee)
    if('y' == donuts)
        cout << "We have coffee and donuts.";
else
    cout << "We have no coffee..."; // This else is indented incorrectly
                                        // Wrong!
```

The mistake is easy to see here, but with more complicated if structures you need to keep in mind the rule about if owns which else.

**NOTE** An else always belongs to the nearest preceding if that is not already spoken for by another else.

Whenever things look a bit complicated, you can apply this rule to sort things out. When you are writing your own programs you can always use braces to make the situation clearer. It isn't essential but it's a good idea to write the last example as follows:

```
if('y' == coffee)
{
    if('y' == donuts)
        cout << "We have coffee and donuts.";
    else
        cout << "We have coffee, but not donuts";
}
```

and it should be absolutely clear. Now that you know the rules, understanding the case of an if nested within an if-else becomes easy:

```
if('y' == coffee)
{
    if('y' == donuts)
        cout << "We have coffee and donuts.";
}
else
    if('y' == tea)
        cout << "We have tea, but not coffee";
```

Here, the braces are essential. If you leave them out, the else would belong to the second if, which is looking for donuts. In this kind of situation, it is easy to forget to include the braces and create an error that may be hard to find. A program with this kind of error compiles fine and even produces the right results some of the time.

If you removed the braces in this example, you get the correct results only as long as coffee and donuts are both set to 'y' so that the if('y' == tea) check wouldn't be executed.

if-else statements nested in if-else statements can get very messy, even with just one level of nesting:

```
if('y' == coffee)
    if('y' == donuts)
        cout << "We have coffee and donuts.";
```
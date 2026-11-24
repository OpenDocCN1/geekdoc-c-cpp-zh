... you get $9,999.00 padding with enough spaces on the left to make it 15 characters wide. If you call it like this instead:

```
print(currency(9099, 26))
```

... you still get $9,999.00 but padded with enough spaces on the left to make it 20 characters wide.

The .ljust() used in Figure 5-14 is a Python built-in string method that pads the left side of a string with sufficient spaces to make it the specified width. There's also an .rjust() method to pad the right side. You can also specify a character other than a space. Google python 3 just rjust if you need more info.

So there you have it, the ability to create your own custom functions in Python. In real life, what you want to do is, any time you find that you need access to the same chunk of code — the same bit of login — over and over again in your app, don't simply copy/paste that chunk of code over and over again. Instead, put all that code in a function that you can call by name. That way, if you decide to change the code, you don't have to go digging through your app to find all the places that need changing. Just change it in the function where it's all defined in one place.
![](bbox=[0.165, 0.085, 0.225, 0.155])

The .rjust() method used in Figure 5-14 is a Python built-in string method that right justifies content by padding the left side of a string with sufficient spaces to make it the specified width. There’s also an .ljust() method that left justifies output by padding the right side. Furthermore, you’re not limited to adding blank spaces. You can add any character you like instead of a space.

We find the whole business of .ljust() and .rjust() confusing at times. When in doubt, just do a web search for python left justify or python right justify to get the details. Or maybe ask AI to write the code for you.

So there you have it: the ability to create your own custom functions in Python. In real life, any time you find that you need access to the same chunk of code — the same bit of logic — over and over again in your app, don’t simply copy and paste that chunk of code over and over. Instead, put the code in a function that you can call by name. That way, if you decide to change the code, you don’t have to go digging through your app to find all the places that need changing. Just change it in the function where it’s all defined in one place.
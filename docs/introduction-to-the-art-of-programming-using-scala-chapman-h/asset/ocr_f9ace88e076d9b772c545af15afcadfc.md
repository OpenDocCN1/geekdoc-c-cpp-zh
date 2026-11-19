is exactly the reason Scala includes function literals. You will recall from chapter 5 that a function literal allows us to define a function on the fly in Scala. The normal syntax for this looks a lot like the function type in the definition of `inputAndCount`. It uses a `=>` between the parameters and the body of the function. Using a function literal we could call `inputAndCount` without defining the `add` function. That approach looks like this.

```
scala> inputAndCount(0, (x,y)=>x+y)
res4: (Int, Int) = (12,3)
```

One thing to notice about this is that we did not have to specify the types on x and y. That is because Scala knows that the second argument to `inputAndCount` is a function that takes to Int values. As such, it assumes that x and y must be of type Int. Not all uses of function literals will give Scala this information, but many will, and when they do we can do less typing by letting Scala figure out the types for us.

If you remember back to the section on function literals, you will recall there is an even shorter syntax for declaring them that only works in certain situations. That was the syntax that uses _ as a placeholder for the arguments. This syntax can only be used if each argument occurs only once and in order. In this case that happens to be true, so we are allowed to use the shorthand. That simplifies our call all the way down to this.

```
scala> inputAndCount(0,+_,_)
res5: (Int, Int) = (12,3)
```

Of course, the reason for doing this was so that we could also do products without having to write a second function. The product function differed from the sum function in that the base case was 1 and it used * instead of +. If we make those two changes to what we did above, we will see that we have indeed created a single function that can do either sum or product.

```
scala> inputAndCount(1,+_,_)
res6: (Int, Int) = (60,3)
```

Not only did we succeed here, we did so in a way that feels satisfying to us. Why? Because our abstraction can be used in a minimal way and only the essential variations have to be expressed. We do not have to do a lot of extra typing to use the abstraction. It is not much longer to call `inputAndCount` than it was to call `sumAndCount` or `productAndCount`. In addition, the only things we changed between the two calls were the changing of the 0 to 1 and the + to *. Those were the exact same things we had to change if we had done the full copy and paste of the functions. This means that the concept we want to express is coming through clearly and is not obfuscated with a lot of overhead.

The `inputAndCount` function is what we call a higher-order function. That is because it is a function that uses other functions to operate. We provide it with a function to help it do its job. This type of construct is seen mostly in functional languages. It is possible to create this type of effect in other languages, but the syntax is typically much longer.

You might say we only had to duplicate the code once to have the sum and the product. Is it really worth the effort of our abstraction to prevent that? Is this really all that smelly? The answer with only a sum and a product is probably “no”. A single code duplication is not the end of the world. However, if I next ask you to complete versions that return the minimum or the maximum, what do you do then? Without the abstraction, you get to copy and paste two more versions of the code and make similarly minor changes to them. With the abstraction, you just call `inputAndCount` with different arguments. The question of whether it is worth it to abstract really depends on how much expansion you expect in the future. If the abstraction does not take much effort it is probably worth doing to start with
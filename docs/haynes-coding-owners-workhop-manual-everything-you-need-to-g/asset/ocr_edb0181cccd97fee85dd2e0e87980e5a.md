![](bbox=[0.04, 0.06, 0.48, 0.36])

based on the techniques we used with tuples. The '[-3]' in the 'for' loop on line 11 is a new trick: it's a slice of the final three items. If we didn't have the extra colon after it, Python would think we're referring to the third-to-last element, and not a slice, which makes no sense in a 'for' loop so it would just show an error. So the colon is essential here to make it clear we want to iterate over a slice.

# Changing elements on the fly

What should you do if you need to change an element in a list? You can simply use an assignment to place a value in the element, such as 'mylist[3] = 20' to set element 3 of 'mylist' to be 20. But in a loop, it's a bit more complicated, because you may not necessarily know which element in a list the loop is processing at any given moment.

Let's say you want to use a 'for' loop to double all of the numbers in a list. You might be tempted to do something like this:

# LISTING 58:

```
mylist = [20, 60, 500, 1200, 9000]

for x in mylist:
    x = x * 2

print(mylist)
```

The problem here is, during each iteration of the 'for' loop on line 3, the value of the current element in 'mylist' is copied into the 'x' variable. So on the first iteration of

the 'for' loop, where 'x' becomes 20, changing that 'x' to something else has no effect on the actual contents of the list. That 'x' is simply a standalone variable and takes on a new value with each iteration of the loop.

So we need to approach this in a different way. During the 'for' loop, we need to change the actual contents of the list element being processed, and not just the throwaway 'x' variable. To do this, we need to keep track of exactly which element in the list is being processed. Fortunately, Python has a rather neat 'enumerate' function that helps in exactly this kind of scenario:

# LISTING 59:

```
mylist = [20, 60, 500, 1200, 9000]
Variable that starts from zero and counts up by 1 each loop iteration
for counter, x in enumerate(mylist):
    print("Counter is: ", counter)
    print("x is: ", x)
    mylist[counter] = x * 2

print(mylist)
```

On line 3 here, we create a new 'for' loop with a twist: we not only get the contents of the current 'mylist' element into 'x' with each iteration but we also use a variable we call 'counter', which keeps track of how far through the list we've gone.

![](bbox=[0.5, 0.59, 0.95, 0.92])
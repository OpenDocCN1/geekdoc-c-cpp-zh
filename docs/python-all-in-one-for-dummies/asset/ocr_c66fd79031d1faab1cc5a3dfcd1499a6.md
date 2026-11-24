Admittedly, it can be difficult to wrap your head around all these concepts, but just remember that an object is simply a handy way to encapsulate information about an item that’s similar to other items (like all dogs are dogs and all cars are cars). What makes the item unique is its attributes, which won’t necessarily be the same as the attributes of other objects of the same type, in much the same way that not all dogs are the same breed and not all cars are the same color.

We intentionally used `uname` and `fname` as parameter names to distinguish them from the attribute names `user_name` and `full_name`. However, this isn’t a requirement. In fact, if anything, people tend to use the same names for the parameters as they do for the attributes.

Instead of `uname` for the parameter name, you can use `user_name` (even though it’s the same as the attribute name). Likewise, you can use `full_name` in place of `fname`. Doing so won’t alter how the class behaves. You just have to remember that the same name is being used in two different ways, first as a placeholder for data being passed into the class, and then later as an attribute name that gets its value from that passed-in value. They’re different because one is `user_name`, while the other is `self.user_name`.

Figure 6-5 shows the same code as Figure 6-4 but with `uname` replaced with `user_name` and `fname` replaced with `full_name`. Running the code produces the same output as before; using the same name for two different things didn’t bother Python one bit.

```
```python
# Define a new class named Member.
class Member:
    """Create a new member. """

    def __init__(self, user_name, full_name):
        self.user_name = user_name
        # Store attributes and give them values.
        self.full_name = full_name
        self.full_name = full_name

# The class ends at the first un-indented line.

# Create an instance of the Member class named new_guy.
new_guy = Member("Rambo", "Rocco Moe")

# See what’s in the instance, as well as its individual attributes.
print(new_guy)
print(new_guy.user_name)
print(new_guy.full_name)

<main>
<__main__.Member object at 0x000001E95E947FC90>
Rambo
Rocco Moe
<Class '__main__.Member'>
```
```

FIGURE 6-6: The Member class with user_name and full_name for both parameters and attributes.
line with Member makes it clear to which class the show_date_joined() method belongs. This in turn can make the code more readable by other programmers or by yourself a year from now when you don't remember any of the things you wrote in the app.

# Using class variables

So far you've seen examples of attributes, which are sometimes called instance variables, because they're placeholders that contain information that varies from one instance of the class to another. For example, in a Dog class, dog.breed may be Poodle for one dog but Schnauzer for another dog.

Another type of variable you can use with classes is called a class variable, which is applied to the class as a whole, as well as all instances of the class. Class variables inside a class don't have any tie-in to self because the self keyword always refers to the specific object being manipulated at the moment. To define a class variable, place the mouse pointer above the def __init__ line and define the variable using the standard syntax:

```
variablename = value
```

Replace variablename with a name of your own choosing, and replace value with the specific value you want to assign to that variable. For example, say your code includes a free_days variable that grants people three months (90 days) of free access on sign-up. You're not sure whether you want to commit to this forever, so rather than hardcode it into your app (making it difficult to change), you can just make it a class variable that's automatically applied to all new objects, like this:

```
# Define a class named Member for making member objects.
class Member:
    """ Create a member object """
    free_days = 90

def __init__(self, user_name, full_name):
```

Because you define the free_days variable outside any method.

Now suppose that later in the code, you want to store the date that the free trial expires. You already have an attribute named date_joined that represents the date that the member joined. You could add another attribute named free_expires that represents the date that the user's free membership expires. You could determine the second date by adding the number of free days to the date the member
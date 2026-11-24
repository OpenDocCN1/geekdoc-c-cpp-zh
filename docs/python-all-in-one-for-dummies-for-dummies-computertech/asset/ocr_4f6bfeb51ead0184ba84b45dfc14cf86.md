```
self.username = uname
self.fullname = fname
```

So do you see what's happening there? The __init__ line creates a new empty object named self. Then the self.username = uname line adds an attribute named username to that empty object, and puts into that attribute whatever was passed in as uname. Then the self.fullname = fname line does the same thing for the fullname attribute and the fname value that was passed in.

![](bbox=[0.11, 0.23, 0.18, 0.3])

The convention for naming things in classes suggests using an initial cap for the class name, but attributes should follow the standard for variables, being all lowercase with an underscore to separate words within the name.

# # Creating an instance from a class

When you have created the class, you can create instances (objects) from it using this simple syntax:

```
this_instance_name = Member('uname', 'fname')
```

Replace this_instance_name with a name of your own choosing (in much the same way you may name a dog, who is an instance of the dog class). Replace uname and fname with the username and full name you want to put into the object that will be created. Make sure you don't indent that code; otherwise, Python will think that new code still belongs to the class' code. It doesn't. It's new code to test the class.

So, for the sake of example, let's say you want to create a member named new_guy with the username Rambo and the full name Rocco Moe. Here's the code for that:

```
new_guy = Member('Rambo', 'Rocco Moe')
```

If you run this code and don't get any error messages, then you know it at least ran. But to make sure, you can print the object or its attributes. So to see what's really in the new_guy instance of Members, you can print it as a whole. You can also print just its attributes, new_guy.username and new_guy.fullname. You can also print type(new_guy) to ask Python what “type” new_guy is. Here is that code:

```
print(new_guy)
print(new_guy.username)
print(new_guy.fullname)
print(type(new_guy))
```

Figure 6-4, shows all the code and the result of running it in a Jupyter cell.
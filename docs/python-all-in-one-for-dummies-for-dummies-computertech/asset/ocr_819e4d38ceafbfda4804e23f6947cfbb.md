```
# Subclass for Users.
class User(Member):
    pass
```

When you use the subclasses, you don't have to make any direct reference to the Member class. The Admins and Users will both inherit all the Member stuff automatically. So, for example, to create an Admin named Annie, you'd use this syntax:

```
Ann = Admin('Annie', 'Angert')
```

To create a User, do the same thing with the User class and a name for the user. For example:

```
Uli = User('Uli', 'Ungula')
```

To see if this code works, you can do the same thing you did for Member Joe. After you create the two accounts, use print() statements to see what's in them. Figure 6-16 shows the results of creating the two users. Ann is an Admin, and Uli is a User, but both of them automatically get all the attributes (attributes) assigned to members. (The Member class is directly above the code shown in the image. I left that out because it hasn't changed).

![](bbox=[0.25, 0.5, 0.76, 0.78])

FIGURE 6-16: Creating and testing a Person subclass.

So what you've learned here is that the subclass accepts all the different parameters that the base class accepts and assigns them to attributes, same as the Person class. But so far Admin and User are just members with no unique characteristics. In real life, there will probably be some differences between these two types of users. In the next sections you learn different ways to make these differences happen.
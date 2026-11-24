The line new_guy.set_is_active(False) calls the set_is_active() method for that object and passes to it a Boolean False. Then print(new_guy.is_active) proves that the call to activate did indeed change the is_active attribute for new_guy from True to False.

# Calling a class method by class name

As you've seen, you can call a class's method using the following syntax:

```
specific_object.method()
```

An alternative is to use the specific class name, which can help make the code easier for humans to understand:

```
Classname.method(specific_object)
```

Replace Classname with the name of the class (which you typically define starting with an uppercase letter), followed by the method name, and then put the specific object (which you've presumably already created) inside the parentheses.

For example, suppose you create a new member named wilbur using the Member class and this code:

```
wilbur = Member('wblomgren', 'Wilbur Blomgren')
```

Here, wilbur is the specific object you created from the Member class. You can call the show_date_joined() method on that object by using the syntax you've already seen:

```
print(wilbur.show_date_joined())
```

The alternative is to call the show_date_joined() method of the Member class and pass to it that specific object, wilbur, like this:

```
print(Member.show_date_joined(wilbur))
```

The output from both methods is the same (but with the date on which you ran the code):

```
Wilbur Blomgren joined on 11/18/24
```

The latter method isn't faster, slower, better, worse, or anything like that. It's just an alternative syntax you can use, and some people prefer it because starting the
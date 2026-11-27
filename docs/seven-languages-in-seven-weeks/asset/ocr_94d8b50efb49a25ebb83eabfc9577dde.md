When you think about it, a hash is a lot like an Io object in structure where the keys are slots that are tied to values. The combination of slots that can be rapidly translated to objects is an interesting one.

Now that you've seen the basic collections, you'll want to use them. We'll need to introduce control structures, and those will depend on boolean values.

# true, false, nil, and singletons

Io's conditions are pretty similar to those of other object-oriented languages. Here are a few:

```
Io> 4 < 5
=> true
Io> 4 <= 3
=> false
Io> true and false
=> false
Io> true and true
=> true
Io> true or true
=> true
Io> true or false
=> true
Io> false
=> false
Io> 4 < 5 and 6 > 7
=> false
Io> true and 6
=> true
Io> true and 0
=> true
```

That's simple enough. Make a note: 0 is true as in Ruby, not false as in C. So, what is true?

```
Io> true proto
=> Object_0x200490:
  = Object_()
    = Object_!()
...
!=
```

```
Io> true clone
=> true
Io> false clone
=> false
Io> nil clone
=> nil
```
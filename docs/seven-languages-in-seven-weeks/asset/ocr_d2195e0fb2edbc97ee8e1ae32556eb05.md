```
>> true and false
=> false
>> true or false
=> true
>> true && false
=> false
```

```
>> true && this_will_cause_an_error
NameError: undefined local variable or method `this_will_cause_an_error'
    for main:Object
    from (irb):59
```

```
>> false && this_will_not_cause_an_error
=> false
>> true or this_will_not_cause_an_error
=> true
>> true || this_will_not_cause_an_error
=> true
>> true | this_will_not_cause_an_error
```

```
>> true: this_will_cause_an_error
NameError: undefined local variable or method `this_will_cause_an_error'
    for main:Object
    from (irb):2
    from :0
```

```
>> true | false
=> true
```

There's no magic here. You'll normally use the short-circuit version of these commands.

# Duck Typing

Let's get into Ruby's typing model a little. The first thing you need to know is how much protection Ruby will give you when you make a mistake with types. We're talking about type safety. Strongly typed languages check types for certain operations and check the types before you can do any damage. This check can happen when you present the code to an interpreter or a compiler or when you execute it. Check out this code:

```
>> 4 + 'four'
TypeError: String can't be coerced into Fixnum
    from (irb):51:in `+'
    from (irb):51
```

```
>> 4.class
=> Fixnum
>> (4.0).class
=> Float
>> 4 + 4.0
=> 8.0
```
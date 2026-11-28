there is no rule about the order in which methods and fields must be defined, it is customary to write first the field definitions and then the methods definitions. In general, a field can be viewed as a variable and so it is declared in exactly the same way. Methods are defined in a similar way. As with variables, we use the keyword `def` to designate a method definition. This keyword is followed by the name of the method being defined. If the method takes arguments, we need to specify the name of each parameter and its type. These definitions are separated by commas. The whole parameter list is enclosed in parentheses. Even if a method takes no arguments but returns a value, then one should type the parentheses to designate exactly this. If a method returns a meaningful value, then one may specify its return type. As noted in the previous section, methods that do not yield a value, are assumed to return a value of type `Unit`. The code that will be executed each time the method is invoked is surrounded by braces, unless it is a simple expression. In the first case one can omit the equals sign. The return value of a method can be specified either implicitly by letting it be the last expression of the method, or explicitly by using one or more `return` commands. In this case, it is mandatory to specify the return type of the method. For example, here is how method `get` from the previous example should be written:

```
def get() : Int = return contents
```

If the return type is omitted, then Scala infers the return type of the method by examining the body of the method.

**Exercise 2.2** Now that you have a basic understanding of class definitions, write down the definition of a class `date`. The class should have three fields, namely `day`, `month`, and `year`, and two methods, namely `set` and `output` with obvious meaning. The initial value of each field should be zero. (Hint. If the expression `n + σ`, where `n` is a variable and `σ` a string, appears as argument of `println`, it outputs a string consisting of the value of `n` and `σ` side by side.)

Once a class is defined one should be able to construct objects of this class. New objects (or class instances) are constructed in the following generic way

```
var object-name = new class_name()
```

The expression `new` is used to construct an instance of a class. Note that in this case the parentheses are optional. For example, here is how one can construct a new object of class `cell`:

```
var c = new cell
```

Interestingly, we can create a new object and at the same time we can give values to fields. For example, the code that follows

```
var w = new cell { contents = 7 }
```
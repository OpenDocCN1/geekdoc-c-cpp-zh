Now you can create `point2` and assign it to `point1`:

```
var point2 = point1
```

You modify `point2`:

```
point2.x = 20
```

Now `point1` and `point2` are different:

```
point1.x // 10
point2.x // 20
```

If `point1` and `point2` were classes, you would not get different values because classes are passed by reference.

# Mutating Methods

If a method inside a struct will alter a property of the struct itself, it must be declared as `mutating`. This means that if the struct has some property that belongs to the struct itself (not a local variable inside a method) and you try to set that property, you will get an error unless you mark that method as `mutating`. Here's a struct that will throw an error:

Click here to view code image

```
struct someStruct {
    var property1 = "Hi there"
    func method1() {
        property1 = "Hello there"
        // property1 belongs to the class itself
        // so we can't change this with making some changes
    }
} // ERROR: cannot assign to 'property1' in 'self'
```

The fix for this error is simple. Just add the word `mutating` in front of the `func` keyword:

Click here to view code image

```
struct someStruct {
    var property1 = "Hi there"
    mutating func method1() {
        property1 = "Hello there"
    }
} // does not throw an error! YAY
```

Now that this is fixed, let's take a look at what this error means:

Click here to view code image

```
cannot assign 'property1' in 'self'
```

Well, it is `property1` that you are trying to modify. This error says that you cannot assign `property1` to `self`. What is `self`? `self` in this case is the struct's own instance. In this struct, `property1` belongs to an instance of the struct. You could rewrite the line with `property1` to be `self.property1`. However, `self` is always implied, so you don't need to write it. Also notice that the following code works without the `mutating` keyword:
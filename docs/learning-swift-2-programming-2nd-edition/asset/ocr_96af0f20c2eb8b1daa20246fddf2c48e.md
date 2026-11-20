To fix the `car` class so that you no longer have a strong reference cycle, you only need to add one line of code, shown in bold in the following:

Click here to view code image

```
class Car {
    var make:String
    var model:String
    var year:Int
    init(make:String,model:String,year:Int) {
        self.make = make
        self.model = model
        self.year = year
        print("INITTING Car")
    }
    lazy var fullName:() -> String = {
        [unowned self] in
        return "\\(self.year) \\(self.make) \\(self.model)"
    }
    deinit {
        print("DEINITTING Car")
    }
}
```

Now if you run this code, you will notice that the `car` class is properly deinitialized. You can add multiple properties to the capture list; just separate them using commas.

# Trailing Closures

When you write a closure as a parameter of a function, the closure is often the last parameter. You see this often in Objective-C as well as with blocks. In Objective-C, you write something like this when animating:

Click here to view code image

```
[UIView animateWithDuration:1.50 delay:0
    options:(UIViewAnimationOptionCurveEaseOut|
    UIViewAnimationOptionBeginFromCurrentState)
    animations:^{
    //do animations here.
    }];
```

Notice that this function takes two blocks, and you have one block at the end. You could write the last block as a trailing closure. This means you could write the closure outside the function's closing parentheses. You could rewrite the last function in Swift like so:

Click here to view code image

```
UIView.animateWithDuration(1.50) {
    // do animations here.
}
```

Here you take advantage of the capability to write closures outside functions. Without using the trailing closure, the preceding call would look like this:

Click here to view code image

```
UIView.animateWithDuration(1.50, animations: {
    // do animations here.
})
```
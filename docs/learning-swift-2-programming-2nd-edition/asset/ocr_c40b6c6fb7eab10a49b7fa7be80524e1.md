```
var numberOfPages = 100;
var price:Float {
get{
return Float(CGFloat(numberOfPages) * (size.width * size.height))
}
set(newPrice){
numberOfPages = Int(price / Float(size.width * size.height))
}
}
}
```

```
var book = Book(size: CGSize(width: 0.5, height: 0.5), numberOfPages: 400)
print(book.price)
book.price = 400
print(book.numberOfPages)
```

In this example we create a book Struct, which is a way to organize code so that it is reusable. I would not expect you to understand all of this example, but if you have ever coded in any other languages, you will notice that there is a lot of type casting going on here. Type casting is something you do all the time in Objective-C and most other languages. We will cover all aspects of this code in this book, but you should know that we created a setter, which sets the number of pages in the book relative to the new price.

# Using Comments

You indicate comments in Swift by using a double forward slash, exactly as in Objective-C. Here's an example:

Click here to view code image

```
// This is a comment about the number of retries
let numberOfRetries = 5 // We can also put a comment on the end of a line.
```

If you want to create comments that span multiple lines, you can use this /* */ style of comments, which also works well for documentation.

```
/* Comments can span
multiple lines */
```

# Inference

Swift uses inference to figure out what types you are trying to use. Because of this, you do not need to declare a type when creating variables and constants. However, if you want to declare a type you may do so, and in certain situations, it is absolutely necessary. When declaring a variable, the rule of thumb is that Swift needs to know what type it is. If Swift cannot figure out the type, you need to be more explicit. The following is a valid statement:

```
var currentRetries = 0
```

Notice that Swift has to figure out what type of number this is. currentRetries may be one of the many types of numbers that Swift offers (Swift will infer this as an Int in case you are wondering, but more on that later). You could also use this:

```
var currentRetries:Int = 0
```

In this case, you explicitly set the type to Int by using the colon after the variable name to declare a type. Although this is legit, it is unnecessary because Swift already knows that
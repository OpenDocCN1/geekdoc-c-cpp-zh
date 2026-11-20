
```swift
postfix func ++ (inout a:Ingredient) -> Ingredient {
    a.quantity += 1
    return a
}
var someGin = Ingredient(quantity: 2.5, type: .Gin)
someGin++
```

Now you can create an ingredient and increment its quantity by 1. In this case you are using a postfix operator because you put the operator after the instance of the struct. You use `inout` because you want to modify the object itself. Usually with these unary operators, you use an `inout` parameter. Also note that if you define multiple binary and unary operators, you can use them within each other's definitions. For example, if you defined a binary addition operator, you could use it to increase the quantity for the definition of the `++` operator.

The only operators you can't redefine are the assignment and ternary operators (that is, `a = b` and `c ? d : e`). That one with the question mark is the ternary operator.

## Making Your Own Operators

In addition to redefining operators, you can make your own. Custom operators can start with these characters:

```
/ = - + * % < > ! & | ^ . ~
```

They can also start with Unicode math, symbol, arrow, dingbat, and line/box drawing characters. All characters after the first one can be any of the preceding characters and/or Unicode characters. In this section, you'll define the binary `~<**>~` operator, just to be extreme. (This arm-flailing-starry-eyed-looking-up operator won't do anything impressive or useful.)

To define an operator, you must use the keyword `operator` and define it as `prefix`, `infix`, or `postfix`, like this:

```
infix operator ~<**>~ {}
```

Here you are bringing the operator into existence. You haven't actually defined what it does yet.

Next, you define what the operator does. Note that because you use `sqrt` here, you need to import UIKit:

Click here to view code image

```
func ~<**>~ (a:Ingredient,b:Ingredient) -> Ingredient {
    let c = sqrt(a.quantity)
    let d = sqrt(b.quantity)
    let e = pow(c, d)
    return Ingredient(quantity: e, type: a.type)
}
var someDryVermouth = Ingredient(quantity: 0.5,type: .Dry_Vermouth)
var someAbsolut = Ingredient(quantity: 2.5, type: .Absolut)
var newIng = someDryVermouth ~<**>~ someAbsolut
newIng.quantity //0.578115871271409
```

What the operator actually does is up to you. At this point, the new operator is completely useless, but you can see that you can really name your operators however you like.

You have three options when creating operators: infix, prefix, and postfix operators. An infix operator has arguments on both sides of the operator, and the operator you just made is an example of this type. A prefix operator is placed before the argument. Here’s an example of this:

Click here to view code image

```
prefix operator - {}
prefix func - (inout a:Ingredient) -> Ingredient {
    a.quantity -= 2
    return a
}
-someGin
```

Here you are creating a triple-minus decrement, which will subtract not 1 but 2. It is a prefix operator because you write the triple minus before the variable.

A postfix operator is used after the variable. Here’s an example of a custom postfix operator:

Click here to view code image

```
postfix operator +++ {}
postfix func +++ (inout a:Ingredient) -> Ingredient {
    a.quantity += 2
    return a
}
someGin+++
```

Here you are creating a triple-plus increment, which will add not 1 but 2. It is a postfix operator because you write the triple plus before the variable.

## Bits and Bytes in Real Life

In this section, you are going to pull in a file and read its bits and bytes. You should be able to decode the file according to the specifications. Let’s see what you can do with it. If you are using a Mac, you already have Python installed, which means you can simply start a local web server without installing anything. You are going to host a GIF file and read it in. You can use any GIF you want, but I have prepared one for you at

http://i.imgur.com/j74SykU.gif

To start a new single-view application, follow these steps:

- 1. Select File, New, Project.
- 2. Make sure iOS, Application is selected and click on Single View Application.
- 3. Set Product Name to GIFReader and make sure Language is set to Swift.
- 4. Click Next.
- 5. On the Save screen, click Create. You now have `AppDelegate.swift`, `Main.storyboard`, and `ViewController.swift`.
- 6. Open `ViewController.swift` and edit the `viewDidLoad` function, like this:
  ```swift
  override func viewDidLoad() {
      super.viewDidLoad()
      loadGIF()
  }
  ```

- 7. Write the skeleton for the `loadGIF` function, like this:

```
func loadGIF() {
}
```

- 8. Create a new file that does the URL requesting. Call it `Service.swift` and add the following:

Click here to view code image

```
import UIKit
class Service {
    var url = "http://i.imgur.com/j74SykU.gif"
    func getGIF(callback: (NSData)->()) {
        request(url, callback: callback)
    }
    func request(url:String, callback:(NSData)->()) {
        let nsURL = NSURL(string: url)
        let task = NSURLSession.sharedSession().dataTaskWithURL(nsURL!) {
            (data, response, error) in
            callback(data!)
        }
        task.resume()
    }
}
```

Here you create a generic request method that requests any data from any URL and returns that data. It is a good amount of code, so you should abstract it away. You use `NSURLSession.sharedSession().dataTaskWithURL(url)` to grab some data from a URL. You could easily modify this to return JSON data as well. If you were writing a larger app, you could write a function like `getPosts`, `getComments`, or `getWhatever`, and all you would have to do is call `request(url, callback)`.

- 9. Save your file and go back to `ViewController.swift`. Right above the `viewDidLoad` method, as the first line in the class, instantiate your service so you can use it:

```
var service = Service()
```

- 10. In your new `loadGIF` function, load the GIF:

Click here to view code image

```
func loadGIF() {
    service.getGIF() {
        (data) in
        println("Got GIF: \(data.length)")
    }
}
```

Notice the brevity of the function to load the GIF. You have abstracted away all the messy loading and created a simple closure to load the GIF. You should now have the entire GIF in the `data` parameter, which is of type `NSData`. Now the bits and bytes can begin. Test your app by running it with Command-R. You should see a `trace` statement saying that it got the data and will print out the length. (You can be sure it’s the right length if you inspect the real file with Command-I. When I did this, I saw that it was 1.97MB. The `println` command returned "Got GIF: 1978548" for me, which says that the length of the data is in bytes.)

- 12. Remove `println`. Now you need to take each byte from the data and place each byte into an array. You can use an array of `UInt8`s to divide everything up 1 byte at a time. After these few lines, you will have a new array containing 1 byte per array element. It's not always useful to load everything into memory, but the point of this example is to show you how to work with bits and bytes. You will use the `getBytes` from `NSData`, and you will provide the length of the whole thing. In real life, you might want to load a little bit at a time. Hopefully you aren't using a 300MB GIF. Change your code like so:

Click here to view code image

```
func loadGIF() {
    service.getGIF() {
        (data) in
        var bytes = [UInt8](count:data.length, repeatedValue:0)
        data.getBytes(&bytes, length: data.length)
        print(bytes.count)
    }
}
```

Here you create an array of 0 the length of the data. Then you take that array and make a buffer to fill with the data. You basically pass in the `bytes` array like an `inout` parameter, and it fills it up with the right bytes. You can now check the bits and bytes to see whether it conforms to the GIF file specifications. That isn't a whole lot of code, and most of it loads the file.

However, you don't need to store the bytes in an array. Sometimes you will need to do this, but not this time. There are even easier ways to read the data. You need to get the first 6 bytes and see whether they are equal to "GIF89a" or something else. You can do that with one line of code by rewriting `loadGIF() :`

Click here to view code image

```
func loadGIF() {
    service.getGIF() {
        (data) in
        print(NSString(data:
            data.subdataWithRange(NSMakeRange(0, 6)), encoding:
            NSUTF8StringEncoding))
    }
}
```

Here you use `NSString`, which has an initializer to create a string from data. You don't want all the data; you just want to check the first 6 bytes, so you use `NSMakeRange` to create a range from 0 to 6. You set the encoding to `NSUTF8StringEncoding`. When you run this, the console should say "GIF89a" (or something similar). This means the GIF file is legit because version numbers as of July 10, 1990, are "87a" for May 1987 and "89a" for July 1989.

- 13. Get the width and height of the file at bytes 7 and 8 and at bytes 9 and 10:

Click here to view code image

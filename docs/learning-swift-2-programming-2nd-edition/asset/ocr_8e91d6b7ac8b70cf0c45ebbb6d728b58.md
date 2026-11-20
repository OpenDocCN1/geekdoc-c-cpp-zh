7. Write the skeleton for the `loadGIF` function, like this:

```
func loadGIF() {
}
```

8. Create a new file that does the URL requesting. Call it `Service.swift` and add the following:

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

9. Save your file and go back to `ViewController.swift`. Right above the `viewDidLoad` method, as the first line in the class, instantiate your service so you can use it:

```
var service = Service()
```

10. In your new `loadGIF` function, load the GIF:

Click here to view code image

```
func loadGIF() {
    service.getGIF() {
        (data) in
        printIn("Got GIF: \(data.length)")
    }
}
```

11. Notice the brevity of the function to load the GIF. You have abstracted away all the messy loading and created a simple closure to load the GIF. You should now have the entire GIF in the `data` parameter, which is of type `NSData`. Now the bits and bytes can begin. Test your app by running it with Command-R. You should see a `trace` statement saying that it got the data and will print out the length. (You can be sure it’s the right length if you inspect the real file with Command-I. When I did
```
import UIKit
class Service {
    var url = "http://i.imgur.com/j74SykU.gif"
    func getGIF(callback: (NSData)->() ) {
        request(url,callback: callback)
    }
    func request(url:String,callback: (NSData)->() ) {
        let nsURL = NSURL(string: url)
        let task = NSURLSession.sharedSession().dataTaskWithURL(nsURL!) {
            (data,response,error) in
            callback(data!)
        }
        task.resume()
    }
}
```
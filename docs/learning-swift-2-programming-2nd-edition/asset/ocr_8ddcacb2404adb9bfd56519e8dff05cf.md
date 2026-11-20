```
func loadGIF() {
    service.getGIF() {
        (data) in
        var current = 0
        var newCurrent = 0
        print(NSString(data: data.subdataWithRange(NSMakeRange(0,
        6)), encoding: NSUTF8StringEncoding))
        current = 6
        var width = [UInt16](count:1, repeatedValue:0)
        newCurrent = current + 2
        data.getBytes(&width, range: NSMakeRange(current, newCurrent))
        current = newCurrent
        print(width)
        var height = [UInt16](count:1, repeatedValue:0)
        newCurrent = current + 2
        data.getBytes(&height, range: NSMakeRange(current, newCurrent))
        current = newCurrent
        print(height)
    }
}
```
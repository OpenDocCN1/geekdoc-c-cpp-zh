```
func loadGIF() {
    service.getGIF() {
        (data) in
            print(NSString(data:
            data.subdataWithRange(NSMakeRange(0, 6)), encoding:
            NSUTF8StringEncoding))
        }
    }
}
```
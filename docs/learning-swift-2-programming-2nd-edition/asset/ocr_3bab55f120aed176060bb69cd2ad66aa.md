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
        return "\(self.year) \(self.make) \(self.model)"
    }

    deinit {
        print("DEINITTING Car")
    }
}
```
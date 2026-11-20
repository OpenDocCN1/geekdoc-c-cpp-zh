```
protocol Bucket {
    typealias SomeItem
    var count:Int { get }
    var items:[SomeItem] { get set }
    func add(allItems:[SomeItem]...)
    func add(allItems:[SomeItem])
    func indexOf(item:SomeItem) -> Int
    subscript(i:Int) -> SomeItem { get }
}
```

```
protocol Uniquable {
    func deDup()
}
```

```
class List<T:Equatable>:Bucket, Uniquable, SequenceType {
    var items = [T]();
    func add(allItems:T...){
        items += allItems
    }
}
```
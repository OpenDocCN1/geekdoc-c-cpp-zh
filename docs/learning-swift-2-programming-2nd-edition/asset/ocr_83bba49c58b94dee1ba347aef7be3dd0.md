```
class List<T:Equatable> {
    var items = [T]();
    func add(allItems:T...) {
        items += allItems
    }

    func deDup() {
        var uniques = [T]()
        for t in items {
            if uniques.indexOf(t) == nil {
                uniques.append(t)
            }
        }
        items = uniques
    }

    func indexOf(item:T) -> Int {
        for (index,t) in items.enumerate() {
            if t == item {
```
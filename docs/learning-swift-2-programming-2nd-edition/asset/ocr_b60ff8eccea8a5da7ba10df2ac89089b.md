with errors before he compiles the code. Classes must meet certain criteria to even be considered for this function.

You might be wondering, as I did, why you need all these complicated where clauses in a function. Why can't you just use one type: L1 :Bucket, Uniquable? Because you need to combine the lists, and in order to do that, the contents of the lists must be the same type. You can't combine a list of Ints and Strings because that would not work. You need to make sure the junk in list1 is the same type as the junk in list2. If you left it as L1 :Bucket, Uniquable, then you could make two different lists with different types and pass them in.

This way of using where clauses also frees you up to spend time doing error checking. You know that anything that got into this function meets the requirements of this function. You don't need to do any downcasting or type checking because the where clause does that for you.

Now it would be really nice if you could see the contents of this array that you've deDuped and combined. To do that, you need to implement a generator so that it can loop through the contents of the array. You could implement your own generator, but you can also take a shortcut to implement it. Because the items of your List form an array, and arrays have the implementation of looping already built in, you can use an array, like this:

Click here to view code image

```
protocol Bucket {
    typealias SomeItem
    var count:Int { get }
    var items:[SomeItem] { get set }
    func add(allItems:SomeItem...)
    func add(allItems:[SomeItem])
    func indexOf(item:SomeItem) -> Int
    subscript(i:Int) -> SomeItem { get }
}

protocol Uniquable {
    func deDup()
}

class List<T:Equatable>:Bucket, Uniquable, SequenceType {
    var items = [T]();
    func add(allItems:T...) {
        items += allItems
    }

    func add(allItems:[T]) {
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
}
```
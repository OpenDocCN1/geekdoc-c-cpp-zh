```
        return index
    }
}
    return -1
}

var count:Int {
    return items.count
}

subscript(i: Int) -> T {
    return items[i]
}
}
```

```
var l = List<Int>()
l.add(1,2,3,4,5,4,4,4,5,6,7,7)
l.deDup()
print(l.indexOf(10))
print(l.count)
```
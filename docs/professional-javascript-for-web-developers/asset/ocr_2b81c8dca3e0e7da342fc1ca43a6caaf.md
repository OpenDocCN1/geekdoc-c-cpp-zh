When data exists on sessionStorage, it can be retrieved either by using getItem() or by accessing the property name directly. Here's an example of each of these methods:

![](bbox=[0.05, 0.16, 0.1, 0.22])

```
//get data using method
var name = sessionStorage.getItem("name");
//get data using property
var book = sessionStorage.book;
```

SessionStorageExample01.htm

You can iterate over the values in sessionStorage using a combination of the length property and key() method, as shown here:

```
for (var i=0, len = sessionStorage.length; i < len; i++) {
    var key = sessionStorage.key(i);
    var value = sessionStorage.getItem(key);
    alert(key + "=" + value);
}
```

SessionStorageExample01.htm

The name-value pairs in sessionStorage can be accessed sequentially by first retrieving the name of the data in the given position via key() and then using that name to retrieve the value via getItem().

It's also possible to iterate over the values in sessionStorage using a for-in loop:

```
for (var key in sessionStorage) {
    var value = sessionStorage.getItem(key);
    alert(key + "=" + value);
}
```

Each time through the loop, key is filled with another name in sessionStorage; none of the built-in methods or the length property will be returned.

To remove data from sessionStorage, you can use either the delete operator on the object property or the removeItem() method. Here's an example of each of these methods:

```
//use delete to remove a value - won't work in WebKit
delete sessionStorage.name;
//use method to remove a value
sessionStorage.removeItem("book");
```

SessionStorageExample01.htm

It's worth noting that as of the time of this writing, the delete operator doesn't remove data in WebKit, whereas removeItem() works correctly across all supporting browsers.
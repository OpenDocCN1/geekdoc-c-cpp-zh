proper JSON representation for itself. In fact, the native Date object has a toJSON() method that automatically converts JavaScript Date objects into an ISO 8601 date string (essentially, the same as calling toISOString() on the Date object).

A toJSON() method can be added to any object, for example:

![](bbox=[0.102, 0.203, 0.163, 0.252])

```
var book = {
    "title": "Professional JavaScript",
    "authors": [
        "Nicholas C. Zakas"
    ],
    edition: 3,
    year: 2011,
    toJSON: function(){
        return this.title;
    }
};
```

```
var jsonText = JSON.stringify(book);
```

JSONStringifyExample05.htm

This code defines a toJSON() method on the book object that simply returns the title of the book. Similar to the Date object, this object is serialized to a simple string instead of an object. You can return any serialization value from toJSON(), and it will work appropriately. Returning undefined causes the value to become null if the object is embedded in another object or else is just undefined if the object is top-level.

The toJSON() method can be used in addition to the filter function, and so it's important to understand the order in which the various parts of a serialization process take place. When an object is passed into JSON.stringify(), the following steps are taken:

+   1. Call the toJSON() method if it's available to retrieve the actual value. Use the default serialization otherwise.
+   
+   2. If the second argument is provided, apply the filter. The value that is passed into a filter function will be the value returned from step 1.
+   
+   3. Each value from step 2 is serialized appropriately.
+   
+   4. If the third argument is provided, format appropriately.

It's important to understand this order when deciding whether to create a toJSON() method or to use a filter function or to do both.

# Parsing Options

The JSON.parse() method also accepts an additional argument, which is a function that is called on each key-value pair. The function is called a reviver function to distinguish it from the replacer filter function that JSON.stringify() accepts, even though the format is exactly the same: the function receives two arguments, the key and the value, and needs to return a value.
```
),
    year: {
        get: function(){
            return this.__year;
        },
        set: function(newValue){
            if (newValue > 2004) {
                this.__year = newValue;
                this.edition += newValue - 2004;
            }
        }
    });
```

MultiplePropertiesExample01.htm

This code defines two data properties, `__year` and `edition`, and an accessor property called `year` on the `book` object. The resulting object is identical to the example in the previous section. The only difference is that all of these properties are created at the same time.

The `object.defineProperties()` method is supported in Internet Explorer 9+, Firefox 4+, Safari 5+, Opera 12+, and Chrome.

# Reading Property Attributes

It's also possible to retrieve the property descriptor for a given property by using the ECMAScript 5 `Object.getOwnPropertyDescriptor()` method. This method accepts two arguments: the object on which the property resides and the name of the property whose descriptor should be retrieved. The return value is an object with properties for `configurable`, `enumerable`, `get`, and `set` for accessor properties or `configurable`, `enumerable`, `writable`, and `value` for data properties. Example:

![](bbox=[0.11, 0.64, 0.16, 0.69])

```
var book = {};
Object.defineProperties(book, {
    __year: {
        value: 2004
    },
    edition: {
        value: 1
    },
    year: {
        get: function(){
            return this.__year;
        },
        set: function(newValue){
            if (newValue > 2004) {
                this.__year = newValue;
```
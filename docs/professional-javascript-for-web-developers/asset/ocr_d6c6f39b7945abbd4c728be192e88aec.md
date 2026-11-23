```
};
var person = new Person();
alert(hasPrototypeProperty(person, "name")); // true
person.name = "Greg";
alert(hasPrototypeProperty(person, "name")); // false
```

PrototypePatternExample05.htm

In this code, the name property first exists on the prototype, so hasPrototypeProperty() returns true. Once the name property is overwritten, it exists on the instance, so hasPrototypeProperty() returns false. Even though the name property still exists on the prototype, it is no longer used because the instance property now exists.

When using a for-in loop, all properties that are accessible by the object and can be enumerated will be returned, which includes properties both on the instance and on the prototype. Instance properties that shadow a non-enumerable prototype property (a property that has [[Enumerable]] set to false) will be returned in the for-in loop, since all developer-defined properties are enumerable by rule, except in Internet Explorer 8 and earlier.

The old Internet Explorer implementation has a bug where properties that shadow non-enumerable properties will not show up in a for-in loop. Here's an example:

![](bbox=[0.1, 0.5, 0.15, 0.55])

```
var o = {
    toString : function(){
        return "My Object";
    }
}
for (var prop in o){
    if (prop == "toString"){
        alert("Found toString"); //won't display in Internet Explorer
    }
}
```

PrototypePatternExample06.htm

When this code is run, a single alert should be displayed indicating that the toString() method was found. The object o has an instance property called toString() that shadows the prototype's toString() method (which is not enumerable. In Internet Explorer, this alert is never displayed because it skips over the property, honoring the [[Enumerable]] attribute that was set on the prototype's toString() method. This same bug affects all properties and methods that aren't enumerable by default: hasOwnProperty(), propertyIsEnumerable(), toLocaleString(), toString(), and valueOf(). ECMAScript 5 sets [[Enumerable]] to false on the constructor and prototype properties, but this is inconsistent across implementations.
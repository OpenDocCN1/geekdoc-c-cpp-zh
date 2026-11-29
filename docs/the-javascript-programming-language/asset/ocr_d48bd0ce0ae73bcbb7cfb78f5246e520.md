JavaScript attaches the prototype to an object at the time the object is created. Let’s see how this is done.

# ## 4.4 Constructors

As mentioned earlier, JavaScript functions are objects. Every function has (at least) two properties: length, the number of parameters in its declaration, and prototype, the object that will be attached to all objects created with this function, provided the function was called with the operator new. When a function is called this way (e.g., new Point(...)) JavaScript does some magic:

+   1. It creates a brand-new object.
+   2. It sets the prototype of this new object to the value of the function’s prototype property.
+   3. It executes the function, with the value of this being the new object.
+   4. It returns the new object from the function unless you explicitly return something else.

Functions intended to be used with new are called constructors. The convention for creating new types of things (such as points) is to write a constructor that fills in properties unique to each object instance, while putting into the prototype properties that are shared. For points, we can define and use the following constructor:

```
```javascript
var Point = function(lat, lon) {
    this.latitude = lat;
    this.longitude = lon;
};

Point.prototype.is_in_arctic_circle = function() {
    return this.latitude > 66.5608;
};
Point.prototype.antipode = function() {
    return make_point(-this.latitude, -this.longitude);
};
Point.prototype.is_valid = function() {
    return Math.abs(this.latitude) <= 90 &&
        Math.abs(this.longitude) <= 180;
};
```
```

Be careful not to confuse the prototype property of the function with the function’s own prototype. Remember—the value of Point.prototype is the object that will be attached as the prototype for all objects created with the call new Point(...).
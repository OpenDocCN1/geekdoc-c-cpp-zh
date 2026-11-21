You can require specific named exported items:

```
```javascript
const { sum, mult } = require('./lib.js');
console.log( sum(1,2,3,4) ); // 10
console.log( mult(1,2,3,4) ); // 24
```
```

Or you can require all exported items using a (namespaced) variable:

```
```javascript
const lib = require('./lib.js');
console.log( lib.PI ); // 3.1415926
console.log( lib.add(1,2,3,4) ); // 10
console.log( lib.mult(1,2,3,4) ); // 24
```
```

A module with a single exported item can be defined as a default. For example:

```
```javascript
// myclass.js
class MyClass {}
module.exports = MyClass;
```
```

And it can be defined using any name:

```
```javascript
const
MyNewClass = require('myclass.js'),
myObj = new MyNewClass();
```
```

CommonJS dynamically imports file names by default, and can also import JSON data as a JavaScript object. For example:

```
```javascript
const
file = `data${ Math.round(Math.random() * 3) }.json`,
data = require(file);
console.log( data.propertyOne || 'propertyOne not set' );
```
```

However, top-level await isn't supported. Asynchronous calls must be wrapped in an **immediately invoked function expression** (IIFE)—a function that runs as soon as it's defined. For example:

```
```javascript
function waitOneSec() {
return new Promise(
(resolve) => setTimeout(resolve, 1000)
```
```
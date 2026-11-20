objects at will; in fact, most of the library was defined as extensions to existing objects rather than by creating their own. The Prototype developers saw the library as a way of filling in JavaScript’s gaps. Prior to version 1.6, Prototype implemented a method called document.getElementsByClassName(). You may recognize this method, because it was officially defined in HTML5 to standardize Prototype’s approach.

Prototype’s document.getElementsByClassName() method returned an array of elements containing the specified CSS classes. Prototype also had a method on arrays, Array.prototype.each(), which iterated over the array and executed a function on each item. This led to developers writing code such as:

```
document.getElementsByClassName("selected").each(doSomething);
```

This code didn’t have a problem until HTML5 standardized the method and browsers began implementing it natively. The Prototype team knew the native document.getElementsByClassName() was coming, so they did some defensive coding similar to the following:

```
if (document.getElementsByClassName) {
  document.getElementsByClassName = function(classes) {
    // non-native implementation
  };
}
```

So Prototype was defining document.getElementsByClassName() only if it didn’t already exist. That would have been the end of the issue except for one important fact. The HTML5 document.getElementsByClassName() didn’t return an array, so the each() method didn’t exist. Native DOM methods use a specialized collection type called NodeList, and document.getElementsByClassname() returned a NodeList to match the other DOM methods.

Because NodeList doesn’t have an each() method, either natively or added by Prototype, using each() caused a JavaScript error when executed in browsers that had a native implementation of document.getElementsByClassName(). The end result was that users of Prototype had to upgrade both the library code and their own code—quite the maintenance nightmare.

Learn from Prototype’s mistake. You cannot accurately predict how JavaScript will change in the future. As the standards have evolved, they have often taken cues from JavaScript libraries such as Prototype to determine the next generation of functionality. In fact, a native Array.prototype.forEach() method is defined in ECMAScript 5 that works much like Prototype’s each() method. The problem is that you don’t know how the official functionality will differ from the original, and even subtle differences can cause big problems.
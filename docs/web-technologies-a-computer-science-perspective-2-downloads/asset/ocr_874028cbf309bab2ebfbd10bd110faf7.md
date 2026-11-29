# ## 4.14 References

The primary reference for this chapter, of course, is the ECMAScript 3.0 Language Specification [ECMA-262]. A good starting point for information about Mozilla’s implementation of JavaScript is http://www.mozilla.org/docs/web-developer/scripting, while http://msdn.microsoft.com/library/en-us/script56/html/js56or113.asp provides links to both tutorial and reference information on Microsoft’s JScript language.

Be advised that many JavaScript references on the Web are not just about the JavaScript language itself, but also about how JavaScript interacts with web browsers. Such material will probably make more sense once you have read the next chapter.

# ## Exercises

+   4.1. While the value of the Null data type is represented by the JavaScript keyword null, the Undefined type has no associated keyword in the JavaScript language. Assume that the variable testVar has been declared in a JavaScript program. Write JavaScript code that could be inserted into this program that will output the string undefined if testVar has the Undefined type’s value and output "not null" otherwise.

+   4.2. What is output if the following JavaScript program is executed by a typical web browser? Explain.
+   
+   ```
+   var i=5;
+   function duh()
+   {
+       var i;
+       window.i=6;
+   }
+   duh();
+   window.alert(i);
+   ```

+   4.3. To what does the following JavaScript expression evaluate? Explain in detail how JavaScript arrives at this result.
+   
+   `Number("007") == "007"`

+   4.4. What is output if the following JavaScript program is executed by a typical web browser? Explain.
+   
+   ```
+   var o1 = new Object();
+   o1.j = 9;
+   var o2 = o1;
+   function test(o1)
+   {
+       o1.j=10;
+       return;
+   }
+   test(o1);
+   window.alert(o2.j);
+   ```

+   4.5. Write JavaScript code that will create an Object with a property named color having a String value of red.
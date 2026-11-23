> Since closures carry with them the containing function's scope, they take up more memory than other functions. Overuse of closures can lead to excess memory consumption, so it's recommended you use them only when absolutely necessary. Optimizing JavaScript engines, such as V8, make attempts to reclaim memory that is trapped because of closures, but it's still recommended to be careful when using closures.

# Closures and Variables

There is one notable side effect of this scope-chain configuration. The closure always gets the last value of any variable from the containing function. Remember that the closure stores a reference to the entire variable object, not just to a particular variable. This issue is illustrated clearly in the following example:

![](bbox=[0.055, 0.405, 0.105, 0.455])

```
function createFunctions(){
   var result = new Array();
   for (var i=0; i < 10; i++){
      result[i] = function(){
         return i;
      };
   }
   return result;
}
```

This function returns an array of functions. It seems that each function should just return the value of its index, so the function in position 0 returns 0, the function in position 1 returns 1, and so on. In reality, every function returns 10. Since each function has the createFunctions() activation object in its scope chain, they are all referencing the same variable, i. When createFunctions() finishes running, the value of i is 10, and since every function references the same variable object in which i exists, the value of i inside each function is 10. You can, however, force the closures to act appropriately by creating another anonymous function, as follows:

```
function createFunctions(){
   var result = new Array();
   for (var i=0; i < 10; i++){
      result[i] = function(num){
         return function(){
            return num;
         };
      }(i);
   }
}
```
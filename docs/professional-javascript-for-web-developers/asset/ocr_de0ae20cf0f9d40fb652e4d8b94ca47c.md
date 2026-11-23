Using closures, it's possible to mimic block scoping in JavaScript, which doesn't exist natively, as follows:

+   > A function can be created and called immediately, executing the code within it but never leaving a reference to the function.

+   > This results in all of the variables inside the function being destroyed unless they are specifically set to a variable in the containing scope.

Closures can also be used to create private variables in objects, as follows:

+   > Even though JavaScript doesn't have a formal concept of private object properties, closures can be used to implement public methods that have access to variables defined within the containing scope.

+   > Public methods that have access to private variables are called privileged methods.

+   > Privileged methods can be implemented on custom types using the constructor or prototype patterns and on singletons by using the module or module-augmentation patterns.

Function expressions and closures are extremely powerful in JavaScript and can be used to accomplish many things. Keep in mind that closures maintain extra scopes in memory, so overusing them may result in increased memory consumption.
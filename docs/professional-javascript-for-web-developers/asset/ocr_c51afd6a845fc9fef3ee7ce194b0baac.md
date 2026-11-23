```
constructor(name, age)(
    public name = name;
    public age = age;
)
```

In this example, Employee.prototype is assigned to the basePerson object directly, allowing for the same type of inheritance currently achieved through Object.create().

# MODULES

Modules (or namespaces or packages) are a popular concept in organizing JavaScript applications. Each module contains specific, unique functionality that is self-contained and separable from other modules. Though several ad hoc module formats have emerged in JavaScript, ECMAScript 6 seeks to formalize how modules are created and managed.

Modules operate in their own top-level execution context and so cannot pollute the global execution context in which they're imported. By default, all variables, functions, classes, and so on declared within a module are private to that module. You indicate that a member should be exposed to the outside world by using the export keyword in front of it. For example:

```
module MyModule (
    //export this stuff
    export let myobject = {};
    export function hello()( alert('hello') );

    //keep this stuff hidden
    function goodbye(){
        //...
    }
)
```

This module exports an object called myobject and a function called hello(). The module is used elsewhere, in a page or in another module, but imports one or both of the available members. Importation is accomplished using the import command:

```
//import just myobject
import myobject from MyModule;
console.log(myobject);

//import everything
import * from MyModule;
console.log(myobject);
console.log(hello());

//explicitly named imports
import {myobject, hello} from MyModule;
console.log(myobject);
console.log(hello());

//no import - use module directly
```
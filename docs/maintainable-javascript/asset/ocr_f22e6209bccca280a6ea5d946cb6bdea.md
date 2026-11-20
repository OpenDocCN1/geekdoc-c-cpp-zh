# # Modules

Another way developers augment the one-global approach is by using *modules*. A module is a generic piece of functionality that creates no new globals or namespaces. Instead, all of the code takes place within a single function that is responsible for executing a task or publishing an interface. The module may optionally have a name and a list of module dependencies.

Modules aren't formally part of JavaScript. There is no module syntax (at least, not until ECMAScript 6), but there are some common patterns for creating modules. The two most prevalent types are YUI modules and Asynchronous Module Definition (AMD) modules.

# ## YUI modules

YUI modules are, as you might expect, how you create new modules to work with the YUI JavaScript library. The concept of modules was formalized in YUI 3 and takes the following form:

```
```
YUI.add("module-name", function(Y) {
    // module body
}, "version", { requires: [ "dependency1", "dependency2" ] });
```
```

YUI modules are added by calling YUI.add() with the module name, the function to execute (called a *factory function*), and an optional list of dependencies. The module body is where you place all code for this module. The Y argument is an instance of YUI that has all of the required dependencies available. The YUI convention is to add module functionality as namespaces inside of each module, such as:

```
```
YUI.add("my-books", function(Y) {
    // Add a namespace
    Y.namespace("Books.MaintainableJavaScript");
    Y.Books.MaintainableJavaScript.author = "Nicholas C. Zakas";
    Y.Books.MaintainableJavaScript.version = "1.0.0";
}, "1.0.0", { requires: [ "dependency1", "dependency2" ] });
```
```

Likewise, the dependencies are represented as namespaces on the Y object that is passed in. So YUI actually combines the concepts of namespaces with modules to give you flexibility in the overall approach.

Use your module via the YUI().use() method and pass in one or more module names to load.

```
```
YUI().use("my-books", "another-module", function(Y) {
    console.log(Y.Books.MaintainableJavaScript.author);
});
```
```
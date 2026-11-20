# Adding the Location of a Package to the CLASSPATH

The ch21 folder contains a folder named com, which is the first of a nested set of folders that represent the compiled classes in our package com.deitel.datastructures. The following output adds this package to the CLASSPATH:

```
jshell> /env -class-path .
|   Setting new options and restoring state.
jshell>
```

The dot (.) indicates the current folder from which you launched JShell. You also can specify complete paths to other folders on your system or the paths of JAR (Java archive) files that contain paths of compiled classes.

# Importing a Class from the Package

Now, you can import the List class for use in JShell. The following shows importing our List class and the complete list of imports in the current session:

```
jshell> import com.deitel.datastructures.List

jshell> /imports
|    import java.io.*
|    import java.math.*
|    import java.net.*
|    import java.nio.file.*
|    import java.util.*
|    import java.util.concurrent.*
|    import java.util.function.*
|    import java.util.prefs.*
|    import java.util.regex.*
|    import java.util.stream.*
|    import com.deitel.datastructures.List

jshell>
```

# Using the Imported Class

Finally, you can use class List. Below we create a List<String> and show that JShell’s auto-complete capability can display the list of available methods. Then we insert two Strings into the List, displaying its contents after each insertAtFront operation:

```
jshell> List<String> list = new List<>();
list ==> com.deitel.datastructures.List@31610302

jshell> List.
equals()            getClass()          hashCode()          insertAtBack(
insertAtFront(      isEmpty()           notify()            notifyAll()
print()             removeFromBack()    removeFromFront()   toString()
wait(

jshell> list.insertAtFront("red")

jshell> list.print()
The list is: red
```
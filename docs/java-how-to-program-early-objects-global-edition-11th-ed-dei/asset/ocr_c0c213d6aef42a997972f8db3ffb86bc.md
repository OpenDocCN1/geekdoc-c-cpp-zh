We refer to the first line of each method declaration (line 9 in this case) as the *method header*. The method’s return type (which appears before the method name) specifies the type of data the method returns to its caller after performing its task. As you’ll soon see, the statement in line 19 of `main` (Fig. 3.2) calls method `setName`, so `main` is `setName`’s *caller* in this example. The return type `void` (line 9 in Fig. 3.1) indicates that `setName` will perform a task but will not return (i.e., give back) any information to its caller. In Chapter 2, you used methods that return information—for example, you used Scanner method `nextInt` to input an integer typed by the user at the keyboard. When `nextInt` reads a value from the user, it *returns* that value for use in the program. As you’ll see shortly, Account method `getName` returns a value.

Method `setName` receives a parameter of type `String`—which represents the name that will be passed to the method as an *argument*. You’ll see how parameters and arguments work together when we discuss the method call in line 19 of Fig. 3.2. Parameters are declared in a parameter list, which is located inside the parentheses that follow the method name in the method header. When there are multiple parameters, each is separated by the next by a comma. Each parameter *must* specify a type (in this case, `String`) followed by a variable name (in this case, `name`).

# Parameters Are Local Variables

In Chapter 2, we declared all of an app’s variables in the `main` method. Variables declared in a particular method’s body (such as `main`) are local variables which can be used *only* in that method. Each method can access its own local variables, not those of other methods. When a method terminates, the values of its local variables are *lost*. A method’s parameters also are local variables of the method.

# setName Method Body

Every method body is delimited by a pair of *braces* (as in lines 9 and 11 of Fig. 3.1) containing one or more statements that perform the method’s task(s). In this case, the method body contains a single statement (line 10) that assigns the value of the name *parameter* (a `String`) to the class’s *instance variable*, thus storing the account name in the object.

If a method contains a local variable with the same name as an instance variable (as in lines 9 and 6, respectively), that method’s body will refer to the local variable rather than the instance variable. In this case, the local variable is said to *shadow* the instance variable in the method’s body. The method’s body can use the keyword `this` to refer to the shadowed instance variable explicitly, as shown on the left side of the assignment in line 10. After line 10 executes, the method has completed its task, so it returns to its caller.

> **Good Programming Practice 3.2**
> 
> We could have avoided the need for keyword `this` here by choosing a different name for the parameter in line 9, but using this keyword as shown in line 10 is a widely accepted practice to minimize the proliferation of identifier names.

# getName Method of Class Account

Method getName (lines 14–16)

```
public String getName() {
   return name; // return value of name to caller
}
```
# Calling Class Account's getName Method

Line 14 displays the initial name, which is obtained by calling the object's getName method. Just as we can use object System.out to call its methods print, printf and println, we can use object myAccount to call its methods getName and setName. Line 14 calls getName using the Account object created in line 11, followed by a dot separator (.), then the method name getName and an empty set of parentheses because no arguments are being passed. When getName is called:

+   1. The app transfers program execution from the call (line 14 in main) to method getName's declaration (lines 14–16 of Fig. 3.1). Because getName was called via the myAccount object, getName "knows" which object's instance variable to manipulate.
+   
+   2. Next, method getName performs its task—that is, it returns the name (line 15 of Fig. 3.1). When the return statement executes, program execution continues where getName was called (line 14 in Fig. 3.2).
+   
+   3. System.out.printf displays the String returned by method getName, then the program continues executing at line 17 in main.

**Error-Prevention Tip 3.1**

Never use a format-control string that was input from the user. When method System.out.printf evaluates the format-control string in its first argument, the method performs tasks based on the conversion specifier(s) in that string. If the format-control string were obtained from the user, a malicious user could supply conversion specifiers that would be executed by System.out.printf, possibly causing a security breach.

# null—the Default Initial Value for String Variables

The first line of the output shows the name "null1". Unlike local variables, which are not automatically initialized, every instance variable has a default initial value—a value provided by Java when you do not specify the instance variable's initial value. Thus, instance variables are not required to be explicitly initialized before they're used in a program—unless they must be initialized to values other than their default values. The default value for an instance variable of type String (like name in this example) is null, which we discuss further in Section 3.5 when we consider reference types.

# Calling Class Account's setName Method

Line 19 calls myAccount's setName method. A method call can supply arguments whose values are assigned to the corresponding method parameters. In this case, the value of main's local variable theName in parentheses is the argument that's passed to setName so that the method can perform its task. When setName is called:

+   1. The app transfers program execution from line 19 in main to setName method's declaration (lines 9–11 of Fig. 3.1), and the argument value in the call's parentheses (theName) is assigned to the corresponding parameter (name) in the method header (line 9 of Fig. 3.1). Because setName was called via the myAccount object, setName "knows" which object's instance variable to manipulate.
+   
+   2. Next, method setName performs its task—that is, it assigns the name parameter's value to instance variable name (line 10 of Fig. 3.1).
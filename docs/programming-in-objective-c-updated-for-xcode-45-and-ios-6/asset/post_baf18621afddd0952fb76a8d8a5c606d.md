
## Message Expressions

### Format 1:

```
[receiver name: arg1 name2: arg2, name3: arg3 ... ]
```

The method name:name:name3 ... from the class specified by receiver is invoked and the values arg1, arg2, ... are passed as arguments. This is called a message expression.

The value of the expression is the value returned by the method, or void if the method is declared as such and returns no value. The type of the expression is that of the type declared for the method invoked.

### Format 2:

```
[receiver name];
```

If a method takes no arguments, this format is used to invoked the method name from the class specified by receiver.

If receiver is an id type, the compiler looks among the declared classes for a definition or inherited definition of the specified method. If no such definition is found, the compiler issues a warning that the receiver might not respond to the specified message. It further assumes the method returns a value of type id and converts any float arguments to type double and performs integral promotion on any integer arguments as outlined earlier in the section “Conversion of Basic Data Types.” Other method arguments are passed without conversion.

If receiver is a class object (which can be created by simply specifying the class name), the specified class method is invoked. Otherwise, receiver is an instance of a class, and the corresponding instance method is invoked.

If receiver is a statically typed variable or expression, the compiler looks in the class definition for the method (or for any inherited methods) and converts any arguments (where possible) to match the expected arguments for the method. So, a method expecting a floating value that is passed an integer has that argument automatically converted when the method is invoked.

If receiver is a null object pointer—that is, nil—it can be sent messages. If the method associated with the message returns an object, the value of the message expression is nil. If the method does not return an object, the value of the expression is not defined.

If the same method is defined in more than one class (either by explicit definition or from inheritance), the compiler checks for consistency for argument and return types among the classes.

## Appendix B Objective-C 2.0 Language Summary

All arguments to a method are passed by value; therefore, their values cannot be changed by the method. If a pointer is passed to a method, the method can change values referenced by the pointer, but it still cannot change the value of the pointer itself.

### Format 3:

```
receiver.property
```

This calls the getter method (by default property) for receiver; unless this expression is used as an lvalue (see Format 4). The getter method name can be changed with a property directive, in which case that will be the method that gets called.

If the default getter method name is used, then the previous expression is equivalent to the following:

```
[receiver property]
```

### Format 4:

```
receiver.property = expression
```

This calls the setter method associated with the property property, passing as its argument the value of expression. By default, the setter method setProperty: gets called, unless another setter method name was assigned to the property using a prior property directive.

If the default setter property name is used, the previous expression is equivalent to writing the following:

```
[receiver setProperty: expression]
```

## Statements

A program statement is any valid expression (usually an assignment or a function call) that is immediately followed by a semicolon, or it is one of the special statements described in the following. A label can optionally precede any statement and consists of an identifier followed immediately by a colon (see the goto statement).

## Compound Statements

Program statements contained within a pair of braces are known collectively as a compound statement or block and can appear anywhere in the program that a single statement is permitted. A block can have its own set of variable declarations, which override any similarly named variables defined outside the block. The scope of such local variables is the block in which they are defined.

## The break Statement

### General Format:

```
break;
```

Execution of a break statement from within a for, while, do, or switch statement causes execution of that statement to be immediately terminated. Execution continues with the statement that immediately follows the loop or switch.

## The continue Statement

### General Format:

```
continue;
```

Execution of the continue statement from within a loop causes any statements that follow the continue in the loop to be skipped. Execution of the loop otherwise continues as normal.

## The do Statement

### General Format:

```
do
    programStatement
while ( expression );
```

programStatement is executed as long as expression evaluates to nonzero. Note that, because expression is evaluated each time after the execution of programStatement, it is guaranteed that programStatement will be executed at least once.

## The for Statement

### Format 1:

```
for ( expression_1, expression_2, expression_3 )
    programStatement
```

expression_1 is evaluated once when execution of the loop begins. Next, expression_2 is evaluated. If its value is nonzero, programStatement is executed and then expression_3 is evaluated. Execution of programStatement and the subsequent evaluation of expression_3 continue as long as the value of expression_2 is nonzero. Because expression_2 is evaluated each time before programStatement is executed, programStatement might never be executed if the value of expression_2 is 0 when the loop is first entered.

Variables local to the for loop can be declared in expression_1. The scope of such variables is the scope of the for loop. For example

```
for ( int i = 0; i < 100; ++i)
    ...
```

declares the integer variable i and sets its initial value to 0 when the loop begins. The variable can be accessed by any statements inside the loop, but it is not accessible after the loop is terminated.

### Format 2:

```
for ( var in expression )
programStatement
```

This variant of the for loop sets up a fast enumeration. var is a variable whose type can also be declared, making its scope local to the for loop. expression is an expression that produces a result that conforms to the NSFastEnumeration protocol. Typically, expression is a collection, such as an array or a dictionary.

Each time through the for loop, the next object produced by the initial evaluation of expression is assigned to var and the body of the loop, represented by programStatement, is executed. Execution terminates when all objects in expression have been enumerated.

Note that the for loop cannot change the contents of the collection. If it does, an exception is raised.

An array has each of its elements enumerated in order. Enumerating a dictionary object results in each key being enumerated, in no particular order. Enumeration of a set results in each member of the set being enumerated, in no particular order.

## The goto Statement

### General Format:

```
goto identifier;
```

Execution of the goto causes control to be sent directly to the statement labeled identifier. The labeled statement must be located in the same function or method as the goto.

## The if Statement

### Format 1:

```
if ( expression )
programStatement
```

If the result of evaluating expression is nonzero, programStatement is executed; otherwise, it is skipped.

### Format 2:

```
if ( expression )
programStatement_1
else
programStatement_2
```

If the value of expression is nonzero, programStatement_1 is executed; otherwise, programStatement_2 is executed. If programStatement_2 is another if statement, an if-else if chain is affected, like so:

```
if ( expression_1 )
```

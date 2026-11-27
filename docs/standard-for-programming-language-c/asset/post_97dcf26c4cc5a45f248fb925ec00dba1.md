
## 15 Exception handling [except]

1 Exception handling provides a way of transferring control and information from a point in the execution of a thread to an exception handler associated with a point previously passed by the execution. A handler will be invoked only by throwing an exception in code executed in the handler's try block or in functions called from the handler's try block.

```
try-block:
  try compound-statement handler-seq
function-try-block:
  try ctor-initializer_opt compound-statement handler-seq
handler-seq:
  handler handler-seq_opt
handler:
  catch ( exception-declaration ) compound-statement
exception-declaration:
  attribute-specifier-seq_opt type-specifier-seq declarator
  attribute-specifier-seq_opt type-specifier-seq abstract-declarator_opt
  ...
```

The optional attribute-specifier-seq in an exception-declaration appertains to the parameter of the catch clause (15.3).

2 A try-block is a statement (Clause 6). [Note: Within this Clause “try block” is taken to mean both try-block and function-try-block. — end note]

3 A goto or switch statement shall not be used to transfer control into a try block or into a handler.

[Example:

```
void f() {
  goto l1;     // Ill-formed
  goto l2;     // Ill-formed
  try
  {
    goto l1;   // OK
    goto l2;   // Ill-formed
  l1: ;
  }
  catch (...) {
    l2: ;
    goto l1;   // Ill-formed
    goto l2;   // OK
  }
}
```

— end example] A goto, break, return, or continue statement can be used to transfer control out of a try block or handler. When this happens, each variable declared in the try block will be destroyed in the context that directly contains its declaration. [Example:

```
lab: try {
  T1 t1;
  try {
    T2 t2;
    if (condition)
      goto lab;
  } catch(...) { /* handler 2 */ }
} catch(...) { /* handler 1 */ }
```

Here, executing goto lab; will destroy first t2, then t1, assuming the condition does not declare a variable. Any exception thrown while destroying t2 will result in executing handler 2; any exception thrown while destroying t1 will result in executing handler 1. — end example]

4 A function-try-block associates a handler-seq with the ctor-initializer, if present, and the compound-statement. An exception thrown during the execution of the compound-statement or, for constructors and destructors, during the initialization or destruction, respectively, of the class's subobjects, transfers control to a handler in a function-try-block in the same way as an exception thrown during the execution of a try-block transfers control to other handlers. [Example:

```
int f(int);
class C {
int i;
double d;
public:
C(int, double);
};
C::C(int ii, double id)
try : f(ii), d(id)
{ // constructor statements
} catch (...) {
// handles exceptions thrown from the ctor-initializer
// and from the constructor statements
}
— end example]
```

5 In this section, “before” and “after” refer to the “sequenced before” relation (1.9).

### 15.1 Throwing an exception

1 Throwing an exception transfers control to a handler. [Note: An exception can be thrown from one of the following contexts: throw-expressions (5.17), allocation functions (3.7.4.1), dynamic_cast (5.2.7), typeid (5.2.8), new-expressions (5.3.4), and standard library functions (17.4.1.4). — end note] An object is thrown and the type of that object determines which handlers can catch it. [Example:

```
throw "Help";
```

can be caught by a handler of const char* type:

```
try {
// ...
}
catch(const char* p) {
// handle character string exceptions here
}
```

and

```
class Overflow {
public:
Overflow(char,double,double);
};
```

```
void f(double x) {
throw Overflow('+',x,3.45e107);
}
```

can be caught by a handler for exceptions of type Overflow

```
try {
f(1,2);
} catch(Overflow& oo) {
  // handle exceptions of type Overflow here
}
```

[end example]

2 When an exception is thrown, control is transferred to the nearest handler with a matching type (15.3); "nearest" means the handler for which the compound-statement or ctor-initializer following the try keyword was most recently entered by the thread of control and not yet exited.

3 Throwing an exception copy-initializes (8.6, 12.8) a temporary object, called the exception object. An lvalue denoting the temporary object is used to initialize the variable declared in the matching handler (15.3). If the type of the exception object would be an incomplete type or a pointer to an incomplete type other than cv void the program is ill-formed.

4 The memory for the exception object is allocated in an unspecified way, except as noted in 3.7.4.1. If a handler exits by rethrowing, control is passed to another handler for the same exception object. The points of potential destruction for the exception object are:

- (4.1) — when an active handler for the exception exits by any means other than rethrowing, immediately after the destruction of the object (if any) declared in the exception-declaration in the handler;
- (4.2) — when an object of type std::exception_ptr (18.8.6) that refers to the exception object is destroyed, before the destructor of std::exception_ptr returns.

Among all points of potential destruction for the exception object, there is an unspecified last one where the exception object is destroyed. All other points happen before that last one (1.10.1). [Note: No other thread synchronization is implied in exception handling. — end note] The implementation may then deallocate the memory for the exception object; any such deallocation is done in an unspecified way. [Note: A thrown exception does not propagate to other threads unless caught, stored, and rethrown using appropriate library functions; see 18.8.6 and 30.6. — end note]

5 When the thrown object is a class object, the constructor selected for the copy-initialization as well as the constructor selected for a copy-initialization considering the thrown object as an lvalue shall be non-deleted and accessible, even if the copy/move operation is elided (12.8). The destructor is potentially invoked (12.4).

6 An exception is considered caught when a handler for that exception becomes active (15.3). [Note: An exception can have active handlers and still be considered uncaught if it is rethrown. — end note]

7 If the exception handling mechanism handling an uncaught exception (15.5.2) directly invokes a function that exits via an exception, std::terminate is called (15.5.1). [Example:

```
struct C {
C() { }
C(const C&) {
if (std::uncaught_exceptions()) {
throw 0; // throw during copy to handler's exception-declaration object (15.3)
}
}
};
int main() {
try {
throw C(); // calls std::terminate() if construction of the handler's // exception-declaration object is not elided (12.8)
} catch(C) { }
```

— end example] [ Note: Consequently, destructors should generally catch exceptions and not let them propagate. — end note ]

### 15.2 Constructors and destructors [except.ctor]

1 As control passes from the point where an exception is thrown to a handler, destructors are invoked by a process, specified in this section, called stack unwinding.

2 The destructor is invoked for each automatic object of class type constructed, but not yet destroyed, since the try block was entered. If an exception is thrown during the destruction of temporaries or local variables for a return statement (6.6.3), the destructor for the returned object (if any) is also invoked. The objects are destroyed in the reverse order of the completion of their construction. [Example:

```
struct A { };
struct Y { ~Y() noexcept(false) { throw 0; } };
A f() {
try {
Y a;
Y y;
A b;
return {}; // #1
} catch (...) {
}
return {}; // #2
}
```

At #1, the returned object of type A is constructed. Then, the local variable b is destroyed (6.6). Next, the local variable y is destroyed, causing stack unwinding, resulting in the destruction of the returned object, followed by the destruction of the local variable a. Finally, the returned object is constructed again at #2. — end example]

3 If the initialization or destruction of an object other than by delegating constructor is terminated by an exception, the destructor is invoked for each of the object's direct subobjects and, for a complete object, virtual base class subobjects, whose initialization has completed (3.8) and whose destructor has not yet begun execution, except that in the case of destruction, the variant members of a union-like class are not destroyed. The subobjects are destroyed in the reverse order of the completion of their construction. Such destruction is sequenced before entering a handler of the function-try-block of the constructor or destructor, if any.

4 If the compound-statement of the function-body of a delegating constructor for an object exits via an exception, the object's destructor is invoked. Such destruction is sequenced before entering a handler of the function-try-block of a delegating constructor for that object, if any.

5 [Note: If the object was allocated by a new-expression (5.3.4), the matching deallocation function (3.7.4.2), if any, is called to free the storage occupied by the object. — end note ]

### 15.3 Handling an exception [except.handle]

1 The exception-declaration in a handler describes the type(s) of exceptions that can cause that handler to be entered. The exception-declaration shall not denote an incomplete type, an abstract class type, or an rvalue reference type. The exception-declaration shall not denote a pointer or reference to an incomplete type, other than void*, const void*, volatile void*, or const volatile void*.

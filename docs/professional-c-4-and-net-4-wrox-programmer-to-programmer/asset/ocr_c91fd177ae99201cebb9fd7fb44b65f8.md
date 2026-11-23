C++ developers will recognize the pointer member access operator because C++ uses the same symbol for the same purpose.

Using the pointer member access operator, the previous code can be rewritten:

```
pStruct->X = 4;
pStruct->F = 3.4f;
```

You can also directly set up pointers of the appropriate type to point to fields within a struct:

```
long* pl = &(Struct.X);
float* pf = &(Struct.F);
```

or:

```
long* pl = &(pStruct->X);
float* pf = &(pStruct->F);
```

# Pointers to Class Members

As indicated earlier, it is not possible to create pointers to classes. That is because the garbage collector does not maintain any information about pointers, only about references, so creating pointers to classes could cause garbage collection to not work properly.

However, most classes do contain value type members, and you might want to create pointers to them. This is possible but requires a special syntax. For example, suppose that you rewrite the struct from the previous example as a class:

```
class MyClass {
 public long X;
 public float F;
}
```

Then you might want to create pointers to its fields, X and F, in the same way as you did earlier.

Unfortunately, doing so will produce a compilation error:

```
MyClass myObject = new MyClass();
long* pl = &(myObject.X); // wrong -- compilation error
float* pf = &(myObject.F); // wrong -- compilation error
```

Although x and F are unmanaged types, they are embedded in an object, which sits on the heap. During garbage collection, the garbage collector might move myObject to a new location, which would leave pl and pf pointing to the wrong memory addresses. Because of this, the compiler will not let you assign addresses of members of managed types to pointers in this manner.

The solution is to use the fixed keyword, which tells the garbage collector that there may be pointers referencing members of certain objects, so those objects must not be moved. The syntax for using fixed looks like this if you just want to declare one pointer:

```
MyClass myObject = new MyClass();
fixed (long* pObj = &(myObject.X)) {
 // do something
}
```

You define and initialize the pointer variable in the brackets following the keyword fixed. This pointer variable (pObj in the example) is scoped to the fixed block identified by the curly braces. As a result, the garbage collector knows not to move the myObject object while the code inside the fixed block is executing.
# 11.2 Free Store

# Store

A named object has its lifetime determined by its scope (§6.3.4). However, it is often useful to create an object that exists independently of the scope in which it was created. For example, it is common to create objects that can be used after returning from the function in which they were created.

The operator new creates such objects, and the operator delete can be used to destroy them. Objects allocated by new are said to be “on the free store” (also, “on the heap” or “in dynamic memory”).

Consider how we might write a compiler in the style used for the desk calculator (§10.2). The syntax analysis functions might build a tree of the expressions for use by the code generator: struct Enode {

```
Token_value oper;
Enode* left;
Enode* right;
// ...
};
```

```
Enode* expr(bool get)
{
Enode* left = term(get);
for (;;) {
```
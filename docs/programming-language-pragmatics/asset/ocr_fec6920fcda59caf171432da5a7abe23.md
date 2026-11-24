If we have already developed some complicated class of widget objects, we can make use of the general-purpose code by mixing the appropriate interfaces into classes derived from widget, as shown in Figure 10.6.

# 10.5.1 Implementation

In a language like Ruby, Objective-C, or Swift, which uses dynamic method lookup, the methods of an interface can simply be added to the method dictionary of any class that implements the interface. In any context that requires the interface type, the usual lookup mechanism will find the proper methods. In a language with fully static typing, in which pointers to methods are expected to lie at known vtable offsets, new machinery is required. The challenge boils down to a need for multiple views of an object.

EXAMPLE 10.53 Compile-time implementation of mix-in inheritance

In Figure 10.6, method dictionary.insert expects a storable_object view of its parameter—a way to find the parameter's get_storable_name method. The get_stored_name method, however, is implemented by augmented_widget, and will expect an augmented_widget view of its parameter—a way to find the object's fields and other methods. Given that augmented_widget implements three different interfaces, there is no way that a single vtable can suffice: its first entry can't be the first method of storable_object, graphable_object, and storable_object simultaneously.

The most common solution, shown in Figure 10.7, is to include three extra vtable pointers in each augmented_widget object—one for each of the implemented interfaces. For each interface view we can then use a pointer to the place within the object where the corresponding vtable pointer appears. The offset of that pointer from the beginning of the object is known as the “this correction”; it is stored at the beginning of the vtable.

Suppose now that we wish to call dictionary.insert on an augmented_widget object w, whose address is currently in register r1. The compiler, which knows the offset c of w’s storable_object vtable pointer, will add c to r1 before passing it to insert. So far so good. What happens when insert calls storable_object.get_stored_name? Assuming that the storable_object view of w is available in, say, register r1, the compiler will generate code that looks something like this:

```
r2 = r1    --- vtable address
r3 = r2    --- this correction
3 * r1 = r1 --- address of w
call r(r2+4) --- method address
```

Here we have assumed that the this correction occupies the first four bytes of the vtable, and that the address of get_stored_name lies immediately after it, in the table’s first regular slot. We have also assumed that this should be passed in register r3, and that there are no other arguments. On a typical modern machine this code is two instructions (a load and a subtraction)
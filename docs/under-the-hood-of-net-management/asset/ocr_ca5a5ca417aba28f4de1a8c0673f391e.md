# Chapter 1: Prelude

Let's look at a similar scenario, this time using a class I have defined, MyClass, which is (obviously) a reference type:

```
void RefTest()
{
    MyClass v1=new MyClass(12);
    MyClass v2=new MyClass(22);
    v2=v1;
    Console.Writeline(v2.Value);
}
```

# Listing 1.4: Assignment with reference types.

Placing a break point on Line 5 in Listing 1.4 would see two MyClass instances allocated onto the heap.

![](bbox=[0.08, 0.49, 0.73, 0.82])

# Figure 1.4: Variable assignment with reference types.
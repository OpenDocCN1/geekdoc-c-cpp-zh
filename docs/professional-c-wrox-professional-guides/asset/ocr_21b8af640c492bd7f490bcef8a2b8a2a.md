```
class Super
{
public:
Super();
Super(const Super& inSuper);
};
class Sub : public Super
{
public:
Sub();
Sub(const Sub& inSub);
};
Sub::Sub(const Sub& inSub) : Super(inSub)
{
}
```

Similarly, if the subclass overrides operator=, it is almost always necessary to call the parent's version of operator= as well. The only case where you wouldn't do this is if there is some bizarre reason why you only want part of the object assigned when an assignment takes place. The following code shows how to call the parent's assignment operator from the subclass:

```
Sub& Sub::operator=(const Sub& inSub)
{
if (&inSub == this) {
return *this;
}
Super::operator=(inSub) // Calls parent's operator=.
// Do necessary assignments for subclass.
return *this;
}
```

> If your subclass does not specify its own copy constructor or operator=, the parent functionality continues to work. If the subclass does provide its own copy constructor or operators, it needs to explicitly reference the parent versions.

# The Truth about virtual

When you first encountered method overriding earlier in this chapter, we told you that only virtual methods can be properly overridden. The reason we had to add the qualifier properly is that if a method is not virtual, you can still attempt to override it but it will be wrong in subtle ways.

# Hiding Instead of Overriding

The following code shows a superclass and a subclass, each with a single method. The subclass is attempting to override the method in the superclass, but it is not declared to be virtual in the superclass.
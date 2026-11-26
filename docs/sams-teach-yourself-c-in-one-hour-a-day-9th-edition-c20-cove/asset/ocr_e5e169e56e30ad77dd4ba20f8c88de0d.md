> **Caution**
> 
> Refrain from using `reinterpret_cast` in your applications because it suppresses type safety, allowing a type X to be interpreted as an unrelated type Y.

# ## Using const_cast

`const_cast` enables you to turn off the `const` access modifier to an object. You are probably wondering why C++ needs this in the first place. In an ideal situation where programmers write their classes correctly, they remember to use the `const` keyword frequently and in the right places. The practical world is unfortunately way too different, and code like the following is prevalent:

```
class SomeClass
{
public:
    // ...
    void DisplayMembers(); //problem - display function isn't const
};
```

So, when you program a function such as

```
void DisplayAllData (const SomeClass& object)
{
    object.DisplayMembers (); // Compile failure
    // reason: call to a non-const member using a const reference
}
```

You are correct in passing `object` as a `const` reference. After all, a display function should be read only and should not be allowed to call non-`const` member functions; that is, it should not be allowed to call a function that can change the state of the object. However, `SomeClass::DisplayMembers()` ought to be `const`, but unfortunately, it is not. Now, so long as `SomeClass` belongs to you and the source code is in your control, you can make corrective changes to `DisplayMembers()`. In many cases, however, it might belong to a third-party library, and you would not be able to make changes. In situations such as these, `const cast` is your savior.

The code for invoking `DisplayMembers()` in such a scenario is

```
void DisplayAllData (const SomeClass& object)
{
    SomeClass& refData = const_cast<SomeClass&>(object);
    refData.DisplayMembers(); // Allowed!
}
```
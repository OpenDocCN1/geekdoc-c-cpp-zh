The example above defines two actions with differing signatures that share a common enabling condition and update. In the example, the MyFoo method is the implementation of the Foo action and the Bar action. (This case arises when modeling feature slices.)

**Multiple methods per action.** The same action attribute (with user-provided label) may appear in front of methods split across features. This is interpreted as defining a single action whose preconditions and updates are composed. (This case arises when modeling feature slices.)

```
```
[Feature ("Feature1")]
static class C1
{
    [Action ("Foo (y, x)")]
    static void MyFoo(int x, int y) { /* ... */ }
}
```
```

```
```
[Feature ("Feature2")]
static class C2
{
    [Action ("Foo (_, z)")]
    static void MyBar(int z) { /* ... */ }
}
```
```

In this example, a single action with two parameters is defined. The enabling condition of action Foo is the conjunction of the enabling conditions given in the body of MyFoo and MyBar. The update of action Foo is the state change produced by invoking MyFoo and MyBar in any order (the model must be written such that order of update of partial action methods does not matter).

# A.1.4 Enabling conditions

Actions are enabled by Boolean-valued methods called *enabling conditions*, *pre-conditions*, or *guards*.

By convention, the enabling conditions of an action method have the same name as the action method plus Enabled, possibly followed by one or more decimal digits. For example,

```
```
static void FooEnabled() { return mode == Mode.Start; }
static void FooEnabled(int x) { return x > 0; }
static void FooEnabled2(int x) { return x < 100; }
```
```
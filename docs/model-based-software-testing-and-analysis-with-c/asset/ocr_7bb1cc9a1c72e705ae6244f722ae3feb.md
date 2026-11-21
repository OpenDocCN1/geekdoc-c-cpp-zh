"Don't care" parameters. Sometimes (especially when composition is involved, but also for certain test harnessing requirements) you want to include a placeholder parameter in an action's signature. In this case, you would indicate the placeholder with an underscore, _, in the signature.

```
```
[Action("Foo(_: x)")] static void
MyFoo(int x) { _ }
```
```

The action label takes two parameters, but the first parameter is ignored.

# Reordering of arguments.

Overriding the default action label lets you specify a different order of arguments for the action label than is provided by the method being attributed. For example,

```
```
[Action("Foo(y: x)")]
static void MyFoo(int x, int y) { /* ... */ }
```
```

In this example the order of x and y are swapped. Note that all of the input parameters of the method must be mentioned in the action label. No output parameter may be mentioned in the input action label.

Similarly, the order of outputs may be customized:

```
```
[Action(Start="Foo_Start(s, x)",
 Finish="Foo_Finish(s, result)")]
static bool Foo(int x, byref string s, out int val) { /* ... */ }
```
```

In this example the order of result and s are swapped in the label for the output action. It is possible to omit some output parameters of the target method from the output action label if desired. Also, input parameters may appear in the output label.

# "Split" actions.

Sometimes (especially in describing scenarios) it is necessary to say that a method that produces no outputs should be split into start and finish actions. In this case the start and finish actions can be given explicitly.

```
```
[Action(Start="Foo_Start(x)", Finish="Foo_Finish()")]
static void Foo(int x) { /* ... */ }
```
```

# Multiple attributes per method.

More than one action attribute may appear for a given method. This is interpreted as separate actions that share a common update rule.

```
```
[Action("Foo_(_: x)"]
[Action("Bar(x)")]
static void MyFoo(int x) { /* ... */ }
```
```
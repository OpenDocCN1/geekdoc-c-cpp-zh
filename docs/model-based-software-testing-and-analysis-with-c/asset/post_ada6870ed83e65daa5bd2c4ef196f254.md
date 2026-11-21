
The example above defines two actions with differing signatures that share a common enabling condition and update. In the example, the MyFoo method is the implementation of the Foo action and the Bar action. (This case arises when modeling feature slices.)

**Multiple methods per action.** The same action attribute (with user-provided label) may appear in front of methods split across features. This is interpreted as defining a single action whose preconditions and updates are composed. (This case arises when modeling feature slices.)

```
[Feature ("Feature1")]
static class C1
{
    [Action ("Foo (y, x)")]
    static void MyFoo(int x, int y) { /* ... */ }
}
```

```
[Feature ("Feature2")]
static class C2
{
    [Action ("Foo (_, z)")]
    static void MyBar(int z) { /* ... */ }
}
```

In this example, a single action with two parameters is defined. The enabling condition of action Foo is the conjunction of the enabling conditions given in the body of MyFoo and MyBar. The update of action Foo is the state change produced by invoking MyFoo and MyBar in any order (the model must be written such that order of update of partial action methods does not matter).

## A.1.4 Enabling conditions

Actions are enabled by Boolean-valued methods called *enabling conditions*, *pre-conditions*, or *guards*.

By convention, the enabling conditions of an action method have the same name as the action method plus Enabled, possibly followed by one or more decimal digits. For example,

```
static void FooEnabled() { return mode == Mode.Start; }
static void FooEnabled(int x) { return x > 0; }
static void FooEnabled2(int x) { return x < 100; }
```

```
[Action]
static void Foo(int x)
{
    mode = Mode.Running;
}
```

In this example, the methods FooEnabled(), FooEnabled(int), and FooEnabled2(int) are enabling conditions of action Foo.

Note that an action method may have more than one enabling condition by overloading. An enabling condition method may have fewer arguments than (but no more than) its associated action method. The type of each parameter of enabling condition method must match the type of the corresponding parameter in the action method.

A static enabling condition method may be used for an instance-based action method. If the static enabling condition method takes parameters, the first parameter must represent the this parameter:

```
class Bar
{
    static void FooEnabled(Bar obj)
    {
        return obj != null && obj.mode == Mode.Start;
    }

    static void FooEnabled(Bar obj, int x)
    {
        return x > 0;
    }
}
```

```
[Action]
void Foo(int x)
{
    this.mode = Mode.Running;
}
```

## A.1.5 Parameter domains

Model programs may be given finite domains for exploration. This is done using the [Domain] attribute applied to method parameters. The form of the domain attribute is

```
[Domain("name")]
```

where name is a string naming a method, property, or field in the containing class. An example of its use is

```
[Action]
static void Foo([Domain("SomeInts")] int x)
{
    /* ... */
}
```

```
static readonly Set<int> SomeInts = new Set<int>(1, 2, 3, 4);
```

If a method name is given as the domain name and the action method is static, then the domain method must also be static. For an instance-based action method, domain methods may be either static or instance-based. Domain methods must take no parameters. Their return type must be a `Set<T>`, where `T` is the type of the parameter being attributed.

Only types with finite domains have default domains. This includes `System.Boolean` and all `enum` types.

The domain attribute may be applied to instance methods to give the possible values of the implicit `this` parameter of the instance method.

## A.1.6 Accepting state conditions

Runs of a model program may terminate only in an accepting state. The predicates that determine whether a given state is an accepting state are given by the `[AcceptingStateCondition]` attribute. The target of this attribute may be a method, field, or property.

An example of the use of this attribute is

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;

        [AcceptingStateCondition]
        static bool NoPendingRequests()
        {
            return pendingRequests.IsEmpty;
        }
    }
}
```

If the target of an [AcceptingStateCondition] attribute is a method, it is possible for the method to be a static method or an instance method. In the case of an instance method, the state is accepting if the condition holds for all reachable instances of the class. The return type must be System.Boolean.

## A.1.7 State invariants

It is possible to indicate conditions called state invariants that must hold in every state. The failure of any state invariant indicates a modeling error.

The [StateInvariant] attribute indicates that the target method, field, or property must hold in every state.

An example of the use of this attribute is

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;
        static int nPendingRequests = 0;

        [StateInvariant]
        static bool IsConsistent()
        {
            return pendingRequests.Count == nPendingRequests;
        }
    }
}
```

If the target of an [StateInvariant] attribute is a method, it is possible for the method to be a static method or an instance method. In the case of an instance method, the state invariant is said to hold if the return value is true for all reachable instances of the class. The return type must be System.Boolean.

## A.1.8 State filters

A state filter is a Boolean condition that indicates that a state, although valid, should be excluded from exploration. The [StateFilter] attribute indicates that its target method, property, or field is a state filter. A value of true indicates that the state will be included; false means exclusion from exploration.

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;

        [StateFilter]
        static bool LimitNumberOfRequests()
        {
            return pendingRequests.Count < 4;
        }
    }
}
```

State filters are often used in conjunction with a [Feature] attribute so that they may selectively applied.

## A.1.9 State properties

The [StateProperty] attribute indicates additional information that may be used by the exploration algorithm when deciding which states to explore. It may be applied to a method, property, or field. Properties are named. If a name is not given in the attribute, the property name defaults to the target name.

```
namespace MyModelProgram
{
    static class Contract
    {
        static Set<int> pendingRequests = Set<int>.EmptySet;

        [StateProperty("NumberOfRequests")]
        static int RequestCount()
        {
            return pendingRequests.Count;
        }
    }
}
```

## A.1.10 Requirements

It is sometimes useful to document the link between the elements of a model program and a natural language requirements document. We use an attribute in the form [Requirement("string")] for this purpose. The string provides traceability back to an external requirement source.

Requirement strings are printed in error contexts such as conformance failures and state invariant violations. They can also be used to check for coverage of requirements.

The [Requirement] attribute may be applied to any .NET attributable element. More than one [Requirement] attribute may be provided for an entity.

```
static class Bar
{
    [Requirement("*XYZ spec 3.2.4: Foo parameter must be nonnegative*")]
    static void FooEnabled(int x)
    {
        return x > 0;
    }

    [Action]
    static void Foo(int x) { /* ... */ }
}
```

## A.2 Data types

## A.2.1 Compound value

CompoundValue

Base class for data records with structural equality.

### Syntax

```
public abstract class CompoundValue : AbstractValue, IComparable
```

### Methods

- **CompareTo(Object)**
  Term order. Comparison is based on type and recursively on fields.

- **ContainsObjectIds()**
  Determines if this value has an object id (i.e., is of type LabeledInstance) or has a subtree that has an object id (e.g., a set of instances).

- **Equality(CompoundValue, CompoundValue)**
  Term equality.

- **FieldValues()**
  Returns an enumeration of all (readonly) field values of this compound value in a fixed order.

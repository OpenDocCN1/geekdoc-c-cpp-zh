
```
interface IForm
{
    void Paint();
}

class Page : IControl, IForm
{
    public void Paint() { ... }
}
```

Here, the Paint methods of both IControl and IForm are mapped onto the Paint method in Page. It is, of course, also possible to have separate explicit interface member implementations for the two methods.

If a class or struct implements an interface that contains hidden members, then some members must necessarily be implemented through explicit interface member implementations. For example:

```
interface IBase
{
    int P { get; }
}

interface IDerived : IBase
{
    new int P();
}
```

An implementation of this interface would require at least one explicit interface member implementation, and would take one of the following forms:

```
class C : IDerived
{
    int IBase.P { get (...) }
    int IDerived.P() (...) 
}
```

```
class C : IDerived
{
    public int P { get (...) }
    int IDerived.P() (...) 
}
```

```
class C : IDerived
{
    int IBase.P { get (...) }
    public int P() (...) 
}
```

When a class implements multiple interfaces that have the same base interface, there can be only one implementation of the base interface. In the example

```
interface IControl
{
    void Paint();
}
interface ITextBox : IControl
{
    void SetText(string text);
}
interface IListBox : IControl
{
    void SetItems(string[] items);
}
class ComboBox : IControl, ITextBox, IListBox
{
    void IControl.Paint() {...}
    void ITextBox.SetText(string text) {...}
    void IListBox.SetItems(string[] items) {...}
}
```

it is not possible to have separate implementations for the IControl named in the base class list, the IControl inherited by ITextBox, and the IControl inherited by IListBox. Indeed, there is no notion of a separate identity for these interfaces. Rather, the implementations of ITextBox and IListBox share the same implementation of IControl, and ComboBox is simply considered to implement three interfaces: IControl, ITextBox, and IListBox.

The members of a base class participate in interface mapping. In the example

```
interface Interface1
{
    void F();
}
class Class1
{
    public void F() { }
    public void G() { }
}
class Class2 : Class1, Interface1
{
    new public void G() { }
}
```

the method F in Class1 is used in Class2's implementation of Interface1.

## 13.4.5 Interface Implementation Inheritance

A class inherits all interface implementations provided by its base classes.

> **BILL WAGNER** Eric's earlier comment about “inheritance” being an unfortunate word choice is even more true in this section. Interface methods behave differently than either virtual or non-virtual methods declared in base classes. It can take some time to get your mind around exactly which method is the best choice when multiple classes in a hierarchy declare implementation of an interface. As you read this section, you’ll see many different rules for selecting the best method when that method is defined in an interface.

Without explicitly *reimplementing* an interface, a derived class cannot in any way alter the interface mappings it inherits from its base classes. For example, in the declarations

```
interface IControl
{
    void Paint();
}
class Control : IControl
{
    public void Paint() { ... }
}
class TextBox : Control
{
    new public void Paint() { ... }
}
```

the Paint method in TextBox hides the Paint method in Control, but it does not alter the mapping of Control.Paint onto IControl.Paint, and calls to Paint through class instances and interface instances will have the following effects:

```
Control c = new Control();
TextBox t = new TextBox();
IControl ic = c;
IControl it = t;
c.Paint();        // Invokes Control.Paint();
t.Paint();        // Invokes TextBox.Paint();
ic.Paint();       // Invokes Control.Paint();
it.Paint();       // Invokes Control.Paint();
```

However, when an interface method is mapped onto a virtual method in a class, it is possible for derived classes to override the mapped method and alter the implementation of the interface. For example, after rewriting the declarations above to

```
interface IControl
{
    void Paint();
}

class Control: IControl
{
    public virtual void Paint() {...}
}

class TextBox: Control
{
    public override void Paint() {...}
}
```

the following effects will now be observed:

```
Control c = new Control();
TextBox t = new TextBox();
IControl ic = c;
IControl it = t;
c.Paint();        // Invokes Control.Paint();
t.Paint();        // Invokes TextBox.Paint();
ic.Paint();       // Invokes Control.Paint();
it.Paint();       // Invokes TextBox.Paint();
```

Since explicit interface member implementations cannot be declared as virtual, it is not possible to override an explicit interface member implementation. However, it is perfectly valid for an explicit interface member implementation to call another method, and that other method can be declared as virtual to allow derived classes to override it. For example:

```
interface IControl
{
    void Paint();
}

class Control: IControl
{
    void IControl.Paint() { PaintControl(); }

    protected virtual void PaintControl() {...}
}

class TextBox: Control
{
    protected override void PaintControl() {...}
}
```

Here, classes derived from Control can specialize the implementation of IControl.Paint by overriding the PaintControl method.

## 13.4.6 Interface Reimplementation

A class that inherits an interface implementation is permitted to reimplement the interface by including it in the base class list.

A reimplementation of an interface follows exactly the same interface mapping rules as an initial implementation of an interface. Thus the inherited interface mapping has no effect whatsoever on the interface mapping established for the reimplementation of the interface. For example, in the declarations

```
interface IControl
{
    void Paint();
}

class Control: IControl
{
    void IControl.Paint() {...}
}

class MyControl: Control, IControl
{
    public void Paint() {}
}
```

the fact that Control maps IControl.Paint onto Control.IControl.Paint doesn't affect the reimplementation in MyControl, which maps IControl.Paint onto MyControl.Paint.

Inherited public member declarations and inherited explicit interface member declarations participate in the interface mapping process for reimplemented interfaces. For example:

```
interface IMethods
{
    void F();
    void G();
    void H();
    void I();
}

class Base: IMethods
{
    void IMethods.F() {}
    public void G() {}
    public void H() {}
    public void I() {}
}
```

## 13. Interfaces

```
class Derived: Base, IMethods
{
    public void F() {}
    void IMethods.H() {}
}
```

Here, the implementation of IMethods in Derived maps the interface methods onto Derived.F, Base.IMethods.G, Derived.IMethods.H, and Base.I.

When a class implements an interface, it implicitly also implements all of that interface’s base interfaces. Likewise, a reimplementation of an interface is also implicitly a reimplementation of all of the interface’s base interfaces. For example:

```
interface IBase
{
    void F();
}
interface IDerived: IBase
{
    void G();
}
class C: IDerived
{
    void IBase.F() ({...})
    void IDerived.G() ({...})
}
class D: C, IDerived
{
    public void F() ({...})
    public void G() ({...})
}
```

Here, the reimplementation of IDerived also reimplements IBase, mapping IBase.F onto D.F.

> JON SKEET While this sort of thing is genuinely useful on certain occasions, it should typically be avoided because it is a source of great confusion. Usually, every call using the same method name and the same argument list on the same object should result in the same method being invoked. There are any number of ways to stray from this happy situation, and they should all be used with extreme caution, and only where absolutely necessary.

## 13.4.7 Abstract Classes and Interfaces

Like a nonabstract class, an abstract class must provide implementations of all members of the interfaces that are listed in the base class list of the class. However, an abstract class is permitted to map interface methods onto abstract methods. For example:

```
interface IMethods
{
    void F();
    void G();
}

abstract class C: IMethods
{
    public abstract void F();
    public abstract void G();
}
```

Here, the implementation of IMethods maps F and G onto abstract methods, which must be overridden in nonabstract classes that derive from C.

Note that explicit interface member implementations cannot be abstract, but explicit interface member implementations are, of course, permitted to call abstract methods. For example:

```
interface IMethods
{
    void F();
    void G();
}

abstract class C: IMethods
{
    void IMethods.F() { FF(); }
    void IMethods.G() { GG(); }
    protected abstract void FF();
    protected abstract void GG();
}
```

Here, nonabstract classes that derive from C would be required to override FF and GG, thus providing the actual implementation of IMethods.

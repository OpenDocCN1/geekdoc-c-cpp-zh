
could also have arbitrarily many children, this questionable approach would generate serious difficulties.

**NOTE**

Generally speaking, QObjects without a parent should be defined on the program stack, and those with a parent should be dynamically created on the heap. This helps to guarantee that correct destruction can take place: An object on the stack, which has no parent, will be destroyed when its scope is eliminated (e.g., when the function in which it was defined returns, or when the flow of control leaves the block in which it was defined). Then, prior to its destruction, the (stack) object destroys its (heap) children.

## 8.1 Values and Objects

C++ types can divided into two categories: value types and object types.

Instances of **value types** are usually relatively simple, occupy contiguous memory space, and can be copied or compared quickly. Examples of value types: `Anything*`, `int`, `char`, `QString`, `QDate`, and `QVariant`.

### QVariant

`QVariant` is a special union type that can hold all copyable built-in types and programmer-defined types. An interesting thing about `QVariant` and the types it already supports, such as `QList`, `QImage`, `QString`, `QMap`, `QHash`, is that they all support implicit sharing, copy on write, and reference counting. This means it is relatively cheap to copy, pass, and return them by value. See `QMetaType::Type` for a list of the supported types, and Section 11.5 for more details about how implicit sharing is achieved.

Any class that has a `public` default constructor, copy constructor, and copy assignment operator is a value type.

Instances of **object types**, on the other hand, are typically more complex and maintain some sort of identity. Object types are rarely copied (cloned). If cloning is permitted, the operation is usually expensive and results in a new object (graph) that has a separate identity from the original.

The designers of `QObject` asserted an unequivocal “no-copy” policy by designating its assignment operator and copy constructor `private`. This effectively prevents the compiler from generating assignment operators and copy constructors for QObject-derived classes. One consequence of this scheme is that any attempt to pass or return QObject-derived classes by value to or from functions results in a compile time error.

**TIP**
There is never a good reason to create a QList, QString, QHash, QImage, or any other QVariant-related type on the heap. Don't do it. Let Qt do the reference counting and memory management for you.

## 8.2 Composite Pattern: Parents and Children

According to [Gamma95], the **Composite pattern** is intended to facilitate building complex (composite) objects from simpler (component) parts by representing the part-whole hierarchies as tree-like structures. This must be done in such a way that clients do not need to distinguish between simple parts and more complex parts that are made up of (i.e., contain) simpler parts.

Figure 8.2 describes the Composite pattern. In this diagram, there are two distinct classes for describing two roles:

- A composite object is something that can contain children.
- A component object is something that can have a parent.

![](img/12fdd2321a174fc4308428425c32fe0d_294_0.png)

FIGURE 8.2 Components and Composites

Many Qt classes use the Composite pattern: QObject, QWidget, QTreeWidgetItem, QDomNode, QHelpContentItem, QResource. The Composite pattern can be found in just about any tree-based structure.

In Figure 8.3, you can see that QObject is both composite and component. You can express the whole-part relationship as a parent-child relationship between QObjects. The highest level (i.e., most “composite”) QObject in such a tree (i.e., the root of the tree) will have children but no parent. The simplest QObjects (i.e., the leaf nodes of this tree) each have a parent but no children. Client code can recursively deal with each node of the tree.

![](img/12fdd2321a174fc4308428425c32fe0d_295_0.png)

FIGURE 8.3 QObject: Composite and Component

For an example of how the Composite pattern might be used, let’s look at Suffolk University. In 1906 the founder, Gleason Archer, decided to start teaching the principles of law to a small group of tradesmen who wanted to become lawyers. He was assisted by one secretary and, after a while, a few instructors. The organizational chart for this new school was quite simple: a single office consisting of several employees with various tasks. As the enterprise grew, the chart gradually became more complex with the addition of new offices and departments. Today, more than a hundred years later, the Law School has been joined with a College of Arts and Sciences, a Business School, a School of Art and Design, campuses abroad, and many specialized offices so that the organizational chart has become quite complex and promises to become more so. Figure 8.4 shows an abbreviated and simplified subchart of today's Suffolk University.

![](img/12fdd2321a174fc4308428425c32fe0d_296_0.png)

FIGURE 8.4 Suffolk University Organizational Chart

Each box in this chart is a component. It may be a composite and have subcomponents which, in turn, may be composite or simple components. For example, the PresidentOffice has individual employees (e.g., the president and his assistants) and suboffices (e.g., DiversityServices). The leaves of this tree are the individual employees of the organization.

You can use the Composite pattern to model this structure. Each node of the tree can be represented by an object of type orgUnit.

```
class OrgUnit : public QObject {
public:
    QString getName();
    double getSalary();
private:
    QString m_Name;
    double m_Salary;
};
```

The `QObject` public interface enables you to build up a tree-like representation of the organization with code that instantiates an `OrgUnit` and then calls `setParent()` to add it to the appropriate child list.

For each `OrgUnit` pointer `ouptr` in the tree, initialize its `m_Salary` data member as follows:

- If `ouptr` points to an individual employee, use that employee's actual salary.
- Otherwise initialize it to 0.

You can implement the `getSalary()` method like this:

```
double OrgUnit::getSalary() {
    QList<OrgUnit*> childlist = findChildren<OrgUnit*>();
    double salaryTotal (m_Salary);
    if(!childlist.isEmpty())
        foreach(OrgUnit* ouptr, childlist)
            salaryTotal += ouptr->getSalary();
    return salaryTotal;
}
```

A call to `getSalary()` from any particular node returns the total salary for the part of the university represented by the subtree whose root is that node. For example, if `ouptr` points to `University`, `ouptr->getSalary()` returns the total salary for the entire university. If `ouptr` points to `EnglishDept`, then `ouptr->getSalary()` returns the total salary for the English Department. If `ouptr` points to `ProfE`, `ouptr->getSalary()` simply returns `ProfE`'s individual salary.

### 8.2.1 Finding Children

Each `QObject` can have an unlimited number of `QObject` children. The addresses of these children are stored in a special container of `QObject` pointers.3 `QObject` has a member function that returns a list of pointers to all the child objects of the host object. The prototype for this function is

```
const QObjectList& QObject::children() const
```

3 Recall: any object derived from `QObject` is called a `QObject`. Also, a `QObject` pointer can store the address of a derived object.

The order in which the child objects appear in the list is (initially) the order in which they were added to the list. There are certain runtime operations that can change that order.4

QObject also provides two overloaded (recursive) functions named findChildren(). Each returns a list of children that satisfy certain conditions. The prototype of one of the overloaded forms looks like this:

```
QList<T*> parentObj.findChildren<T>( const QString& name = QString() ) const
```

The function returns a list of child objects of type T that have an object name equal to name. If name is the empty string, findChildren() works as a class filter—returning a QList of pointers to all children that can be cast to type T.

### EXAMPLE 8.1 src/findchildren/findchildren.cpp

```
[ . . . ]
/* Filter on Customer* */
QList<Customer*> custlist = parent.findChildren<Customer*>();
foreach (const Customer* current, custlist) {
    qDebug() << current->toString();
}
[ . . . ]
```

This is a simple example so, to make it more realistic, imagine the parent object is a SalesManager whose child list may contain pointers to Supplier, SupportStaff, and SalesPerson objects which, in turn, have child lists that may contain pointers to Customer, TravelAgent, and other associated objects.

4 e.g., raising (or lowering) a QWidget child, which visually places the widget in front of (or behind) all overlapping sibling widgets
5 Section 19.7 discusses type conversion and casting.

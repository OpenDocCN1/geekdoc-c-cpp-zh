+   With the **Initializer** List, following steps are followed by compiler:
+   1. Copy constructor of “Type” class is called to initialize: variable(a).

```
someClass() : m1(7), m2(33), m2(4) ← initializer list
{ }
```

Why not initialize members in the body of the constructor? The reasons are complex, but have to do with the fact that members initialized in the initializer list are given a value before the constructor even starts to execute. This is important in some situations. For example, the initializer list is the only way to initialize const member data and references.

# Counter Output

The main() part of this program exercises the Counter class by creating two counters, c1 and c2. It causes the counters to display their initial values, which—as arranged by the constructor—are 0. It then increments c1 once and c2 twice, and again causes the counters to display themselves (non-criminal behavior in this context).

Here is the output:

```
c1=0
c2=0
c1=1
c2=2
```

If this is not enough proof that the constructor is operating as advertised, we can rewrite the constructor to print a message when it executes.

```
Counter() : count(0)
{ cout << "I'm the constructor\n"; }
```

Now the program’s output looks like this:

```
I'm the constructor
I'm the constructor
```
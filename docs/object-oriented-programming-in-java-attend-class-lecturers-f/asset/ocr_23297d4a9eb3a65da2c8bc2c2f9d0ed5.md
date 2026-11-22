# Output:

![](bbox=[0.05, 0.06, 0.5, 0.16])

# Implementation-2:

Interface has two methods. But a class is implementing only one. Then the class itself becomes abstract.

```
package javaclassnotes.programs;
```

```
interface MyInterface2
{
    void show1();
    void show2();
}
```

```
abstract class MyClass2 implements MyInterface2
{
    @Override
    public void show1()
    {
        System.out.println("MyClass2 is implementing the show1()
method.");
    }
}
```

Note: So the formula is: A class needs to implement all the methods defined in the interface. Otherwise, it will be an abstract class.

# Implementation-3:

A class is implementing multiple interfaces.

```
package javaclassnotes.programs;
```

```
interface MyInterface3A
{
    void show3A();
}
```
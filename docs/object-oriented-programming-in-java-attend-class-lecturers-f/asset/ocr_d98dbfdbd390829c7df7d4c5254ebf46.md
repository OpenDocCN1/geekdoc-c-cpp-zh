```
{
//It is a constructor. It has no return type.
A1()
{
    System.out.println("Constructor with no argument");
}
//It is a method. It has return types.
void A1()
{
    System.out.println("I am a method");
}
}
```

Sure. Now, the following lines inside main function

```
A1 ob1=new A1();
    ob1.A1(5);
```

can create output like this:

![](bbox=[0.05, 0.5, 0.5, 0.6])
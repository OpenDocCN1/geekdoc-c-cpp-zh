```
int c;
B2(int a, int b,int c)
{
    super(a,b);
    System.out.println("I am in Child constructor");
    this.c=c;
}

void childMethod()
{
    System.out.println("I am a Child method");
    System.out.println("Now I am going to call the Parent method");
    super.parentMethod();
}
}
```

```
class Test2
{
    public static void main(String args[])
    {
        System.out.println("*** The use of super keyword Demo***");
        B2 obB2=new B2(1,2,3);
        System.out.println("a in ObB2="+ obB2.a);
        System.out.println("b in ObB2="+ obB2.b);
        System.out.println("c in ObB2="+ obB2.c);
        obB2.childMethod();
    }
}
```

Output:
interpreted as; thus, if x is a variable of type union IntOrReal, then x.i is always interpreted as an int, and x.r is always interpreted as a double. These component names should not be confused with a discriminant, which is a separate component that indicates which data type the value really is, as opposed to which type we may think it is. A discriminant can be imitated in C as follows:

```
enum Disc {IsInt, IsReal};
struct IntOrReal{
    enum Disc which;
    union{
        int i;
        double r;
    } val;
};
```

and could be used as follows:

```
IntOrReal x;
x.which = IsReal;
x.val.r = 2.3;
...
if (x.which == IsInt) printf("%d\n",x.val.i);
else printf("%g\n",x.val.r);
```

Of course, this is still unsafe, since it is up to the programmer to generate the appropriate test code (and the components can also be assigned individually and arbitrarily).

Ada has a completely safe union mechanism, called a variant record. The above C code written in Ada would look as follows:

```
type Disc is (IsInt, IsReal);
type IntOrReal (which: Disc) is
    record
        case which is
            when IsInt => i: integer;
            when IsReal => r: float;
        end case;
    end record;
    ...
    x: IntOrReal := (IsReal,2.3);
```

Note how in Ada the IntOrReal variable x must be assigned both the discriminant and a corresponding appropriate value at the same time—it is this feature that guarantees safety. Also, if the code tries to access the wrong variant during execution (which cannot be predicted at translation time):
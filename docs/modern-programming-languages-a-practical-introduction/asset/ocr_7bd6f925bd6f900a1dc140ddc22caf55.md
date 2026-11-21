The following example, by contrast, shows how function values in ML may persist after the function that created them has returned.

```
fun FunToAddX x =
    let
        fun addX y =
            y + x;
    in
        addX
    end;
```

This example creates a function addX, just as addXToAll did, but then returns that function to the caller. The value of FunToAddX 3, for example, would be a function that adds 3 to any parameter. That means that this test function should always return the value 8:

```
fun test () =
    let
        val f = FunToAddX 3;
    in
        f 5
    end;
```

When test is run, it calls FunToAddX, passing it the value 3. This illustration shows the contents of memory just before FunToAddX returns. The local variable f in test does not yet have a value.

![](bbox=[0.36, 0.525, 0.64, 0.745])
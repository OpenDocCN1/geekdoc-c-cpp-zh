```
void Start ()
{
    zombie firstZombie = new zombie("stubbs");
    zombie secondZombie = new zombie("jackson");
    zombie thirdZombie = new zombie("bob");
    ThreeThings SomeThings = new ThreeThings(firstZombie, secondZombie,
    thirdZombie);
    Debug.Log(SomeThings);
}
```

But wait; we're getting an error!

Assets/Generics.cs(57,17): error CS0305: Using the generic type 'Generics.ThreeThings<T>' requires '1' type argument(s)

What does this mean? The <Generics.zombie> infers that the object being created is of type Generic. This means that when we deal with generic types, we need to inform ThreeThings what it's going to be. Therefore, to fix this, we need to tell <T> what it is.

```
void Start ()
{
    zombie firstZombie = new zombie("stubbs");
    zombie secondZombie = new zombie("jackson");
    zombie thirdZombie = new zombie("bob");
    ThreeThings<zombie> SomeThings =
    new ThreeThings<zombie>(firstZombie, secondZombie, thirdZombie);
    Debug.Log(SomeThings);
}
```

We need to tell ThreeThings that it's going to be dealing with <zombie> as the generic type. However, there's a more clever trick to dealing with generic types.

# 7.14.4 Var

Normally, when we use types, we'd create a type by assigning it explicitly. For instance, zombie firstZombie = new zombie("stubbs") is an explicit type. It's a zombie and we knew that when it was created because it's a zombie class object. This is the same int a = 10;, which means that a is an int and it's assigned 10 as a value. This changes when the type can be anything and we don't necessarily know what it's going to be ahead of time.

To the computer, it's saying "The thing that SomeThings might turn into is going to be a generic of what ThreeThings is about to be assigned." We have to remind ourselves that computers aren't clever enough to figure this out. However, we can work with generics in a more straightforward way with the var keyword.

```
void Start ()
{
    zombie firstZombie = new zombie("stubbs");
    zombie secondZombie = new zombie("jackson");
    zombie thirdZombie = new zombie("bob");
    var SomeThings =
    new ThreeThings<zombie>(firstZombie, secondZombie, thirdZombie);
    Debug.Log(SomeThings);
}
```

Here we use var SomeThings to tell the computer to expect any data type to store into SomeThings. That's right, any data type. There are some limitations, as one might expect with anything to do with computers, but var is a very open keyword. The var keyword means to implicitly get a type once it's
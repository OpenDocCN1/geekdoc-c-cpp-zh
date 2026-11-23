```
else
    new Person("Arnold", "Schwarzenegger", 50)
```

Fields can also be declared as static, using val-based syntax similar to that seen for instance fields, with all the usual dire warnings about shared state and recommendations to avoid it:

```
[<Class>]
type Skynet() =
    [<DefaultValue>]
    static val mutable private terminatorsBuilt : int64
    static member CreateTerminator() =
        static val mutable terminatorsBuilt <- Skynet.terminatorsBuilt+1L
        new Person("T", "800", 0)
    static member AfterJudgmentDay =
        with
            let jd = new System.DateTime(1997, 8, 29)
            System.DateTime.Now.ToBinary() > jd.ToBinary()
```

Static fields can also be introduced via let declarations:

```
[<Class>]
type Skynet() =
    [<DefaultValue>]
    static val mutable private terminatorsBuilt : int64
    static member CreateTerminator() =
        static val mutable terminatorsBuilt <- Skynet.terminatorsBuilt+1L
        new Person("T", "800", 0)
    static member AfterJudgmentDay =
        with
            let jd = new System.DateTime(1997, 8, 29)
            System.DateTime.Now.ToBinary() > jd.ToBinary()
    static let humansKilled = 3000000000L
```

Code snippet Class.fs

The static let creates an immutable, private field, unless prefixed with the mutable keyword, as described in the discussion about let-declared fields earlier in this chapter. Note that just as with the val-declared static field, let-declared fields also need to be prefixed with the type name when referenced, even within the type itself.

# Operator Overloading

F# permits the definition of methods whose name is actually a set of non-alphanumeric symbols, frequently known as operator overloading in other languages. Technically, that term is inappropriate here, because F# not only allows the definition of methods whose name matches that of traditional operators (+, -, and so on) but also to define new operators that have never been defined before.

Defining an operator is similar to defining a static method, except that the operator symbol is used instead of an alphanumeric name and wrapped in parentheses:

```
[<Class>]
type Munchkin() =
    let mutable lv = 1
    let mutable armor : Item =
```
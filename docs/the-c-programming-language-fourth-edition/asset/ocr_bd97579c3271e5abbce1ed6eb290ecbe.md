```
void f(Warning key)
{
switch (key) {
case Warning::green:
// do something
break;
case Warning::orang e:
// do something
break;
```

220

# Structures, Unions, and Enumerations

# Chapter 8

```
case Warning::red:
// do something
break;
}
}
```

A human might notice that yellow was missing, and a compiler might issue a warning because only three out of four Warning values are handled.

An enumerator can be initialized by a constant expression (§10.4) of integral type (§6.2.1). For example:
```
{
// ...
}
```

Curiously, **override** is not a keyword; it is what is called a *contextual keyword*. That is, **override** has

# **Section 20.3.4.1**

# **override**

591

a special meaning in a few contexts but can be used as an identifier elsewhere. For example: `int override = 7;`

```
struct Dx : Base {
int override;
int f() override
{
return override + ::override;
}
};
```

Don’t indulge in such cleverness; it complicates maintenance. The only reason that **override** is a contextual keyword, rather than an ordinary keyword, is that there exists a significant amount of code that has used **override** as an ordinary identifier for decades. The other contextual keyword is **final** (§20.3.4.2).

# **20.3.4.2 final**
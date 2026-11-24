```
vs = vc; // error: vector<Shape> required
void f(vector<Shape>&);
f(vc); // error: vector<Shape> required
```

But why not? After all, you say, I can convert a Circle to a Shape! Actually, no, you can't. You can convert a Circle* to a Shape* and a Circle& to a Shape&, but we deliberately disabled assignment of Shapes, so that you wouldn't have to wonder what would happen if you put a Circle with radius into a Shape variable that doesn't have a radius (§14.2.4). What would have happened – had we allowed it – would have been what is called "slicing" and is the class object equivalent to integer truncation (§3.9.2).

So we try again using pointers:

```
vector<Shape*> vps;
vector<Circle*> vpc;
vps = vpc; // error: vector<Shape*> required
void f(vector<Shape*>&);
f(vpc); // error: vector<Shape*> required
```

Again, the type system resists; why? Consider what f() might do:

```
void f(vector<Shape*>& v)
{
v.push_back(new Rectangle(Point(0,0),Point(100,100)));
}
```

Obviously, we can put a Rectangle* into a vector<Shape*>. However, if that vector<Shape*> was everwhere considered to be a vector<Circle*>, someone would get a nasty surprise. In particular, had the compiler accepted the example above, what would a Rectangle* be doing in vpc? Inheritance is a powerful and subtle mechanism and templates do not implicitly extend its reach. There are ways of using templates to express inheritance, but they are beyond the scope of this book. Just remember that "D is a B" does not imply "C<D> is a C<B>" for an arbitrary template C – and we should value that as a protection against accidental type violations. See also §25.4.4.

# 19.3.4 Integers as template parameters

Obviously, it is useful to parameterize classes with types. How about parameterizing classes with "other things," such as integer values and string values? Basically, any kind of argument can be useful, but we'll consider only type and integer parameters. Other kinds of parameters are less frequently useful, and C++'s support for other kinds of parameters is such that their use requires quite detailed knowledge of language features.
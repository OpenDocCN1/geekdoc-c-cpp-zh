```
Foo ()
{
    T x;
    x.val = 1;
};
```

Then T can't be an integer because x (which is of type T) must have a field called val and integers do not have fields at all, and they definitely don't have a field called val.

If we write

```
Foo<int> a;
```

The code would fail to compile.

It's duck typing again (see Duck typing on page 326)—the template doesn't care about the exact type it is given, but it does care that the type "fit" into the code. In this case, an integer doesn't support the "x.val" syntax, so the compiler rejects it.

The vector template has a similar constraint on its second parameter—it needs to be a type that supports more functionality than a basic integer provides. All of that errors are complaining about the many different ways that int would be an invalid type for that template parameter!

When confronted by this massive wall of text, it is best, as always, to start at the top of the error message and try to fix a single error at a time. I'm going to pull out only the text up to the point where I see the word "error".

```
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h: In instantiation
of 'std::_Vector_base<int, int>':
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:159:
instantiated from 'std::vector<int, int>'
template_err.cc:6:   instantiated from here
/usr/lib/gcc/x86_64-redhat-
linux/4.1.2/.../.../.../include/c++/4.1.2/bits/stl_vector.h:78: error: 'int'
is not a class, struct, or union type
```

Okay, that's much better, right? It's only a few lines—almost like what we saw in the earlier section on duck typing (see Duck typing on page 326). We can handle this!

Let's go through this simpler error message. Notice the first line says "in instantiation of std::Vector_base<int, int>." A template instantiation just means, "When trying to compile a template with this set of template parameters." This error indicates that there is a problem creating a template with those parameters (Vector_base is a helper class used to implement vector). The next line indicates that the Vector_base template failed to compile because of an attempt to create the template vector<int, int>, and it tells you that it comes from the file template_err.cc on line 6; template_err.cc is our code, so now we know the line of code that caused the problem.
```
p->real0():
```

+   .

If we unconditionally declare **operator->()**, we get a “-> used on a non-class pointer” error at instantiation time for the definition of **Smart_pointer<double>::operator->()**.

+   .

If we conditionally declare **operator->()** using **Enable_if**, if we use -> on a **smart_ptr<double>**, we get a “**Smart_ptr<double>::operator->()** not defined” error at the point of use of **Smart_ptr<double>::operator->()**.

In either case, we do not get an error unless we use -> on a **smart_ptr<T>** where **T** is not a class.

We hav

e

moved

the error detection and reporting from the implementation of **smart_pointer<T>::operator->()** to its declaration. Depending on the compiler and especially on how deep in a nest of template instantiations the error happens, this can make a significant difference.

In general, it is preferable to specify templates precisely so as to detect errors early rather than relying on bad instantiations being caught. In this sense, we can see **Enable_if** as a variant of the idea of a concept (§24.3): it allows a more precise specification of the requirements of a template.

# 28.4.1 Use of Enable_if

For many uses, the functionality of **enable_if** is pretty ideal. However, the notation we have to use is often awkward. Consider:
**Vector(int)** defines how objects of type **Vector** are constructed. In particular, it states that it needs an integer to do that. That integer is used as the number of elements. The constructor initializes the **Vector** members using a member initializer list:

```
:elem(new double[s]), sz{s}
```

That is, we first initialize **elem** with a pointer to *s* elements of type **double** obtained from the free store. Then, we initialize *sz* to *s*.

Access to elements is provided by a subscript function, called **operator[]**. It returns a reference to the appropriate element (a **double&**).

The **size()** function is supplied to give users the number of elements.

Obviously, error handling is completely missing, but we'll return to that in §2.4.3. Similarly, we did not provide a mechanism to “give back” the array of **doubles** acquired by **new**; §3.2.1.2 shows how to use a destructor to elegantly do that.

# 2.3.3 Enumerations

In addition to classes, C++ supports a simple form of user-defined type for which we can enumerate the values:

```
enum class Color { red, blue, green };
enum class Traffic_light { green, yellow, red };
```

```
Color col = Color::red;
Traffic_light light = Traffic_light::red;
```

Note that enumerators (e.g., **red**) are in the scope of their **enum class**, so that they can be used repeatedly in different **enum classes** without confusion. For example, **Color::red** is **Color**'s **red** which is different from **Traffic_light::red**.

Enumerations are used to represent small sets of integer values. They are used to make code more readable and less error-prone than it would have been had the symbolic (and mnemonic) enumerator names not been used.

The **class** after the **enum** specifies that an enumeration is strongly typed and that its enumerators are scoped. Being separate types, **enum classes** help prevent accidental misuses of constants. In particular, we cannot mix **Traffic_light** and **Color** values:

```
Color x = red;            // error: which red?
Color y = Traffic_light::red; // error: that red is not a Color
Color z = Color::red;      // OK
```

Similarly, we cannot implicitly mix **Color** and integer values:

```
int i = Color::red; // error: Color::red is not an int
Color c = 2;        // error: 2 is not a Color
```

If you don't want to explicitly qualify enumerator names and want enumerator values to be **ints** (without the need for an explicit conversion), you can remove the **class** from **enum class** to get a “plain **enum**” (§8.4.2).

By default, an **enum class** has only assignment, initialization, and comparisons (e.g., **==** and **<**; §2.2.2) defined. However, an enumeration is a user-defined type so we can define operators for it:
Asking a candidate to define `const` is a classic C++ interview question. The keyword provides a sliding scale with which an interviewer can assess an answer. For example, a fair candidate will talk about `const` variables. A good candidate will explain `const` member functions and pass-by-reference-to-`const` and explain why this can be more efficient than pass-by-value. A great candidate might talk about the relationship of `const` to thread-safety (discussed in Chapter 27, “Multithreaded Programming with C++”), show how to define `static const` data members (discussed in Chapter 9, “Mastering Classes and Objects”), or differentiate `const` from `constexpr` (see Chapter 9).

Certain topics described in this chapter also come in find-the-bug type problems. Be on the lookout for misuse of references. For example, imagine a class that contains a reference as a data member:

```
class Gwyneth
{
private:
    int& m_caversham;
};

int main()
{
    Gwyneth g;
}
```

The statement in `main()` won’t compile, and the compiler will spit out an error saying that it attempts to reference a deleted function. Because `m_caversham` is a reference, it needs to be bound to a variable when the class is constructed. The compiler-generated default constructor cannot do that, so the compiler implicitly deletes the default constructor of `Gwyneth`. You need to provide a constructor and initialize the reference in the constructor initializer. The class could take the variable to be referenced as a parameter to the constructor:

```
class Gwyneth
{
public:
    explicit Gwyneth(int& i) : m_caversham { i } { }
private:
    int& m_caversham;
};
```

# CHAPTERS 2 AND 21: WORKING WITH STRINGS AND STRING VIEWS, AND STRING LOCALIZATION AND REGULAR EXPRESSIONS

Strings are important and are used in almost every kind of application. An interviewer will most likely ask at least one question related to string handling in C++.

# Things to Remember

+   - The `std::string` and `string_view` classes
+   - To prefer `const string&` or `string` as function return type instead of `string_view`
+   - Differences between the C++ `std::string` class and C-style (`char*`) strings, including why C-style strings should be avoided
The mechanism for accepting a {} -list is a function (often a constructor) taking an argument of type std::initializer_list<T> . For example:

```
void f(initializer_list<int>);
f({1,2});
f({23,345,4567,56789});
f({}); // the empty list
f{1,2}; // error : function call () missing
```

years.insert t({{"Bjarne","Stroustrup"},{1950, 1975, 1985}}); The initializer list can be of arbitrary length but must be homogeneous. That is, all elements must be of the template argument type, T, or implicitly convertible to T.

# 17.3.4.1 initializer_list Constructor Disambiguation

When you have sev eral constructors for a class, the usual overload resolution rules (§12.3) are used ptg10564057 to select the right one for a given set of arguments. For selecting a constructor, default and initializer lists take precedence. Consider:

```
struct X {
X(initializer_list<int>);
X();
X(int);
};
```

X x0 {}; // empty list: default constructor or initializer-list constructor? (the default constructor) X x1 {1}; // one integer: an int argument or a list of one element? (the initializer-list constructor) The rules are:
```
// ...
copy(x,y,false); // error
}
ptg10564057
}
```

It would be a good guess that the author of User meant for User::alg() to call User::copy(). However, that's not what happens. The compiler notices that Index really is a vector defined in std and looks to see if a relevant function is available in std. In <algorithm>, it finds: template<typename In, typename Out>

```
Out copy(In,In,Out);
```

Obviously, this general template is a perfect match for copy(x,y,false). On the other hand, the copy() in User can be called only with a bool-to-int conversion. For this example, as for equivalent examples, the compiler's resolution is a surprise to most programmers and a source of very obscure bugs.

Using ADL to find fully general templates is arguably a language design error. After all, std::copy() requires a pair of iterators (not just two arguments of the same type, such as the two Indexes). The standard says so, but the code does not. Many such problems can be solved by the use of concepts (§24.3, §24.3.2). For example, had the compiler known that std::copy() required two iterators, a nonobscure error would have been the result.

# Section 26.3.6

# Overaggressive ADL 755

```
template<typename In, typename Out>
```

```
Out copy(In p1, In p2, Out q)
```
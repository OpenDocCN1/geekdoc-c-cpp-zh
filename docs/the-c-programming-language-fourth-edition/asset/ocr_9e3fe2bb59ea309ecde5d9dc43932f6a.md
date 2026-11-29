```
return accumulate(v.begin(),v.end(),0.0);
}
```

Given that, I can use the simple non-templated declaration of accum() in my code: double accum(const vector<double>& v);

The dependence on std::accumulate has disappeared into a .cpp file that is not seen by the rest of my code. Also, I suffer the compilation-time overhead of a #include<numeric> only in that .cpp file.

# 698 Templates

# Chapter 23

Note that I took the opportunity to simplify the interface to accum() compared to std::accumulate(). The generality that is a key attribute of good template libraries can be seen as a source of complexity in a particular application.

I suspect that I would not use this technique for standard-library templates. Those are stable over years and known to the implementations. In particular, I did not bother to try to encapsulate vector<double>. However, for more complex, esoteric, or frequently changing template libraries, such encapsulation can be useful.

# 23.8 Advice

+   [1]
+   Use templates to express algorithms that apply to many argument types; §23.1.

+   [2]
+   Use templates to express containers; §23.2.

+   [3] Note that template<class T> and template<typename T> are synonymous; §23.2.
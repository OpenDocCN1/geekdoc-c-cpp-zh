```
```cpp
template<typename Iter>
typename Iter::value_type mean(Iter first, Iter last);    // #1

template<typename T>
T mean(T*,T*);    // #2
```
```

```
```cpp
void f(vector<int>& v, int* p, int n)
{
    auto x = mean(v.begin(),v.end());    // OK: call #1
    auto y = mean(p,p+n);                // OK: call #2
}
```
```

This works: both initializations succeed. But why didn't we get an error when trying to match mean(p,p+n) with the first template definition? The arguments match perfectly, but by substituting in the actual template argument (int*), we get the function declaration:

```
```cpp
int*::value_type mean(int*,int*);    // int* does not have a member called value_type
```
```

That is garbage, of course: a pointer does not have a member value_type. Fortunately, considering this possible declaration is not by itself an error. There is a language rule (§iso.14.8.2) that says that such a substitution failure is not an error. It simply causes the template to be ignored; that is, the template does not contribute a specialization to the overload set. That done, mean(p,p+n) matches declaration #2, which is called.

Without the “substitution error is not a failure” rule, we would get compile-time errors even when error-free alternatives (such as #2) are available. More, this rule gives us a general tool for selecting among templates. Techniques based on this rule are described in §28.4. In particular, the standard library provides enable_if to simplify conditional definition of templates (§35.4.2).

The rule is known under the unpronounceable acronym SFINAE (Substitution Failure Is Not An Error). SFINAE is often used as a verb with the “F” pronounced as a “v”: “I SFINAEed away that constructor.” That sounds quite impressive, but I tend to avoid this jargon. “The constructor was eliminated by a substitution failure” is clearer for most people and does less violence to the English language.

So, if – in the process of generating a candidate function to resolve a function call – the compiler finds itself generating a template specialization that would be nonsensical, that candidate is not entered into the overload set. A template specialization is considered nonsensical if it would lead to a type error. In this, we consider only a declaration; template function definitions and the definition of class members are not considered (or generated) unless they are actually used. For example:

```
```cpp
template<typename Iter>
Iter mean(Iter first, Iter last)    // #1
{
    typename Iter::value_type = *first;
    // ...
}

template<typename T>
T* mean(T*,T*);    // #2
```
```
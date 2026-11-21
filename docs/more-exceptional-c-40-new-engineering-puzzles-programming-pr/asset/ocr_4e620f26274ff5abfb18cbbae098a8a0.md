Doesn't that seem redundant? It is, but only a little. After all, it's still the specialization of X_base that's responsible for determining what the appropriate type should be, and that type can change for different specializations.

The standard library contains base classes like this, namely "bags-o-typedefs" which are intended to be used in just this way. Hopefully, this Item will help avert some of the questions about why derived classes re-typedef those typedefs, seemingly redundantly, and show that this effect is not really a language design glitch as much as it's just another facet of the age-old question: "What's in a name?"

# Postscript

As a bonus, here's a little typename-related code joke:

```
#include <iostream>

class Rose {};

class A { public: typedef Rose rose; };

template<typename T>
class B : public T { public: typedef typename T::rose foo; };

template<typename T>
void smell( T ) { std::cout << "awful"; }

void smell( Rose ) { std::cout << "sweet"; }

int main()
{
    smell( A::rose() );
    smell( B<A>::foo() ); // :-)
}
```

# Item 6: Containers, Pointers, and Containers That Aren't
Difficulty: 5

Oil and water just don't mix. Do pointers and standard containers mix any better?

+   1. Consider the following code:

```
vector<char> v;
```
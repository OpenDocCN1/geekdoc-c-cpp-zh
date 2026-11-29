```
{
Matrix tmp {m};
// make a copy
swap(tmp, *this); // swap tmp's representation with *this's return *this;
}
```

The swap() will be done only if the copy was successful. Obviously, this operator=() works only if the implementation swap() does not use assignment (std::swap() does not); see §17.5.2.

Usually a copy constructor must copy every non-static member (§17.4.1). If a copy constructor cannot copy an element (e.g., because it needs to acquire an unavailable resource to do so), it can throw an exception.

Note that I did not protect Matrix's copy assignment against self-assignment, m=m. The reason I did not test is that self-assignment of the members is already safe: both my implementations of Matrix's copy assignment will work correctly and reasonably efficiently for m=m. Also, self-assignment is rare, so test for self-assignment in a copy assignment only if you are sure that you need to.

# Section 17.5.1.1

# Beware of Default Constructors

# 17.5.1.1 Beware of Default Constructors

When writing a copy operation, be sure to copy every base and member. Consider: class X {

```
string s;
string s2;
```
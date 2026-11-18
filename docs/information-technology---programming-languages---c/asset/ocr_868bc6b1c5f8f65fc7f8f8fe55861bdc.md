```
LR operator*(L, R);
LR operator/(L, R);
LR operator+(L, R);
LR operator-(L, R);
bool operator<(L, R);
bool operator>(L, R);
bool operator<=(L, R);
bool operator>=(L, R);
bool operator==(L, R);
bool operator!=(L, R);
```

where LR is the result of the usual arithmetic conversions between types L and R.

13 For every cv-qualified or cv-unqualified object type T there exist candidate operator functions of the form

```
T* operator*(T*, std::ptrdiff_t);
T& operator[](T*, std::ptrdiff_t);
T* operator*(T*, std::ptrdiff_t);
T* operator*(std::ptrdiff_t, T*);
T& operator[](std::ptrdiff_t, T*);
```

14 For every T, where T is a pointer to object type, there exist candidate operator functions of the form

```
std::ptrdiff_t operator-(T, T);
```

15 For every T, where T is an enumeration type, a pointer type, or std::nullptr_t, there exist candidate operator functions of the form

```
bool operator<(T, T);
bool operator>(T, T);
bool operator<=(T, T);
bool operator>=(T, T);
bool operator==(T, T);
bool operator!=(T, T);
```

16 For every pointer to member type T there exist candidate operator functions of the form

```
bool operator==(T, T);
bool operator!=(T, T);
```

17 For every pair of promoted integral types L and R, there exist candidate operator functions of the form

```
LR operator&(L, R);
LR operator|(L, R);
LR operator^(L, R);
LR operator<<(L, R);
LR operator>>(L, R);
```

where LR is the result of the usual arithmetic conversions between types L and R.

18 For every triple (L, VQ, R), where L is an arithmetic type, VQ is either volatile or empty, and R is a promoted arithmetic type, there exist candidate operator functions of the form

```
VQ L & operator<(VQ L &, R);
VQ L & operator*=(VQ L &, R);
VQ L & operator/=(VQ L &, R);
VQ L & operator+=(VQ L &, R);
VQ L & operator-=(VQ L &, R);
VQ L & operator&=(VQ L &, R);
```

§ 13.6
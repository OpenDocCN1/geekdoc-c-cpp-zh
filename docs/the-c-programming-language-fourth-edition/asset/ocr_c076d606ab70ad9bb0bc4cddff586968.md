```
// destroy [b:e)
ptg10564057
b->~T();
}
```

# 13.6.4.3 push_back()

From an exception-safety point of view, push_back() is similar to assignment in that we must take care that the vector remains unchanged if we fail to add a new element: template< class T, class A>

```
void vector<T,A>::push_back(const T& x)
{
if (capacity()==size())
// no more free space; relocate:
reserve(sz?2*sz:8); // grow or star t with 8
vb.alloc.construct(&vb.elem[size()],val); // add val at end
++vb.space; // increment size
}
```

Naturally, the copy constructor used to initialize *space might throw an exception. If that happens,

the value of the vector remains unchanged, with space left unincremented. However, reserve() may already have reallocated the
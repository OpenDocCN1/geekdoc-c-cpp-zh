```
};
ptg10564057
```

Note that jd.state could not be initialized by the string "NJ" . Strings are terminated by a zero character, "\0' , so "NJ" has three characters – one more than will fit into jd.state. I deliberately use rather low-level types for the members to illustrate how that can be done and what kinds of problems it can cause.

Structures are often accessed through pointers using the -> (struct pointer dereference) operator.

For example:

```
void print_addr(Address* p)
{
cout << p->name << '\n'
<< p->number << ' ' << p->street << '\n'
<< p->town << '\n'
<< p->state[0] << p->state[1] << ' ' << p->zip << '\n';
}
```

When p is a pointer, p->m is equivalent to (*p).m.

# Section 8.2

# Structures

203

Alternatively, a struct can be passed by reference and accessed using the . (struct member access) operator:
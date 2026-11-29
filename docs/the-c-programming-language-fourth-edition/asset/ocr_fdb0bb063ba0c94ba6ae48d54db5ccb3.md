```
// the int is uninitialized
```

This can be confusing. To be sure to get default initialization, use {}. For example: auto pc = new complex<double>{}; // the complex is initialized to {0,0}

```
ptg10564057
```

```
auto pi = new int{};
```

```
// the int is initialized to 0
```

A code generator could use the Enodes created by expr() and delete them:

```
void generate(Enode* n)
{
	switch (n->oper) {
	case Kind::plus:
	// use n
	delete n; // delete an Enode from the free store
	}
}
```

An object created by new exists until it is explicitly destroyed by delete. Then, the space it occupied can be reused by new. A C++ implementation does not guarantee the presence of a “garbage collector” that looks out for unreferenced objects and makes them available to new for reuse. Consequently, I will assume that objects created by new are manually freed using delete.

# Section 11.2

# Free Store
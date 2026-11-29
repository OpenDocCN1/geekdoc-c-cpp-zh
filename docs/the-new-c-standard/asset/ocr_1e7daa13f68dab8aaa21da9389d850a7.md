```
{
 int i;
 for(i=1; i < p->n; i++)
   p->v[i] += q->v[i-1];
}
```

What behavior does this C clause give to the calls WG14_N866_C(&x, &y) and WG14_N866_C(&x, &x) (when x. n==1)?

+   1. B is the block formed by the body of the definition of WG14_N866_C,
+   2. Let L be the lvalue p->v[i] and X the object which it designates,
+   3. &(p->v[i]) (equivalent to (p->v)+i) is based on the restricted pointer p->v,
+   4. a modification of X is considered also to modify the object designated by p->v (current C sentence),
+   5. recursively, &(p->v) is based on the restricted pointer p,
+   6. when the arguments passed are (&x, &y) p and q refer to different objects, and no other pointer is based on p,
+   7. when the arguments are (&x, &x) the same object is also accessed through the lvalue q->v, but &(q->v) is not based on p and therefore behavior is undefined.

A translator is thus able to unconditionally optimize the body of the function WG14_N866_C (either the restrict semantics does hold, or the undefined behavior can be that it does :-).

In the following function definition, even if #a and #b happen to refer to the same object, the members a->p and b->q will be distinct restricted pointers. A translator can infer that *(a->p) and *(b->q) are distinct objects, and so there is no potential aliasing to inhibit optimization of the body of f.

```
typedef struct {
 int * restrict p;
 int * restrict q;
} T;

int WG14_N866_E(T * restrict a, T * restrict b)
{
 (*a->p) += 1;
 return (*b->q);
}
```

During an execution of WG14_N866_E the only object that is actually modified is (*a)->p. Now &((*a)->p) is a->p, a restricted pointer, so a->p is also considered to be modified. Recursively, &((a->p) is based on a, another restricted pointer. Because no other lvalues are used to access either (*a)->p or a->p, all the requirements of the specification are met (and they do not involve b).

1512 If P is assigned the value of a pointer expression E that is based on another restricted pointer object P2, associated with block B2, then either the execution of B2 shall begin before the execution of B, or the execution of B shall end prior to the assignment.

# Commentary

This requirement allows restricted pointers to be passed as arguments to function calls, and a restricted pointer within a nested scope to be assigned the value of a restricted pointer from an outer scope. If the value of a restricted pointer is assigned to another restricted pointer, e.g. P_nest, in a nested scope, the requirement applies only within the scope of P_nest and only to objects modified within that scope that are referenced through expressions based on P_nest at least once.

The case where execution of B2 ends prior to the assignment covers the situation where a value, based on the restricted pointer object P2, returned from a function call is assigned to P.
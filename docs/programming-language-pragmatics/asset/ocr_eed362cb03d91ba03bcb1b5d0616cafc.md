```
class foo {
int a;
double b;
char c;
public:
virtual void k( ...
virtual int l( ...
virtual void m( ...
virtual double n( ...
...
} F;
```

![](bbox=[0.36, 0.11, 0.76, 0.26])

Figure 10.3 Implementation of virtual methods. The representation of object F begins with the address of the vtable for class foo. (All objects of this class will point to the same vtable.) The vtable itself consists of an array of addresses, one for the code of each virtual method of the class. The remainder of F consists of the representations of its fields.

```
class bar : public foo {
int w;
public:
void m() override;
virtual double s( ...
virtual char *t( ...
...
} B;
```

![](bbox=[0.36, 0.38, 0.76, 0.51])

Figure 10.4 Implementation of single inheritance. As in Figure 10.3, the representation of object B begins with the address of its class's vtable. The first four entries in the table represent the same members as they do for foo, except that one—m—has been overridden and now contain the address of the code for a different subroutine. Additional fields of bar follow the ones inherited from foo in the representation of B; additional virtual methods follow the ones inherited from foo in the vtable of class bar.

```
r1 := f        --- vtable address
r2 := *r1
r2 := r2 + (3 - 1) × 4        --- assuming 4 = sizeof (address)
call *r2
```

On a typical modern machine this calling sequence is two instructions (both of which access memory) longer than a call to a statically identified method. The extra overhead can be avoided whenever the compiler can deduce the type of the relevant object at compile time. The deduction is trivial for calls to methods of object-valued variables (as opposed to references and pointers).

**EXAMPLE 10.46** Implementation of single inheritance

If bar is derived from foo, we placed its additional fields at the end of the “record” that represents it. We create a vtable for bar by copying the vtable for foo, replacing the entries of any virtual methods overridden by bar, and appending entries for any virtual methods introduced in bar (see Figure 10.4). If we have an object of class bar we can safely assign its address into a variable of type foo*.
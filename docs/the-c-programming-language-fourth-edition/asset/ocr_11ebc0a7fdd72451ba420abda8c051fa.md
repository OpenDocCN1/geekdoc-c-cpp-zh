What happens when new can find no store to allocate? By default, the allocator throws a standard-library bad_alloc exception (for an alternative, see §11.2.4.1). For example: void f()

```
{
vector<char*> v;
try {
for (;;) {
char * p = new char[10000]; // acquire some memory
v.push_back(p); // make sure the new memor y is referenced
p[0] = 'x';
// use the new memor y
}
}
catch(bad_alloc) {
cerr << "Memory exhausted!\n";
}
}
```

However much memory we have available, this will eventually invoke the bad_alloc handler. Please be careful: the new operator is not guaranteed to throw when you run out of physical main memory.
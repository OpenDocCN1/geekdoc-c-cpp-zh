ptg10564057

```
}
```

```
}
```

Assuming that the initialization of c and b is done statically (before any thread starts), there are three possible executions:

```
c = 1;
b = 1;
c = 1;
x = b;
y = c;
b = 1;
b = 1;
c = 1;
x = b;
y = c;
x = b;
y = c;
```

The results are 01, 10, and 11, respectively. The only result we cannot get is 00. Obviously, to get a predictable result, you need some form of synchronization of the access to the shared variables.

The sequential consistent order is just about all a programmer can effectively reason about, but on some machine architectures it imposes
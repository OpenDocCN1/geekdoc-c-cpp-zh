How is it possible to find the nonlocal reference to the x of q from inside p? One idea would be to follow the control link to the activation record of r, but this would find the x local to r.12 This would achieve dynamic scope rather than lexical scope. To achieve lexical scope, a procedure such as p must maintain a link to its lexical or defining environment. This link is called the access link, since it provides access to nonlocal variables. (Sometimes the access link is called the static link, since it is designed to implement lexical, or static, scope.) Since s is defined inside q, the access link of p is the ep that exists when p is defined, so the access link of p points to the activation of q. Now each activation record needs a new field, the access link field, and the complete picture of the environment for our example is as shown in Figure 10.14.

![](bbox=[0.3, 0.28, 0.7, 0.61])

Figure 10.14 The runtime environment with activations of p, r, and q with access links

When blocks are deeply nested, it may be necessary to follow more than one access link to find a nonlocal reference. For example, in the Ada code

```
procedure ex is
x: ... ;
procedure p is
...
procedure q is
begin
... x ... ;
```

12This would actually require that the full symbol table be maintained during execution, rather than replacing names by fixed offsets, since the offset (or even the existence) of a name in an arbitrary caller cannot be predicted to be at any fixed offset.
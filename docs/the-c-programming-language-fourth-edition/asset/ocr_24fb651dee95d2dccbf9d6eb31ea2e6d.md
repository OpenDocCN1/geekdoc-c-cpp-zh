```
const ipr::Named_map& generating_map() const override { return
    *util::check(pat); }

const ipr::Linkage& lang_linkage() const override;

const ipr::Region& home_region() const override;

};
```

Finally, we can define the leaf class impl::Var:

```
struct Var : impl::Decl<ipr::Var> {

const ipr::Expr* init;

ptg10564057

const ipr::Region* lexreg;

Var();

bool has_initializer() const override;

const ipr::Expr& initializer() const override;

const ipr::Region& lexical_region() const override;

};
```

Note that Var is not a template; it is a user-level abstraction in our application. The implementation of Var is an example of generic programming, but its use is classical object-oriented programming.

The combination of inheritance and parameterization is powerful. This expressive power can lead to confusion for beginners and occasionally even for experienced programmers when faced with a new application area. However, the benefits of the combination are concrete: type safety, performance, and minimal source code size. The extensibility offered by class hierarchies and virtual functions is not compromised.
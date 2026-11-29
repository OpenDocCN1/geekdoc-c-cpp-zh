```
// ...
}
```

Ideally, a namespace should

+   [1]

express a logically coherent set of features,

+   [2]

not give users access to unrelated features, and

+   [3]

not impose a significant notational burden on users.

Together with the #include mechanism (§15.2.2), the composition techniques presented here and in the following subsections provide strong support for this.

# 14.4.4 Composition and Selection

Combining composition (by using-directives) with selection (by using-declarations) yields the flexibility needed for most real-world examples. With these mechanisms, we can provide access to a variety of facilities in such a way that we resolve name clashes and ambiguities arising from their composition. For example:

```
namespace His_lib {
```

```
class String { /* ... */ };
```
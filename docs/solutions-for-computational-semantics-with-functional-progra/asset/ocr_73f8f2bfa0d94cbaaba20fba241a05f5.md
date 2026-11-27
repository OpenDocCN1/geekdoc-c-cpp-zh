9.15

9.16

# Solutions to Exercises from Chapter 10

```
module Sol1HRAS where
import HRAS
```

+   10.1
+   10.2
+   10.3
+   10.4
+   10.5

# Solutions to Exercises from Chapter 11

```
module Sol1CPSS where
import CPSS
```

# 11.1

Both are of type ((e -> t) -> t) -> t.

```
[[__ helped Dorothy]] = λQ ⇒ (Q (Help d))
[[Alice helped__]] = λQ ⇒ (Q (λx ⇒ ((Help x) a)))
```
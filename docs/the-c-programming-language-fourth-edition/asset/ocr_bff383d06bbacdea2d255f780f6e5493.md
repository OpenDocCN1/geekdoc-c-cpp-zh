```
enum { arrow_up=1, arrow_down, arrow_sideways };
```

We use that when all we need is a set of integer constants, rather than a type to use for variables.

# 8.5 Advice

+   [1] When compactness of data is important, lay out structure data members with larger members before smaller ones; §8.2.1.

+   [2] Use bit-fields to represent hardware-imposed data layouts; §8.2.7.

+   [3] Don’t naively try to optimize memory consumption by packing several values into a single byte; §8.2.7.

+   [4] Use unions to sav e space (represent alternatives) and never for type conversion; §8.3.

+   [5] Use enumerations to represent sets of named constants; §8.4.

+   [6] Prefer class enums over “plain” enums to minimize surprises; §8.4.

+   [7] Define operations on enumerations for safe and simple use; §8.4.1.

```
ptg10564057
```
```
return os << '}';
}
```

Here, **Matrix_type** is a concept (§24.3). **Enable_if** is an alias for **enable_if**'s type (§28.4), so this **operator<<()** returns an **ostream&**.

Given that, **cout<<m** prints: **{{0,1,2,3},{10,11,12,13},{20,21,22,23}}**.

830

# A Matrix Design

# Chapter 29

# 29.1.2 Matrix Requirements

Before proceeding with an implementation, consider what properties we might like to have:

+   * N dimensions, where **N** is a parameter that can vary from **0** to many, without specialized code for every dimension.

+   * N-dimensional storage is useful in general, so the element type can be anything we can store (like a **vector** element).

+   * The mathematical operations should apply to any type that can reasonably be described as a number, including a **Matrix**.

+   * Fortran-style subscripting using one index per dimension, for example, **m(1,2,3)** for a 3-D
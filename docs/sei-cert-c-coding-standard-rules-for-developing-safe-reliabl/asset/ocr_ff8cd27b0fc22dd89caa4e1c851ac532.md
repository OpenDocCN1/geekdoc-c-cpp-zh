```
struct flex_array_struct {
    size_t num;
    int data[];
};

void print_array(struct flex_array_struct *struct_p) {
    puts("Array is: ");
    for (size_t i = 0; i < struct_p->num; ++i) {
        printf("%d ", struct_p->data[i]);
    }
    putchar('\n');
}

void func(void) {
    struct flex_array_struct *struct_p;
    size_t array_size = 4;

    /* Space is allocated for the struct and initialized... */
    print_array(struct_p);
}
```

# 9.3.7 Risk Assessment

Failure to use structures with flexible array members correctly can result in undefined behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| MEM33-C | Low | Unlikely | Low | P3 | L3 |

# 9.3.8 Related Guidelines

| CERT C Secure Coding Standard | DCL38-C. Use the correct syntax when declaring a flexible array member |

# 9.3.9 Bibliography

| [ISO/IEC 9899:2011] | Subclause 6.7.2.1, “Structure and Union Specifiers” |
|---|---|
| [JTC1/SC22/WG14 N791] | Solving the Struct Hack Problem |
# Reading Type Encodings

```
typedef struct _s
{
    int i;
    float f;
    NSArray *a;
    char *str;
    unsigned short shorts[5];
}
int main(void)
{
    const char *encoding = @encode(s);
    printf("Encoding: %s\n", encoding);
    return 0;
}
```

*From: type.m*

Much of Objective-C depends on run-time introspection. Objective-C objects can be introspected by sending the messages, but this is not the case for C types. To help with this, Objective-C defines a way of encoding C types as strings. Each of the primitive types is encoded as a single character. For example, **int** encodes as "i", whereas **unsigned long long** encodes as "Q". The convention of uppercase letters representing the unsigned version and lowercase letters representing the signed version is applied across all of the integers.

These type encodings can include arbitrarily complex C types, as you can see from the output of the type.m example.
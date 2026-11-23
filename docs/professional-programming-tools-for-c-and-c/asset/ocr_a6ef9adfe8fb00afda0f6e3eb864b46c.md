# UBSan - Undefined Behaviour Sanitizer

UBSan is Clang's sanitiser for undefined behaviour. It's a potential weak point in your code if your program works, but relies on the way the compiler **currently** implements behaviour that is **undefined** by the language.

An example of undefined behaviour that has broken older code on newer compilers is **bit shifting** of values in variables. If the shifted bit goes off either end of the variable, what happens? If a negative number is bit-shifted, what happens?

```
int main() {
    int b = -1;
    b = b << 1; // shift of negative value
    printf("b = %d\n", b);

    int c = 1 << 32; // shift count >= width of type
    printf("c = %d\n", c);
    return 0;
}
```

UBSan performs extra compile-time checks, but can also use a UBSan library to provide additional checks at run time.

```
clang -fsanitize=undefined main.c
./my_program
```

The compiler sometimes produces a warning for things that are undefined behaviour, but it doesn't catch both of our examples. The run-time UBSan does report both issues.
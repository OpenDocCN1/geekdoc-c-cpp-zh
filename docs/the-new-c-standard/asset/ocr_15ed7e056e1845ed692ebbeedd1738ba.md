```
```c
12        */
13    v = &g;
14  }
15
```
```

the assignment to v is likely to be diagnosed as an incompatible assignment, rather than a misplaced } token. Many violations do have a localized cause. Looking for a nonlocalized cause requires a lot more effort on the part of vendors' implementations and is only likely to improve the relevance of diagnostics in a few cases. Most implementations generate diagnostic messages that specify what the violation is, not what needs to be done to correct it. In:

```
```c
1    struct {
2        int mem;
3    } s;
4    int glob;
5
6    void f(void)
7    {
8        int loc;
9
10       loc = s + mem;
11   }
```
```

the implementation diagnostic is likely to point out that the binary plus operator cannot be applied to an operand having a structure type. One of the skills learned by developers is interpreting what different translators' diagnostic messages mean.

# **Example**

```
```c
1    #define COMPARE(x, y) ((y) < (x))
2
3    struct {
4        int mem;
5    } s;
6    int glob;
7
8    void f(void)
9    {
10       int loc;
11
12       /*
13        * Where should an implementation point, on the following line,
14        * as an indication of where the violations occurred?
15        */
16       loc = COMPARE(glob, s);
17   }
```
```

160 Of course, an implementation is free to produce any number of diagnostics as long as a valid program is still correctly translated.

# **Commentary**

A valid program, as in a strictly conforming program.

# **C++**

The C++ Standard does not explicitly give this permission. However, producing diagnostic messages that the C++ Standard does not require to be generated might be regarded as an extension, and these are explicitly permitted (1.4p8).
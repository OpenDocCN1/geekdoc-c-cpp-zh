
## Assessing Quality of Vectorized Code (Continued)

```
1    .file "inner_product_1.cpp"
2    .text
3    .globl _Z9innerprodPfS_i
4    .type _Z9innerprodPfS_i, @function
5    _Z9innerprodPfS_i:
6    .LFB0:
7    .cfi_startproc
8    #APP
9    # 3 "inner_product_1.cpp" 1
10    # loop start
11    # 0 "" 2
12    #NO_APP
13    xorl %eax, %eax
14    vxorps %xmm0, %xmm0, %xmm0
15    .L3:
16    cmpl %eax, %edx
17    jle .L2
18    vmovss (%rdi,%rax,4), %xmm1
19    vfmadd231ss (%rsi,%rax,4), %xmm1, %xmm0
20    incq %rax
21    jmp .L3
22    .L2:
23    #APP
24    # 5 "inner_product_1.cpp" 1
25    # loop end
26    # 0 "" 2
27    #NO_APP
28    ret
29    .cfi_endproc
```

- in order to allow compiler to perform auto-vectorization more effectively, can provide hints to compiler
- place annotations in code to provide compiler with additional information to guide vectorization
- annotations typically provide information that compiler could not reasonably deduce on its own but is important in making decisions regarding vectorization
- approach is relatively easy to use since compiler still does most of work
- must be careful to provide correct information to compiler, however; otherwise, compiler may generate incorrect code

## Obstacles to Vectorization

- numerous obstacles to vectorization:
  - data dependencies
  - control-flow dependencies
  - aliasing
  - noncontiguous memory accesses
  - misaligned data

- by eliminating such obstacles, compiler can perform auto-vectorization more effectively

### Data Dependencies and Vectorization

- vectorization changes order of computation compared to sequential case
- changing order of computation may yield different result
- cannot replace sequential loop with vectorized version if this would change result of computation
- need to consider independence of unrolled loop operations, which depends on vectorization factor
- three types of data dependencies:
  1. flow dependency (read after write)
  2. output dependency (write after write)
  3. antidependency (write after read)
- flow and output dependencies are of most concern for vectorization

### Flow Dependencies

- flow dependency (also called read-after-write dependency) is type of data dependency that occurs when variable is written in one iteration of loop and read in subsequent iteration
- dependency distance is difference in iteration number in which read and write of variable occur
- example of flow dependency with dependency distance of 1:
  `for (int i = 1; i < n; ++i)`
  `{a[i] = a[i - 1] + 1;}`
- if dependency distance less than vectorization factor, vectorized loop cannot be guaranteed to yield same result as sequential version

### Flow Dependence Example

consider vectorization of following loop with vectorization factor of 4:
```cpp
for (int i = 1; i < n; ++i)
{a[i] = a[i - 1] + b[i];}
```

loop exhibits flow dependence (i.e., read after write) on a[i-1]
(dependence distance 1)

loop in partially unrolled form (assuming number of iterations multiple of 4):
```cpp
for (int i = 1; i < n; i += 4) {
 a[i + 0] = a[i - 1] + b[i + 0];
 a[i + 1] = a[i + 0] + b[i + 1];
 a[i + 2] = a[i + 1] + b[i + 2];
 a[i + 3] = a[i + 2] + b[i + 3];
}
```

loop in vectorized form (assuming number of iterations multiple of 4):
```cpp
for (int i = 1; i < n; i += 4)
{a[i : i + 3] = a[i - 1 : i + 2] + b[i : i + 3];}
```

vectorized loop will not always produce same results as sequential loop
(due to flow dependence with dependence distance 1)

therefore, with vectorization factor of 4, loop not legal to vectorize

suppose that:
```cpp
constexpr int n = 5;
int a_data[n] = {-1, -2, -3, -4, -5};
int b_data[n] = {0, 1, 2, 3, 4};
int* a = a_data;
int* b = b_data;
```

sequential loop:
```cpp
for (int i = 1; i < n; ++i) {
    a[i] = a[i - 1] + b[i]
}
```

computation for loop iteration:

| i | a[i - 1] | b[i] | a[i] |
|---|---|---|---|
| 1 | -1 | 1 | 0 |
| 2 | 0 | 2 | 2 |
| 3 | 2 | 3 | 5 |
| 4 | 5 | 4 | 9 |

upon loop termination, array pointed to by a contains:
{-1, 0, 2, 5, 9}

again, suppose that:

```cpp
constexpr int n = 5;
int a_data[n] = {-1, -2, -3, -4, -5};
int b_data[n] = {0, 1, 2, 3, 4};
int* a = a_data;
int* b = b_data;
```

vectorized loop:

```cpp
for (int i = 1; i < n; i += 4) {
  a[i : i + 3] = a[i - 1 : i + 2] + b[i : i + 3];
}
```

computation for loop iteration:

| i | a[i - 1 : i + 2] | b[i : i + 3] | a[i : i + 3] |
|---|---|---|---|
| 1 | {-1, -2, -3, -4} | {1, 2, 3, 4} | {0, 0, 0, 0} |

upon loop termination, array pointed to by a contains:
{-1, 0, 0, 0, 0}

consider vectorizing following loop using vectorization factor of 4:
```
for (int i = 5; i < n; ++i)
{a[i] = a[i - 5] + b[i];}
```

loop exhibits flow dependence (i.e., read after write) on a[i-5] (dependence distance 5)

loop in partially unrolled form (assuming number of iterations multiple of 4):
```
for (int i = 5; i < n; i += 4) {
    a[i + 0] = a[i - 5] + b[i + 0];
    a[i + 1] = a[i - 4] + b[i + 1];
    a[i + 2] = a[i - 3] + b[i + 2];
    a[i + 3] = a[i - 2] + b[i + 3];
}
```

loop in vectorized form (assuming number of iterations multiple of 4):
```
for (int i = 5; i < n; i += 4)
{a[i : i + 3] = a[i - 5 : i - 2] + b[i : i + 3];}
```

vectorized loop will always yield same result as sequential loop since no flow dependence occurs within single iteration of vectorized loop

with vectorization factor of 4, loop legal to vectorize

### Output Dependencies

- output dependency (also called write-after-write dependency) is type of data dependency that occurs when same variable is written in more than one iteration

- example of output dependency:

```
for (int i = 0; i < n; ++i)
{a[i % 2] = b[i] + c[i];}
```

- generally unsafe to perform vectorization of loops with output dependencies

### Control-Flow Dependencies and Vectorization

- control-flow dependencies can lead to different operations for elements in vector

- consider loop in following function:

```cpp
void func(float* a, float* b, int n) {
for (int i = 0; i < n; ++i) {
a[i] = (a[i] > 1.0) ? a[i] / b[i] : a[i];
}
}
```

- code has control-flow dependence on a[i] (code behavior depends on condition a[i] > 1.0)

- good compiler might be able to vectorize above function

- when control-flow dependencies become more complex, however, vectorization extremely difficult or impossible to perform

- therefore, control-flow dependencies are best avoided

- when same memory location can be accessed through different names, aliasing said to occur

- example of aliasing:
  - code:

```
float v[64];
float* p = &v[0];
float* q = &v[1];
// p and q can be used to access same memory
// e.g., p[1] and q[0] refer to same object
```

  - memory layout:

| v[0] | v[1] | v[2] | v[3] | ... | v[63] |
|---|---|---|---|---|---|
| p | q | | | | |

- aliasing often limits ability of compiler to perform optimization

- in effect, aliasing can introduce new data dependencies that would not otherwise exist

- failing to take aliasing into account could lead to illegal optimizations (i.e., optimizations that change code behavior)

- consider code:

```
void func(int* a, int* b, int* c) {
    *a = 42;
    *b = 0;
    *c = *a;
}
```

- at first glance, might seem that code can be optimized to yield:

```
void func(int* a, int* b, int* c) {
    *a = 42;
    *b = 0;
    *c = 42;
}
```

- above optimized code is incorrect, since a might equal b, in which case *c should be assigned 0, not 42

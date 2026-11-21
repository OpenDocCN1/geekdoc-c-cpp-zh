# # Uniform Structure Initialization

```
```cpp
struct OuterStructA
{
    int field1;
    struct InnerStruct1
    {
        int field1;
        int field2;
    } field2;
    struct InnerStruct2
    {
        int field;
    } field3;
} myStructA {1, {2, 3}, {4}};
```
```

```
```cpp
struct OuterStructB
{
    int field1{1};
    struct InnerStruct1
    {
        int field1{2};
        int field2{3};
    } field2;
    struct InnerStruct2
    {
        int field{4};
    } field3;
} myStructB;
```
```

It is possible to uniformly initialize the structure outside or provide default field initializers in the structure definition.

The code example:

```
```cpp
struct OuterStructA
{
    int field1;
    struct InnerStruct1
    {
        int field1;
        int field2;
    } field2;
    struct InnerStruct2
    {
        int field;
    } field3;
} myStructA {1, {2, 3}, {4}};
```
```

```
```cpp
struct OuterStructB
{
    int field1{1};
    struct InnerStruct1
    {
        int field1{2};
        int field2{3};
    } field2;
    struct InnerStruct2
    {
        int field{4};
    } field3;
} myStructB;
```
```
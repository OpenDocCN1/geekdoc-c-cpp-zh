# # Access Level

```
```swift
struct MyStruct
{
    // public:
    int field1;

    private:
    int field2;
} myStruct;

myStruct.field1 = 1;
myStruct.field2 = 2;
```
```

Fields with the `private` access specified cannot be referenced from the outside.

The code example:

```
```swift
struct MyStruct
{
    // public:
    int field1;

    private:
    int field2;
} myStruct;

myStruct.field1 = 1;
myStruct.field2 = 2;
```
```
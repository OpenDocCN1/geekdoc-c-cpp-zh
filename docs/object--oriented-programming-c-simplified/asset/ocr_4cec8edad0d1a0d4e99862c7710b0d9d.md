EXPLANATION : For string constant we have use char pointer variable. Rest is self explanatory.

# ### 3. Use of enum to Declare Constant

We understand the use of enum with the help of an example :

```
```cpp
enum my_cons
{
    MIN;
    MID;
    MAX;
};
```
```

The above declaration creates new data type my_cons with the help of enum keyword. The declaration statements within { } creates three int type constants, MIN, MID and MAX which are known as enumeration constants. By default the value of MIN is 0, MID is 1 and MAX is 2. As they are constant they cannot be changed inside the program. They can only be of type int and char. No other type is allowed. Take one more example.

```
```cpp
enum colors
{
    RED;
    GREEN= 25;
    BLUE;
};
```
```

In this example value of RED will be 0, GREEN will have 25 and BLUE will have value 26. The keyword enum is used to create enumeration constants, also known as symbolic constants. After the creation of enumeration constants enumeration type variable can be created for example :

```
```cpp
enum colors col1, col2;
```
```

These enumeration variable col1 and col2 can be assigned enumeration constants created earlier like :

```
```cpp
col1 = RED; col 2 = BLUE;
```
```

Although the variables col 1 and col 2 can be assigned any integer value but usually they are assigned enumeration constants. That is the following is also valid col 1=34; col2= 45;

We give some programming examples.
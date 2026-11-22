| Reference in verify_location | Type of Reference | Value of Reference |
| :--- | :--- | :--- |
| locp | location_t * | address of the structure that main refers to as resort |
| | | the structure that main refers to as resort |
| | | "Costa Rica" |
| | | address of the colored component of the structure that main refers to as resort |
| | | 84 |

# 10.3 Functions Whose Result Values Are Structured

In our study so far, we have seen many situations in which user-defined structured data types are treated just like C's own simple types, yet we have seen only one situation in which structures are handled differently, namely, in equality comparisons. In Chapters 7 and 8, we saw that C's processing of the array data structure differs significantly from its handling of simple data types. One of the many differences is the fact that the values of an entire array cannot be returned as a function result. Rather, functions computing array results typically require the calling module to provide an array output argument in which to store the result and then return this array's address as the function value.

Since arrays and structure types are both data structures, one might expect that C would handle them in a similar fashion. In fact, learning C is greatly assisted by doing away with this exception, because C's approach to processing structure types closely resembles its facilities for working with simple data types, but is very different from its handling of arrays.

A function that computes a structured result can be modeled on a function computing a simple result. A local variable of the structure type can be allocated, filled with the desired data, and returned as the function result. The function does not return the address of the structure as it would with an array result; rather it returns the values of all components.

EXAMPLE 10.4 In Fig. 10.6, we see a function that obtains from the input device values for all components of a planet_t structure and returns the structure as the function result. Like function getchar, our function get_planet requires no arguments. If we assume entry of correct data, the statement

```
current_planet = get_planet();
```
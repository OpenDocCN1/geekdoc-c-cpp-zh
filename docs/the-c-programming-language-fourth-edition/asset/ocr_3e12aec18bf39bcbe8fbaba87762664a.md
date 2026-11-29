Temporary Buffers; raw_storage_iterator

+   •

Advice

# 34.1 Introduction

The STL (Chapter 31, Chapter 32, Chapter 33) is the most highly structured and general part standard-library facilities for the management and manipulation of data. This chapter presents facilities that are more specialized or deal with raw memory (as opposed to typed objects).

# 34.2 “Almost

# Containers”

The standard library provides several containers that don’t fit perfectly into the STL framework (§31.4, §32.2, §33.1). Examples are built-in arrays, array, and string. I sometimes refer to those as

974 Memory and

Resources

Chapter 34

“almost containers” (§31.4), but that is not quite fair: they hold elements, so they are containers, but each has restrictions or added facilities that make them awkward in the context of the STL.

Describing them separately also simplifies the description of the STL.

> “ Almost Containers”

```
T[N]
```

Built-in array: a fixed-size continuously allocated sequence of N
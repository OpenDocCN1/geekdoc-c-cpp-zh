```
} else if (is_directory(p)) {
    std::cout << spacer << "Dir: " << p << endl;
    for (auto& entry : directory_iterator(p)) {
        processPath(entry, level + 1);
    }
}
```

# SUMMARY

This chapter gave an overview of additional functionality provided by the C++ standard that did not fit naturally in other chapters. You learned how to use the ratio template to define compile-time rational numbers; the chrono library; the random number generation library; and the optional, variant, and any data types. You also learned about tuples, which are a generalization of pairs. The chapter finished with an introduction to the filesystem support library.

This chapter concludes Part 3 of the book. The next part discusses some more advanced topics and starts with a chapter showing you how to customize and extend the functionality provided by the C++ Standard Library.
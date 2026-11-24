Coding these modules is very straightforward. We show the declaration of the record and the function prototypes here and leave the rest of the coding as an exercise. Note that because the counters are encapsulated into a record named Counters, we remove the word “Counter” from the variable names. Also, we need to add one more module: Initialize Counters. This initialization could be done within main, but creating a separate function to handle this task would be better style.

```
struct Counters
{
    int uppercase; // Number of uppercase letters
    int lowercase; // Number of lowercase letters
    int blank; // Number of blanks
    int digit; // Number of digits
    int punctuation; // Number of end ‘.’, ‘?’, ‘!’
    int allElse; // Remaining characters
};

void PrepareFile(ifstream& text);
// This function reads in a file name and opens the file.
// If the file is not found, an error code is returned

void IncrementCounters(Counters& counters, char character);
// This function increments the appropriate character counter

void InitializeCounters(Counters& counters);
// This function initializes the counter fields to zero

void CalculateAndPrint(Counters counters);
// This function prints the percentage of the total each
// of character category
```

+   - 10.4.1 Can an anonymous user-defined type be a parameter in a function? (p. 490)
+   - 10.4.2 What is contained between the braces of a struct definition? (p. 484)
+   - 10.4.3 Which operator is used as the member selector of a struct? (p. 486)
+   - 10.4.4 When is memory allocated to a C++ struct? (p. 484)

# 10.5 Hierarchical Records

> Hierarchical record A record in which at least one of the components is itself a record.

We have seen examples in which the components of a record are simple variables and strings. A component of a record can also be another record. Records whose components are themselves records are called hierarchical records.

Let's look at an example in which a hierarchical structure is appropriate. Suppose a small machine shop keeps information about each of its machines. These data include descriptive information, such as the identification number, a description of the machine, the purchase date, and the cost. They also include statistical information, such as the number of down days, the failure rate, and the date of last service. What is a reasonable way of representing all this information? First, let's look at a flat (nonhierarchical) record structure that holds this information.
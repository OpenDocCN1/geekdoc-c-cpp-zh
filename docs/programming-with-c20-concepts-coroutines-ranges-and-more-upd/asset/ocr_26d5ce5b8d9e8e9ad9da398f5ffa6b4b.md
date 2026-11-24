As you can see, we can apply Concepts to lambdas as to a normal template. With them, we constrain the lambda, disallowing floating-point types and disallowing pointers as arguments as well. Thanks to Concepts, we do not need to commit to one single type or a base class.

# Table 7.1: Lambda Captures

| Capture | Description | 11 | 14 | 17 | 20 |
|---|---|---|---|---|---|
| [] | Empty lambda | ✓ | ✓ | ✓ | ✓ |
| [foo] | Copy foo | ✓ | ✓ | ✓ | ✓ |
| [&foo] | foo as reference | ✓ | ✓ | ✓ | ✓ |
| [=] | Copy all variables used in the lambda body | ✓ | ✓ | ✓ | ✓ |
| [&] | All variables used in the lambda body as references | ✓ | ✓ | ✓ | ✓ |
| [this] | Data and members of the surrounding class as references | ✓ | ✓ | ✓ | ✓ |
| [*this] | Data and members of the surrounding class as deep copy | | | ✓ | ✓ |
| [=, *this] | Copy all variables used in the lambda body, this as deep copy | | | ✓ | ✓ |
| [=, this] | Copy all variables used in the lambda body, this by reference | | | | ✓ |
| [y = x] | Create y as new variable initialized by x | | ✓ | ✓ | ✓ |
| [&y = x] | Create y as new reference variable initialized by x | | ✓ | ✓ | ✓ |
| [...y = pack] | Create y as new pack, initialized by a pack | | | | ✓ |

C++20 makes lambdas even more powerful. Some restrictions were lifted, making lambdas appear increasingly as first-class citizens. Captures were refined, and Concepts integrate well with them. Table 7.1 summarizes the possible captures and in which standard they were introduced.
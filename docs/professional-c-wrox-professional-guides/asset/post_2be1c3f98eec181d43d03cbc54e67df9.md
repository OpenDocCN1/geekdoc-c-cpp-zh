
- STL Algorithms 376
- What's Missing from the STL 384
- Summary 384

## CHAPTER 12: UNDERSTANDING CONTAINERS AND ITERATORS 385

### Containers Overview 386
### Requirements on Elements 387
### Exceptions and Error Checking 388
### Iterators 388
### C++11 Changes 391
### Sequential Containers 393
### vector 393
### The vector<bool> Specialization 412
### deque 413
### list 413
### array 418
### forward_list 418
### Container Adapters 421
### queue 421
### priority_queue 424
### stack 427
### Associative Containers 428
### The pair Utility Class 428
### map 430
### multimap 438
### set 441
### multiset 444
### Unordered Associative Containers/Hash Tables 444
### Hash Functions 444
### unordered_map 445
### unordered_map Example: Phone Book 448
### unordered_multimap 449
### unordered_set/unordered_multiset 449
### Other Containers 450
### Standard C-Style Arrays 450
### strings 451
### Streams 451
### bitset 452
### Summary 456

## CHAPTER 13: MASTERING STL ALGORITHMS 457

### Overview of Algorithms 457
### The find and find_if Algorithms 458
### The accumulate Algorithms 461
### C++11 Move Semantics with Algorithms 462

### Lambda Expressions 463
- Syntax 463
- Capture Block 465
- Lambda Expressions as Return Type 465
- Lambda Expressions as Parameters 467
- Examples 467

### Function Objects 469
- Arithmetic Function Objects 470
- Comparison Function Objects 471
- Logical Function Objects 472
- Bitwise Function Objects 473
- Function Object Adapters 473
- Writing Your Own Function Objects 480

### Algorithm Details 481
- Utility Algorithms 482
- Non-Modifying Algorithms 483
- Modifying Algorithms 490
- Sorting Algorithms 499
- Set Algorithms 501

### Algorithms Example: Auditing Voter Registrations 503
- The Voter Registration Audit Problem Statement 503
- The auditVoterRolls Function 504
- The getDuplicates Function 505
- Testing the auditVoterRolls Function 506

### Summary 507

## CHAPTER 14: USING STRINGS AND REGULAR EXPRESSIONS 509

### Dynamic Strings 510
- C-Style Strings 510
- String Literals 512
- The C++ string Class 513
- Raw String Literals 516

### Localization 517
- Localizing String Literals 518
- Wide Characters 518
- Non-Western Character Sets 519
- Locales and Facets 521

### Regular Expressions 523
- ECMAScript Syntax 524
- The regex Library 530
- regex_match() 531
- regex_search() 534
- regex_iterator 536
- regex_token_iterator 537
- regex_replace() 540

### Summary 543

## CHAPTER 15: DEMYSTIFYING C++ I/O 545

- Using Streams 546
- What Is a Stream, Anyway? 546
- Stream Sources and Destinations 547
- Output with Streams 547
- Input with Streams 552
- Input and Output with Objects 559
- String Streams 560
- File Streams 562
- Jumping around with seek() and tell() 563
- Linking Streams Together 565
- Bidirectional I/O 566
- Summary 567

## CHAPTER 16: ADDITIONAL LIBRARY UTILITIES 569

- std::function 569
- Ratios 571
- The Chrono Library 574
- Duration 574
- Clock 578
- Time Point 580
- Random Number Generation 581
- Random Number Engines 582
- Random Number Engine Adapters 584
- Predefined Engines and Engine Adapters 584
- Generating Random Numbers 585
- Random Number Distributions 587
- Tuples 590
- Summary 594

## CHAPTER 17: CUSTOMIZING AND EXTENDING THE STL 595

- Allocators 596
- Iterator Adapters 596
- Reverse Iterators 596
- Stream Iterators 598
- Insert Iterators 599
- Move Iterators 600
- Extending the STL 602
- Why Extend the STL? 602
- Writing an STL Algorithm 602
- Writing an STL Container 605
- Summary 641

## PART III: MASTERING ADVANCED FEATURES OF C++

## CHAPTER 18: OVERLOADING C++ OPERATORS 645

### Overview of Operator Overloading 646
- Why Overload Operators? 646
- Limitations to Operator Overloading 646
- Choices in Operator Overloading 647
- Operators You Shouldn't Overload 649
- Summary of Overloadable Operators 650
- Rvalue References 653

### Overloading the Arithmetic Operators 654
- Overloading Unary Minus and Unary Plus 654
- Overloading Increment and Decrement 655

### Overloading the Bitwise and Binary Logical Operators 656

### Overloading the Insertion and Extraction Operators 657

### Overloading the Subscripting Operator 659

### Providing Read-Only Access with operator[] 662

### Non-Integral Array Indices 663

### Overloading the Function Call Operator 664

### Overloading the Dereferencing Operators 666
- Implementing operator* 667
- Implementing operator-> 668
- What in the World Is operator->* ? 669

### Writing Conversion Operators 669
- Ambiguity Problems with Conversion Operators 671
- Conversions for Boolean Expressions 672

### Overloading the Memory Allocation and Deallocation Operators 675
- How new and delete Really Work 675
- Overloading operator new and operator delete 677
- Overloading operator new and operator delete with Extra Parameters 679
- Explicitly Deleting/Defaulting operator new and operator delete 681

### Summary 682

## CHAPTER 19: WRITING GENERIC CODE WITH TEMPLATES 683

### Overview of Templates 684

### Class Templates 684
- Writing a Class Template 685
- How the Compiler Processes Templates 693
- Distributing Template Code between Files 694
- Template Parameters 695
- Method Templates 698
- Template Class Specialization 703
- Subclassing Template Classes 706
- Inheritance versus Specialization 708
- Template Aliases 708
- Alternative Function Syntax 709
- Function Templates 710
- Function Template Specialization 711
- Function Template Overloading 712
- Friend Function Templates of Class Templates 713
- Summary 714

## CHAPTER 20: ADVANCED TEMPLATES 715

- More about Template Parameters 715
- More about Template Type Parameters 715
- Introducing Template Template Parameters 719
- More about Non-Type Template Parameters 721
- Template Class Partial Specialization 724
- Another Form of Partial Specialization 726
- Emulating Function Partial Specialization with Overloading 729
- More on Deduction 730
- Template Recursion 731
- An N-Dimensional Grid: First Attempt 731
- A Real N-Dimensional Grid 733
- Type Inference 738
- The auto Keyword 738
- The decltype Keyword 739
- auto and decltype with Templates 739
- Variadic Templates 742
- Type-Safe Variable-Length Argument Lists 743
- Variable Number of Mix-In Classes 745
- Metaprogramming 746
- Factorial at Compile Time 746
- Loop Unrolling 747
- Printing Tuples 749
- Type Traits 751
- Conclusion 757
- Summary 757

## CHAPTER 21: EFFECTIVE MEMORY MANAGEMENT 759

- Working with Dynamic Memory 759
- How to Picture Memory 760
- Allocation and Deallocation 761
- Arrays 763
- Working with Pointers 769
- Array-Pointer Duality 771
- Arrays Are Pointers! 772
- Not All Pointers Are Arrays! 773

### Low-Level Memory Operations 774
- Pointer Arithmetic 774
- Custom Memory Management 775
- Garbage Collection 775
- Object Pools 776
- Function Pointers 776
- Pointers to Methods and Members 778

### Smart Pointers 779
- The Old Deprecated auto_ptr 780
- The New C++11 Smart Pointers 781
- Writing Your Own Smart Pointer Class 784

### Common Memory Pitfalls 790
- Underallocating Strings 790
- Memory Leaks 791
- Double-Deleting and Invalid Pointers 794
- Accessing Out-of-Bounds Memory 795

### Summary 796

## CHAPTER 22: MULTITHREADED PROGRAMMING WITH C++ 797

- Introduction 798
- Race Conditions and Deadlocks 799

### Atomic Operations Library 802
- Atomic Type Example 803
- Atomic Operations 805

### Threads 806
- Thread with Function Pointer 806
- Thread with Function Object 808
- Thread with Lambda 810
- Thread with Member Function 811
- Thread Local Storage 811
- Cancelling Threads 812
- Retrieving Results from Threads 812
- Copying and Rethrowing Exceptions 812

### Mutex Exclusion 815
- Mutex Classes 815
- Locks 817
- std::call_once 819
- Mutex Usage Examples 820

### Condition Variables 823

### Futures 825
- Example: Multithreaded Logger Class 827

### Thread Pools 833

### Threading Design and Best Practices 834

### Summary 835

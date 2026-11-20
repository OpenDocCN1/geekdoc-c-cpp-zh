For checking your program's use of the free store, Visual C++ 2010 provides a range of diagnostic routines; these use a special debug version of the free store. These are declared in the header crtdbg.h. All calls to these routines are automatically removed from the release version of your program, so you don't need to worry about adding preprocessor controls for them.

# Functions for Checking the Free Store

Here's an overview of what's involved in checking free store operations and how memory leaks can be detected. The functions declared in crtdbg.h check the free store using a record of its status stored in a structure of type _CrtMemState. This structure is relatively simple, and is defined as:

```
typedef struct _CrtMemState
{
    struct _CrtMemBlockHeader* pBlockHeader; // Ptr to most recently allocated block
    unsigned long lCounts[_MAX_BLOCKS]; // Counter for each type of block
    unsigned long lSizes[_MAX_BLOCKS]; // Total bytes allocated in each block type
    unsigned long lHighWaterCount; // The most bytes allocated at a time up to now
    unsigned long lTotalCount; // The total bytes allocated at present
} _CrtMemState;
```

You won't be concerned directly with the details of the state of the free store because you are using functions that present the information in a more readable form. There are quite a few functions involved in tracking free store operations, but you will only look at the five most interesting ones. These provide you with the following capabilities:

+   - To record the state of the free store at any point
+   - To determine the difference between two states of the free store
+   - To output state information
+   - To output information about objects in the free store
+   - To detect memory leaks

Here are the declarations of these functions together with a brief description of what they do:

```
void _CrtMemCheckpoint(_CrtMemState* state);
```

This stores the current state of the free store in a _CrtMemState structure. The argument you pass to the function is a pointer to a _CrtMemState structure in which the state is to be recorded.

```
int _CrtMemDifference(const _CrtMemState* stateDiff,
                          const _CrtMemState* oldState,
                          const _CrtMemState* newState);
```

This function compares the state specified by the third argument, with a previous state that you specify in the second argument. The difference is stored in a _CrtMemState structure that you specify in the first argument. If the states are different, the function returns a non-zero value (true); otherwise, 0 (false) is returned.

```
void _CrtMemDumpStatistics(const _CrtMemState* state);
```
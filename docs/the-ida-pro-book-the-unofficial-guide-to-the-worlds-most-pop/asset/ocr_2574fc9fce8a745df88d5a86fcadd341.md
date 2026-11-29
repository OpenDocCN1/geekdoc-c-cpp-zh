between the instructions in this array and valid binary opcodes. The first and last few lines of our example instruction array are shown here:

```
```
instruc_t Instructions[] = {
{STOP_CODE'', CF_STOP},        /*  0  */
{POP_TOP'' , 0},               /*  1  */
{ROT_TWO'' , 0},               /*  2  */
{ROT_THREE'' , 0},             /*  3  */
{DUP_TOP'' , 0},               /*  4  */
{ROT_FOUR'' , 0},              /*  5  */
(NULL, 0),                     /*  6  */
...
{CALL_FUNCTION_VAR_KW'', CF_CALL},  /* 142  */
{SETUP_WITH'', 0},             /* 143  */
{EXTENDED_ARG'' , 0},         /* 145  */
{SET_ADD'' , 0},               /* 146  */
{MAP_ADD'' , 0},               /* 147  */
};
```
```

In our example, because Python byte code is so simple, we will be maintaining a one-to-one correspondence between instructions and byte codes. Note that in order to do so, some instruction records must act as filler when an opcode is not defined, such as opcode 6 in this case.

An associated set of enumerated constants is typically defined in *ins.hpp* to provide a mapping from integers to instructions, as shown here:

```
```
enum python_opcodes {
    STOP_CODE = 0,
    POP_TOP = 1,        //remove top item on stack
    ROT_TWO = 2,        //exchange top two items on stack
    ROT_THREE = 3,      //move top item below the 2nd and 3rd items
    DUP_TOP = 4,        //duplicate the top item on the stack
    ROT_FOUR = 5,       //move top item below the 2nd, 3rd, and 4th items
    NOP = 9,            //no operation
    ...
    CALL_FUNCTION_VAR_KW = 142,
    SETUP_WITH = 143,
    EXTENDED_ARG = 145,
    SET_ADD = 146,
    MAP_ADD = 147,
    PYTHON_LAST = 148
};
```
```

Here we have elected to explicitly assign a value to each enum, both for clarity's sake and because there are gaps in our sequence because we have elected to use the actual Python opcodes as our instruction indexes. An additional constant has also been added (*PYTHON_LAST*) to provide easy reference to the end of the list. With a list of instructions and associated integer
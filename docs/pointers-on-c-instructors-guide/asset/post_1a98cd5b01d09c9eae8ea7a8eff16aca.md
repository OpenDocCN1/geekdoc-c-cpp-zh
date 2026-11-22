
```c
/*
 ** Process a pattern string by copying digits from a digit string into it, ala
 ** the IBM 360 "edit" instruction.
 */
#define NULLL 0
#define NUL '\0'
#define DIGIT_SELECTOR '#'
#define SIGNIFICANCE_START '!'
#define TRUE 1
#define FALSE 0
#define reg register

char *
edit( reg char *pattern, reg char *digits )
{
 reg int digit;
 reg int pat_char;
 reg int fill;
 reg int significance;
 reg char *first_digit;

/*
 ** Check for missing data, and get fill character.
 */
if( pattern == NULLL || digits == NULLL || ( fill = *pattern ) == '\0' )
return NULLL;

first_digit = NULLL;
significance = FALSE;

/*
 ** Process pattern string one by one.
 */
while( ( pat_char = *++pattern ) != NUL ){
/*
 ** See what meaning the pattern character has.
 */
switch( pat_char ){
case DIGIT_SELECTOR:
case SIGNIFICANCE_START:
if( ( digit = *digits++ ) == NUL ){
*pattern = NUL;
return first_digit;
}
}

if( digit == ' ' )
digit = '0';
if ( digit != '0' || pat_char == SIGNIFICANCE_START ) {
    if ( !significance ) {
        first_digit = pattern;
        significance = TRUE;
    }
    break;
default:
    digit = pat_char;
    break;
}
/**
 * Store the proper character in the result.
 */
*pattern = significance ? digit : fill;
}
return first_digit;
}
```

## Solution 9.17

## 10.1 Questions

- 1. Structure members can be all different types; they are accessed by name; and unused memory may be between adjacent members to enforce boundary alignment requirements. Array elements must all be the same type; they are accessed with a subscript; and no space is ever lost between elements for boundary alignment.

- 3. First, a declaration where all components are given:

```c
struct S {
    int a;
    float b;
} x;
```

This declares x to be a structure having two members, a and b. In addition, the structure tag S is created for use in future declarations.

Omitting the tag field gives:

```c
struct {
    int a;
    float b;
} z;
```

which has the same effect as before, except that no tag is created. While other declarations may create more structure variables with identical members, it is not possible to create any more variables with the same type as z.

Omitting the member list gives:

```c
struct S y;
```

which declares another structure variable y with the same type as x.

Omitting the variable list gives:

```c
struct S {
    int a;
    float b;
};
```

which simply defines the tag `S` for use in later declarations. Finally, there is the incomplete declaration

```c
struct S;
```

which informs the compiler that `S` is a structure tag to be defined later.

- 4. abc is the structure tag, not the name of a variable, so the assignment statements are illegal.

- 5. abc is a type name, not the name of a variable, so the assignment statements are illegal.

- 6. Because x is stored in static memory, the initializer for c need not be given; the example below omits it.

```c
struct {
    int     a;
    char    b[10];
    float   c;
} x = { 3, "hello" };
```

- 8. With 16 bit integers, two bytes are wasted, one after each character. With 32 bit integers, six are wasted. Note that space is lost after c in order to guarantee that the structure ends at the most stringent boundary. If this were not done, the next variable allocated might not begin at the proper boundary.

- 9. The following are all implementation dependent:
  - a. whether the fields are allocated right to left or left to right;
  - b. whether fields too large to fit in the remaining bits of a word begin there anyway and cross the boundary to the next word or begin in the next word;
  - c. whether signed or unsigned arithmetic is used for fields declared signed; and
  - d. the maximum size of an individual field.

- 10. One or the other of the following declarations will be correct, depending on whether the compiler allocates bit fields from left to right or from right to left.

```c
struct FLOAT_FORMAT {
    unsigned int    sign:1;
    unsigned int    exponent:7;
    unsigned int    fraction:24;
};
```

```c
struct FLOAT_FORMAT {
    unsigned int    fraction:24;
    unsigned int    exponent:7;
    unsigned int    sign:1;
};
```

- 12. It can either be 2 or -2, depending on whether the compiler uses signed or unsigned arithmetic.

- 13. A union is being used as if it were a structure. On a machine with 32 bit integers and floats, the second assignment will completely replace the value stored by the first, and the last assignment will replace the first eight bits of the value stored by the second. The integer and floating-point members therefore print as garbage, but the character prints correctly.

- 14. The same member that was used to store the data must also be used to read it.

- 15. First, the member s would store the actual value of the string rather than a pointer to the value. This means that the value would not have to be allocated elsewhere, which is an advantage. But this entails a terrible disadvantage: The structure now contains enough space to store the largest possible string, and nearly all of this space is wasted when integer and floating-point values are stored. The original structure did not have this problem because it only contained a pointer to the string value, not the value itself.

## 10.2 Programming Exercises

- 2. Though not mentioned in the problem, a correct solution must have some kind of type field. The first solution is implemented exactly as the instructions specify.

```c
/*
 ** Structure declaration for auto dealership sales records.
 */
struct INFO1 {
    char    cust_name[21];
    char    cust_addr[41];
    char    model[21];
    enum    { PURE_CASH, CASH_LOAN, LEASE } type;
    union
        {
        struct
            {
            float   msrp;
            float   sales_price;
            float   sales_tax;
            float   licensing_fee;
            } pure_cash;
        struct
            {
            float   msrp;
            float   sales_price;
            float   sales_tax;
            float   licensing_fee;
            float   down_payment;
            int     loan_duration;
            float   interest_rate;
            float   monthly_payment;
            char    bank[21];
            } cash_loan;
        struct
            {
            float   msrp;
            float   sales_price;
            float   down_payment;
            float   security_deposit;
            float   monthly_payment;
            float   lease_term;
            } lease;
        } info;
};
```

The second factors fields common to all three types of sale out of the variant portion of the record. There are still some duplicated fields, but none are common to all three variants.

```c
/*
 ** Improved structure declaration for auto dealership sales records.
 */
struct INFO2 {
    char    cust_name[21];
    char    cust_addr[41];
    char    model[21];
    float   msrp;
    float   sales_price;
    enum    { PURE_CASH, CASH_LOAN, LEASE } type;
    union   {
        struct {
            float   sales_tax;
            float   licensing_fee;
        } pure_cash;
        struct {
            float   sales_tax;
            float   licensing_fee;
            float   down_payment;
            int     loan_duration;
            float   interest_rate;
            float   monthly_payment;
            char    bank[21];
        } cash_loan;
        struct {
            float   down_payment;
            float   security_deposit;
            float   monthly_payment;
            float   lease_term;
        } lease;
    } info;
};
```

## Solution 10.2b

- 3. The correct answer depends on whether the machine you are using allocates bit fields from left to right or from right to left. This answer is for the former; the order of the bit fields (but not the union members) would be reversed for the latter.

```c
/*
 ** Declaration of a structure to access the various parts of a machine
 ** instruction for a particular machine.
 */
typedef union
{
    unsigned short addr;
    struct {
        unsigned opcode:10;
```

## Solution 10.3

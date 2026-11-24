
- LOOKUP Get value at index (1..N) from a list
- LOOKDOWNZ Get zero-based index (0..N-1) of a matching value from a list
- STRSIZE Get size of string in bytes
- STRCOMP Compare a string of bytes against another string of bytes

## DIRECTIVES

- STRING Declare in-line string expression; resolved at compile time
- CONSTANT Declare in-line constant expression; resolved at compile time
- FLOAT Declare floating-point expression; resolved at compile time
- ROUND Round compile-time floating-point expression to integer
- TRUNC Truncate compile-time floating-point expression at decimal
- FILE Import data from an external file

## REGISTERS

- DIRA* Direction register for 32-bit port A
- DIRB* Direction register for 32-bit port B (future use)
- INA* Input register for 32-bit port A (read-only)
- INB* Input register for 32-bit port B (read-only) (future use)
- OUTA* Output register for 32-bit port A
- OUTB* Output register for 32-bit port B (future use)
- CNT* 32-bit system counter register (read-only)
- CTRA* Counter A control register
- CTRB* Counter B control register
- FRQA* Counter A frequency register
- FRQB* Counter B frequency register
- PHSA* Counter A phase-locked loop (PLL) register
- PHSB* Counter B phase-locked loop (PLL) register
- VFC* Video configuration register

## CONSTANTS

- TRUE* Logical true: -1 ($FFFFFFF)
- FALSE* Logical false: 0 ($00000000)
- POSX* Maximum positive integer: 2,147,483,647 ($7FFFFFFF)
- NEGX* Maximum negative integer: -2,147,483,648 ($80000000)
- PI* Floating-point value for PI: 3.141593 ($40490FDB)

## VARIABLE

- RESULT Default result variable for PUB/PRI methods

## UNARY OPERATORS

- + Positive (+X); unary form of Add
- - Negate (-X); unary form of Subtract
- -- Predecrement (--X) or postdecrement (X--) and assign
- ++ Preincrement (++X) or postincrement (X++) and assign
- ^^ Square root
- || Absolute value
- ~ Sign-extend from bit 7 (~X) or postclear to 0 (X~)
- ~~ Sign-extend from bit 15 (~~X) or postset to -1 (X~~)
- ? Random number forward (?X) or reverse (X?)
- |< Decode value (modulus of 32; 0-31) into single-high-bit long
- >| Encode long into magnitude (0-32) as high-bit priority
- ! Bitwise: NOT
- NOT Boolean: NOT (promotes non-0 to -1)
- @ Symbol address
- @@ Object address plus symbol value

## BINARY OPERATORS

Note: All operators in the right column are assignment operators.

| Operator | Syntax | Description |
|:---|:---|:---|
| = | = | Constant assignment (CON blocks) |
| := | := | Variable assignment (PUB/PRI blocks) |
| + | += | Add |
| - | -= | Subtract |
| * | *= | Multiply and return lower 32 bits (signed) |
| ** | **= | Multiply and return upper 32 bits (signed) |
| / | /= | Divide (signed) |
| // | //= | Modulus (signed) |
| ## | ##= | Limit minimum (signed) |
| <# | <#= | Limit maximum (signed) |
| -> | ->= | Shift arithmetic right |
| << | <<= | Bitwise: Shift left |
| >> | >>= | Bitwise: Shift right |
| <- | <-= | Bitwise: Rotate left |
| -> | ->= | Bitwise: Rotate right |
| >< | >< | Bitwise: Reverse |
| & | &= | Bitwise: AND |
| \| | \|= | Bitwise: OR |
| ^ | ^= | Bitwise: XOR |
| AND | AND= | Boolean: AND (promotes non-0 to -1) |
| OR | OR= | Boolean: OR (promotes non-0 to -1) |
| == | == | Boolean: Is equal |
| <> | <> | Boolean: Is not equal |
| < | < | Boolean: Is less than (signed) |
| > | > | Boolean: Is greater than (signed) |
| <= | <= | Boolean: Is equal or less (signed) |
| >= | >= | Boolean: Is equal or greater (signed) |

## SYNTAX SYMBOLS

- % Binary number indicator, as in %1010
- %% Quaternary number indicator, as in %%2130
- $ Hexadecimal indicator, as in $1AF or assembly 'here' indicator
- " String delimiter, as in "Hello"
- _ Group delimiter in constant values, or underscore in symbols
- # Object-Constant reference: obj#constant
- . Object-Method reference: obj.method(param) or decimal point
- .. Range indicator, as in 0..7
- : Return separator: PUB method : sym, or object assignment, etc.
- | Local variable subscriber: PUB method | temp, str
- \ Abort trap, as in \method(parameters)
- , List delimiter, as in method(param1, param2, param3)
- ( ) Parameter list designators, as in method(parameters)
- [ ] Array index designators, as in IN[2]
- { } In-line/multi-line code comment designators
- {{ }} In-line/multi-line document comment designators
- ' Code comment designator
- .. Document comment designator

## Categorical Listing of Propeller Assembly Language

Elements marked with a superscript “s” are also available in Spin.

### DIRECTIVES

- ORG Adjust compile-time cog address pointer
- FIT Validate that previous instructions/data fit entirely in cog
- RES Reserve next long(s) for symbol

### CONFIGURATION

- CLKSET* Set clock mode at run time

### COG CONTROL

- COGID* Get current cog's ID
- COGINIT* Start, or restart, a cog by ID
- COGSTOP* Stop a cog by ID

### PROCESS CONTROL

- LOCKNEW* Check out a new lock
- LOCKRET* Return a lock
- LOCKCLR* Clear a lock by ID
- LOCKSET* Set a lock by ID
- WAITCNT* Pause execution temporarily
- WAITPEQ* Pause execution until pin(s) match designated state(s)
- WAITPNE* Pause execution until pin(s) do not match designated state(s)
- WAITVID* Pause execution until Video Generator is available for pixel data

### CONDITIONS

- IF_ALWAYS Always
- IF_NEVER Never
- IF_E If equal (Z = 1)
- IF_NE If not equal (Z = 0)
- IF_A If above (!C & !Z = 1)
- IF_B If below (C = 1)
- IF_AE If above or equal (C = 0)
- IF_BE If below or equal (C | Z = 1)
- IF_C If C set
- IF_NC If C clear
- IF_Z If Z set
- IF_NZ If Z clear
- IF_C_EQ_Z If C equal to Z
- IF_C_NE_Z If C not equal to Z
- IF_C_AND_Z If C set and Z set
- IF_C_AND_NZ If C set and Z clear
- IF_NC_AND_Z If C clear and Z set
- IF_NC_AND_NZ If C clear and Z clear
- IF_C_OR_Z If C set or Z set
- IF_C_OR_NZ If C set or Z clear
- IF_NC_OR_Z If C clear or Z set
- IF_NC_OR_NZ If C clear or Z clear
- IF_Z_EQ_C If Z equal to C
- IF_Z_NE_C If Z not equal to C
- IF_Z_AND_C If Z set and C set
- IF_Z_AND_NC If Z set and C clear
- IF_NZ_AND_C If Z clear and C set
- IF_NZ_AND_NC If Z clear and C clear
- IF_Z_OR_C If Z set or C set
- IF_Z_OR_NC If Z set or C clear
- IF_NZ_OR_C If Z clear or C set
- IF_NZ_OR_NC If Z clear or C clear

### FLOW CONTROL

- CALL Jump to address with intention to return to next instruction
- DJNZ Decrement value and jump to address if not zero
- JMP Jump to address unconditionally
- JMPRET Jump to address with intention to "return" to another address
- TJNZ Test value and jump to address if not zero
- TJZ Test value and jump to address if zero
- RET Return to stored address

### EFFECTS

- NR: No result (don't write result)
- WR: Write result
- WC: Write C status
- WZ: Write Z status

### MAIN MEMORY ACCESS

- ADBYTE: Read byte of main memory
- ADWORD: Read word of main memory
- ADLONG: Read long of main memory
- WRBYTE: Write a byte to main memory
- WRWORD: Write a word to main memory
- WRLONG: Write a long to main memory

### COMMON OPERATIONS

- ABS: Get absolute value of a number
- ABSNEG: Get negative of number's absolute value
- NEG: Get negative of a number
- NEGC: Get a value, or its additive inverse, based on C
- NEGNC: Get a value or its additive inverse, based on !C
- NEGZ: Get a value, or its additive inverse, based on Z
- NEGNZ: Get a value or its additive inverse, based on !Z
- MIN: Limit minimum of unsigned value to another unsigned value
- MINS: Limit minimum of signed value to another signed value
- MAX: Limit maximum of unsigned value to another unsigned value
- MAXS: Limit maximum of signed value to another signed value
- ADD: Add two unsigned values
- ADDABS: Add absolute value to another value
- ADDS: Add two signed values
- ADDX: Add two unsigned values plus C

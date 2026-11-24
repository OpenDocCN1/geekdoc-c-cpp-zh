
- ADDSX Add two signed values plus C
- SUB Subtract two unsigned values
- SUBABS Subtract an absolute value from another value
- SUBS Subtract two signed values
- SUBX Subtract unsigned value plus C from another unsigned value
- SUBSX Subtract signed value plus C from another signed value
- SUMC Sum signed value with another of C-affected sign
- SUMNC Sum signed value with another of !C-affected sign
- SUMZ Sum signed value with another Z-affected sign
- SUMNZ Sum signed value with another of !Z-affected sign
- MUL <reserved for future use>
- MULS <reserved for future use>
- AND Bitwise AND two values
- ANDN Bitwise AND value with NOT of another
- OR Bitwise OR two values
- XOR Bitwise XOR two values
- ONES <reserved for future use>
- ENC <reserved for future use>
- RCL Rotate C left into value by specified number of bits
- RCR Rotate C right into value by specified number of bits
- REV Reverse LSBs of value and zero-extend
- ROL Rotate value left by specified number of bits
- ROR Rotate value right by specified number of bits
- SHL Shift value left by specified number of bits
- SHR Shift value right by specified number of bits
- SAR Shift value arithmetically right by specified number of bits
- CMP Compare two unsigned values
- CMPS Compare two signed values
- CMPX Compare two unsigned values plus C
- CMPSX Compare two signed values plus C

- CMPSUB Compare unsigned values, subtract second if lesser or equal
- TEST Bitwise AND two values to affect flags only
- TESTN Bitwise AND a value with NOT of another to affect flags only
- MOV Set a register to a value
- MOVS Set a register's source field to a value
- MOVD Set a register's destination field to a value
- MOVI Set a register's instruction field to a value
- MUXC Set discrete bits of a value to the state of C
- MUXNC Set discrete bits of a value to the state of !C
- MUXZ Set discrete bits of a value to the state of Z
- MUXNZ Set discrete bits of a value to the state of !Z
- HUBOP Perform a hub operation
- NOP No operation, just elapse four cycles

## CONSTANTS

NOTE: Refer to Constants in the Spin Language Reference section above.

- TRUE* Logical true: -1 ($FFFFFFF)
- FALSE* Logical false: 0 ($00000000)
- POSx* Maximum positive integer: 2,147,483,647 ($7FFFFFFF)
- NEGx* Maximum negative integer: -2,147,483,648 ($80000000)
- PI* Floating-point value for PI: -3.141593 ($40490FDB)

## REGISTERS

- DIRA* Direction register for 32-bit port A
- DIRB* Direction register for 32-bit port B (future use)
- INA* Input register for 32-bit port A (read-only)
- INB* Input register for 32-bit port B (read-only) (future use)
- OUTA* Output register for 32-bit port A
- OUTB* Output register for 32-bit port B (future use)
- CNT* 32-bit system counter register (read-only)
- CTRA* Counter A control register
- CTRB: Counter B control register
- FRQA: Counter A frequency register
- FRQB: Counter B frequency register
- PHSA: Counter A phase-locked loop (PLL) register
- PHSB: Counter B phase-locked loop (PLL) register
- VCFG: Video configuration register
- VSCL: Video scale register
- PAR: Cog boot parameter register (read-only)

## UNARY OPERATORS

Note: All operators shown are constant-expression operators.

- + Positive (+X) unary form of Add
- - Negate (-X); unary form of Subtract
- ^^ Square root
- || Absolute value
- |< Decode value (0–31) into single-high-bit long
- >| Encode long into value (0–32) as high-bit priority
- ! Bitwise: NOT
- @ Address of symbol

## BINARY OPERATORS

Note: All operators shown are constant-expression operators.

- + Add
- - Subtract
- * Multiply and return lower 32 bits (signed)
- ** Multiply and return upper 32 bits (signed)
- / Divide and return quotient (signed)
- // Divide and return remainder (signed)
- #> Limit minimum (signed)
- <# Limit maximum (signed)
- ~> Shift arithmetic right
- << Bitwise: Shift left
- >> Bitwise: Shift right
- <- Bitwise: Rotate left
- -> Bitwise: Rotate right
- >< Bitwise: Reverse
- & Bitwise: AND
- | Bitwise: OR
- ^ Bitwise: XOR
- AND Boolean: AND (promotes non-0 to -1)
- OR Boolean: OR (promotes non-0 to -1)
- == Boolean: Is equal
- <> Boolean: Is not equal
- < Boolean: Is less than (signed)
- > Boolean: Is greater than (signed)
- <= Boolean: Is equal or less (signed)
- >= Boolean: Is equal or greater (signed)

## SYNTAX SYMBOLS

- % Binary number indicator, as in %1010
- zZ Quaternary number indicator, as in z%2130
- s Assembly here indicator
- " String designator, as in "Hello"
- _ Group delimiter in constant values, or underscore in symbols
- # Assembly literal indicator
- : Assembly local label indicator
- , List delimiter in declared data
- ; Code comment designator
- .. Document comment designator
- { } In-line/multi-line code comment designators
- ({ }) In-line/multi-line document comment designators

## Reserved Word List

These words are always reserved, whether programming in Spin or Propeller Assembly.

| _CLKFREQ* | CONSTANT* | IF_NC_AND_NZ* | MIN* | PLL4X* | SUBSX* |
| --- | --- | --- | --- | --- | --- |
| _CLKMODE* | CTRD# | IF_NC_AND_Z* | MINS* | PLL8X* | SUBX* |
| _FREE* | CTRB* | IF_NC_OR_NZ* | MOVA* | PLL16X* | SUMC* |
| _STACK* | DAT* | IF_NC_OR_Z* | MOVD* | POSX* | SUMNC* |
| _XINFREQ* | DIR# | IF_NE* | MOVI* | PRI* | SUMZ* |
| ABORT* | DIRB# | IF_NEVER* | MOVS* | PUB* | SUMZ* |
| ABS* | DJNZ* | IF_NZ* | MUL# | QUIT* | TEST* |
| ABSNEG* | ELSE* | IF_NZ_AND_C* | MULS# | RCFAST* | TESTN* |
| ADD* | ELSEIF* | IF_NZ_AND_NC* | MUXC* | RCL* | TJNZ* |
| ADDABS* | ELSEIFNOT* | IF_NZ_OR_C* | MUXNC* | RCR* | TJZ* |
| ADDS* | ENC* | IF_NZ_OR_NC* | MUXNZ* | RCSLOW* | TO# |
| ADDSXA* | FALSE# | IF_Z# | MUXZ* | RDBYTE* | TRUE# |
| ADDX* | FILE* | IF_Z_AND_C* | NEG* | RDLONG* | TRUNC* |
| AND# | FIT* | IF_Z_AND_NC* | NEGCA* | RDLONG* | UNTIL* |
| ANDN* | FLOAT# | IF_Z_EQ_C* | NEGNC* | REBOOT* | VAR# |
| BYTE# | FROM# | IF_Z_NE_C* | NEGNZ* | REPEAT* | VCFG# |
| BYTEFILL# | FRQD# | IF_Z_OR_C* | NEGX* | RES# | VSCL# |
| BYTEMOVE# | FRQB# | IF_Z_OR_NC* | NEGZ* | RESULT# | WAITCNT# |
| CALL# | HUBOP# | INA# | NEXT# | RET# | WAITPEQ# |
| CASE# | IF# | INB# | NOP# | RETURN# | WAITPNE# |
| CHIPVER# | IFNOT# | JMP# | NOTS# | REV# | WAITVID# |
| CLKFREQ# | IF_A# | JMPRET# | NR# | ROL# | WC# |
| CLKMODE# | IF_AE# | LOCKCLR# | OBJ# | ROR# | WHILE# |
| CLKSET# | IF_ALWAYS# | LOCKNEW# | ONES# | ROUND# | WORD# |
| CMP# | IF_B# | LOCKRET# | OR# | SAR# | WORDFILL# |
| CMPS# | IF_BE# | LOCKSET# | ORG# | SHL# | WORDMOVE# |
| CMPSUB# | IF_C# | LONG# | OTHER# | SHR# | WR# |
| CMPSX# | IF_C_AND_NZ# | LONGFILL# | OUTA# | SPR# | WRBYTE# |
| CMPX# | IF_C_AND_Z# | LONGMOVE# | OUTB# | STEP# | WRLONG# |
| CNT^d | IF_C_EQ_Z^a | LOOKDOWN^a | PAR^d | STRCOMP^a | WRWORD^a |
| COGID^d | IF_C_NE_Z^a | LOOKDOWNZ^a | PHSB^d | STRING^a | WZ^a |
| COGINIT^d | IF_C_OR_NZ^a | LOOKUP^a | PHSB^d | STRSIZE^a | XINPUT^a |
| COGNEW^a | IF_C_OR_Z^a | LOOKUPZ^a | PI^d | SUB^ | XOR^a |
| COGSTOP^d | IF_E^ | MRX^ | PLL1X^ | SUBABS^ | XTAL1^a |
| CON^ | IF_NC^ | MRX^ | PLL2X^ | SUBS^ | XTAL2^a |
| | | | | | XTAL3^a |

a = Assembly element; s = Spin element; d = dual (available in both languages); # = reserved for future use

## UNIT ABBREVIATIONS

### Computer Memory

| byte | 8 bits |
| --- | --- |
| word | 2 bytes, 16 bits |
| long | 2 words, 4 bytes, 32 bits |
| Kb | kilobit, 1024 bits |
| KB | kilobyte, 1024 bytes |
| K bytes | kilobyte, 1024 bytes |
| K words | 1024 words |
| K longs | 1024 longs |
| MB | megabyte, 1024 KB |
| GB | gigabyte, 1024 MB |

### Rates

| bps | bits per second |
| --- | --- |
| kbps | kilobits (1,000 bits) per second |
| Mbps | megabits (1,000,000 bits) per second |
| cps | cycles per second |
| fps | frames per second |

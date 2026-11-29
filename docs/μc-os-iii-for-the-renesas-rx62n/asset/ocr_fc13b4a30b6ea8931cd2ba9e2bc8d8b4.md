# INTERRUPT TABLE REGISTER (INTB)

![](bbox=[0.13, 0.21, 0.87, 0.25])

Value after reset: Undefined

The interrupt table register (INTB) specifies the address where the relocatable vector table starts.

# PROGRAM COUNTER (PC)

![](bbox=[0.13, 0.39, 0.87, 0.43])

Value after reset: Contents of addresses FFFFFFFCh to FFFFFFFFh

The program counter (PC) indicates the address of the instruction being executed.

# PROCESSOR STATUS WORD (PSW)

![](bbox=[0.13, 0.52, 0.89, 0.56])

Value after reset: 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

![](bbox=[0.13, 0.6, 0.89, 0.64])

Value after reset: 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

| Bit | Symbol | Bit Name | Description | R/W |
|---|---|---|---|---|
| b0 | C | Carry flag | 0: No carry has occurred.
1: A carry has occurred. | R/W |
| b1 | Z | Zero flag | 0: Result is non-zero.
1: Result is 0. | R/W |
| b2 | S | Sign flag | 0: Result is a positive value or 0.
1: Result is a negative value. | R/W |
| b3 | O | Overflow flag | 0: No overflow has occurred.
1: An overflow has occurred. | R/W |
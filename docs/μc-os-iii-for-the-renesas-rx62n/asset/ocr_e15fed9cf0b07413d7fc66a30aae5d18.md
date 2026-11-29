# B-6-2 CPU.H – DATA TYPES

Micrijm does not make use of the standard C data types. Instead, the declared data types are both highly portable and intuitive. In addition, all data types are always declared in upper case, which follows Micrijm's coding standard.

Listing B-5 shows the data types used by Micrijm and specific to the RX62N.

```
typedef void CPU_VOID;
typedef char CPU_CHAR; /* 8-bit character */ (1)
typedef unsigned char CPU_BOOLEAN; /* 8-bit boolean or logical */ (2)
typedef unsigned char CPU_INT08U; /* 8-bit unsigned integer */ (3)
typedef signed char CPU_INT08S; /* 8-bit signed integer */
typedef unsigned short CPU_INT16U; /* 16-bit unsigned integer */
typedef signed short CPU_INT16S; /* 16-bit signed integer */
typedef unsigned long CPU_INT32U; /* 32-bit unsigned integer */
typedef signed long CPU_INT32S; /* 32-bit signed integer */
typedef unsigned long long CPU_INT64U; /* 64-bit unsigned integer */ (4)
typedef signed long long CPU_INT64S; /* 64-bit signed integer */
typedef float CPU_FP32; /* 32-bit floating point */ (5)
typedef double CPU_FP64; /* 64-bit floating point */
typedef volatile CPU_INT08U CPU_REG08; /* 8-bit register */
typedef volatile CPU_INT16U CPU_REG16; /* 16-bit register */
typedef volatile CPU_INT32U CPU_REG32; /* 32-bit register */
typedef volatile CPU_INT64U CPU_REG64; /* 64-bit register */
typedef void (*CPU_FNCT_VOID)(void);
typedef void (*CPU_FNCT_PTR)(void *p_obj);
```

+   LB-5(1) Characters are assumed to be 8-bit quantities on the RX62N.

+   LB-5(2) It is often convenient to declare Boolean variables. However, even though a Boolean represents either 1 or 0, a whole byte is used. This is done because ANSI C does not define single bit variables.

+   LB-5(3) The signed and unsigned integer data types are declared for 8, 16 and 32 bit quantities.

+   LB-5(4) µC/OS-III requires that the compiler defines 64 bit data types. These are used when computing CPU usage on a per-task basis. The 64-bit data types are used when declaring OS_CYCLES in OS_TYPE.H.
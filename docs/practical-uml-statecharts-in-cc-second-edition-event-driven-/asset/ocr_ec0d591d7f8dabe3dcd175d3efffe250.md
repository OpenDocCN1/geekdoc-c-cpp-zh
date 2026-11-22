following fragment of QEvent .h header file defines the type of the signal QSignal to be either 8 bits (uint8_t), 16 bits (uint16_t), or 32 bits wide (uint32_t), depending on the configuration macro Q_SIGNAL_SIZE. If you don't define this macro, a default of 8 bits is assumed.

```
#ifndef QEP_SIGNAL_SIZE
#define QEP_SIGNAL_SIZE 1
#endif

#if (QEP_SIGNAL_SIZE == 1)
typedef uint8_t QSignal;
#elif (QEP_SIGNAL_SIZE == 2)
typedef uint16_t QSignal;
#elif (QEP_SIGNAL_SIZE == 4)
typedef uint32_t QSignal;
#else
#error "QEP_SIGNAL_SIZE defined incorrectly, expected 1, 2, or 4"
#endif
```

# NOTE

All components of the QP framework, including QEP, use the following standard exact-width integer types (WG14/N843 C99 Standard, Section 7.18.1.1):

| Exact Size | Unsigned | Signed |
|---|---|---|
| 8 bits | uint8_t | int8_t |
| 16 bits | uint16_t | int16_t |
| 32 bits | uint32_t | int32_t |

# 4.3.2 QEvent Structure in C

Listing 4.2 shows the definition of the QEvent structure in C. The member sig of type QSignal represents the signal. The byte-wide member dynamic_ is used by the QP framework to manage dynamically allocated events. You should never need to access this member from the application-level code. (I'll explain dynamic event allocation in Chapter 7.)
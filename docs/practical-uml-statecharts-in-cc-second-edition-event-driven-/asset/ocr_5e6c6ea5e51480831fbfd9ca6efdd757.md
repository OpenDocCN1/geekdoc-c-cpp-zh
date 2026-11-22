trace records. A little more than a quarter of these records are already taken by the predefined QP trace records. The remaining three quarters are available for application-specific use.

The macro QS_BEGIN() for opening a trace record shows how the global on/off filter is implemented:

```
#define QS_BEGIN(rec_, obj_) \\
 if ((QS_glbFilter_[uint8_t (rec_) >> 3U] \\
 & (1U << ((uint8_t) (rec_) & 7U))) != 0) . . \\
```

The global on/off filter works by checking the state of the bit corresponding to the given trace record argument “rec_.” This check is accomplished by the familiar expression (bimask & bit) != 0, where the bitmask is QS_glbFilter_[(uint8_t (rec_) >> 3U] and the bit is (1U << ((uint8_t) (rec_) & 7U)). Note that for any constant value of the argument rec_, both the bitmask and the bit are compile-time constants. For example, a global filter check for a record ID of 46, say, costs as much as the expression (QS_glbFilter_[5] & 0x40) != 0).

**NOTE**

The global filter is specifically implemented to use byte-size computations only to be efficient even on 8-bit machines.

QS provides a simple interface for setting and clearing individual bits in the QS_glbFilter_[] bitmap array. The macro QS_FILTER_ON(rec_) turns on the bit corresponding to record “rec_.” Conversely, the macro QS_FILTER_OFF(rec_) turns off the bit corresponding to record “rec_.” In both cases, the special constant QS_ALL_RECORDS affects all records. Specifically, QS_FILTER_ON (QS_ALL_RECORDS) turns on all records, and QS_FILTER_OFF (QS_ALL_RECORDS) turns off all records. Examples of these macros are provided in Listing 11.16.

Just after QS initialization, the global on/off filter is set to OFF for all records types. You need to explicitly turn the filter ON for some records to enable the tracing.
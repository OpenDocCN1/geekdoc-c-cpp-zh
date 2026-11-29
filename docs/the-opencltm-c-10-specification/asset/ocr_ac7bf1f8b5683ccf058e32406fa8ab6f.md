[14] Immediate meaning not side effects resulting from child kernels. The side effects would include stores to global memory and pipe reads and writes.

[15] This acts as a memory synchronization point between work-items in a work-group and child kernels enqueued by work-items in the work-group.

[17] i.e. the `global_work_size` values specified to `clEnqueueNDRangeKernel` are not evenly divisible by the `local_work_size` values for each dimension.

[18] Only if double precision is supported and has been enabled.

[19] Refer to the *Memory order and scope* section for description of `memory_scope`.

[20] The `min()` operator is there to prevent `fract(-small)` from returning 1.0. It returns the largest positive floating-point number less than 1.0.

[21] fmin and fmax behave as defined by C++14 and may not match the IEEE 754-2008 definition for minNum and maxNum with regard to signaling NaNs. Specifically, signaling NaNs may behave as quiet NaNs.

[22] The user is cautioned that for some usages, e.g. `mad(a, b, -a*b)`, the definition of `mad()` in the embedded profile is loose enough that almost any result is allowed from `mad()` for some values of `a` and `b`.

[23] Frequently vector operations need `n + 1` bits temporarily to calculate a result. The rhadd instruction gives you an extra bit without needing to upsample and downsample. This can be a profound performance win.

[24] The primary purpose of the printf function is to help in debugging OpenCL kernels.

[25] Note that `0` is taken as a flag, not as the beginning of a field width.

[26] The results of all floating conversions of a negative zero, and of negative values that round to zero, include a minus sign.

[27] When applied to infinite and NaN values, the `-`, `+`, and space flag characters have their usual meaning; the `#` and `0` flag characters have no effect.

[28] Binary implementations can choose the hexadecimal digit to the left of the decimal-point character so that subsequent digits align to nibble (4-bit) boundaries.
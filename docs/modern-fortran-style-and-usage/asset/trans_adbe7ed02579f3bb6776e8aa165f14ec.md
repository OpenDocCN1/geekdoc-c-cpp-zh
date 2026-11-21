

## IEEE.features

模块 IEEE.features 仅包含命名常量。每个命名常量对应对 IEEE 算术特定特性的支持。例如，命名常量 IEEE_HALTING 指定对至少一种实数类型和至少一个异常标志的 IEEE 停止支持。

## IEEE.arithmetic

模块 IEEE.arithmetic 包含命名常量和函数。函数分为两组：第一组是纯询问函数。你可以使用它们来确定支持哪些算术特性。例如，函数 IEEE_support_datatype (x) 返回一个逻辑结果，指示编译器是否支持参数 x 所表示的实数变量类型的 IEEE 算术。第二组函数全都是元素函数。有些是询问函数；其他则执行操作。例如，函数 IEEE_is_finite (x) 返回一个逻辑值，指示 x 是否为有限数。作为该模块中执行操作的函数示例，函数 IEEE_rint (x) 返回 x 的舍入整数值。

该模块的命名常量也分为两组：第一组是诸如 IEEE_POSITIVE_INF 之类的常量，表示正无穷大的数值。第二组描述舍入模式。例如，常量 IEEE_NEAREST 指定将数值的精确值舍入到最近的可表示值。

## IEEE.exceptions

模块 IEEE.exceptions 用于处理异常。因此，我们比另外两个模块更详细地解释其属性。模块中定义了五个异常，每个异常由一个标志指定。这些异常包括：溢出、除以零、无效操作、下溢，以及产生非精确数结果的操作（即无法精确表示，因此必须舍入的数值）。在程序执行期间，异常标志可以是 signaling（表示已发生异常）或 quiet。该模块包含与这些异常对应的五个命名常量。它还包含纯询问函数，以及允许你处理这些异常的元素子程序和非元素子程序。命名常量的派生类型为 IEEE_flag_type。例如，如果你想捕获溢出条件，将使用常量 IEEE_OVERFLOW 作为对元素子程序 IEEE_get_flag (IEEE_OVERFLOW, flag_value) 调用的第一个参数，以确定标志是否正在指示发生了溢出异常。

该模块包含两个纯询问函数：IEEE_support_flag (FLAG, [x]) 和 IEEE_support_halting (FLAG)。前者如果处理器支持对 x 所表示的数据类型（如果 x 缺失，则为所有实数类型）的异常 FLAG 进行检测，则返回 true；否则返回 false。第二个函数返回一个值，指示程序是否支持对 FLAG 的停止控制。如果支持，你可以使用该模块中的函数来控制程序在 FLAG 表示的异常发生时是否终止；否则，你无法控制停止。

该模块中的两个元素子程序是 IEEE_get_flag (FLAG, flag-value) 和 IEEE_get_halting_mode (FLAG, halting)，分别允许你获取 FLAG 的标志值和停止模式。

两个非元素子程序允许你设置标志值和停止模式：子程序 IEEE_set_flag (FLAG, flag-value) 和 IEEE_set_halting_mode (FLAG, halting)。

## 示例

元素函数 Divide_DP 演示了如何在代码中加入异常处理。这是一个程序可以调用的元素函数，用于执行“安全”除法。利用 Fortran 中现有的浮点异常处理功能，它捕获三个严重异常：溢出、除以零和无效除法，并返回可用于后续计算的数值。

首先，创建一个包含一些命名常量的模块。这些常量在例程的注释语句中定义。

## 列表 13.2：函数 Divide_DP

```
module IEEE_params
implicit none

! DP – double precision
! HUGE_DP – the largest representable double
! precision number.

integer , parameter :: &
DP = selected_real_kind (15, 307)
real (DP), parameter :: HUGE_DP = huge (1.0_DP)

! enumeration corresponding to the IEEE exception flags.
! the indices correspond to the IEEE of the each flag
! in the named constant array IEEE_USUAL.

enum, bind (C)
enumerator :: OVERFLOW_INDEX = 1, &
DIVIDE_BY_ZERO_INDEX, INVALID_INDEX
end enum

! synonyms for .true. and .false.
logical , parameter :: QUIET = .false., &
SIGNAL = .true., ON = .true., OFF = .false.

end module IEEE_params
```

```
elemental function Divide_DP (numen, denom, nan_result)&
   result (return_value)
   use IEEE_params
   use, intrinsic :: IEEE_exceptions
   use, intrinsic :: IEEE_features, only : &
      IEEE_INVALID_FLAG, IEEE_DATATYPE, IEEE_HALTING
   implicit none

   ! numen – the numerator
   ! denom – the denominator
   ! nan_result – action to be returned for an undefined
   !            operation such as 0.0/0.0
   real (DP), intent(in) :: numen, denom, nan_result
   real (DP) :: return_value

   logical :: flag_values(size (IEEE_USUAL))

   ! first attempt to divide normally
   return_value = numen / denom

   ! Now check the flags and set the result accordingly
   ! If an overflow, a divide–by–zero or an invalid
   ! operation are signaling.

   call IEEE_get_flag ( IEEE_USUAL, &
      flag_values(OVERFLOW_INDEX: INVALID_INDEX) )

   flag_test: if (any (flag_values)) then
      if (any ( flag_values(OVERFLOW_INDEX: &
         DIVIDE_BY_ZERO_INDEX) )) then
         return_value = HUGE_DP
      else if (flag_values(INVALID_INDEX)) then
         return_value = nan_result
      end if
   end if

   ! set the sign.
   return_value = return_value * sign ( 1.0e0_DP, &
      ( sign (1.0e0_DP, numen) *
         sign (1.0e0_DP, denom) ) )
   end if flag_test
end function Divide_DP
```

在代码中每个需要进行危险除法的位置，都可以使用此函数。在以下代码中，由于除以 0.0，该函数将返回 HUGE_DP 的值。

```
real (kind=DP) :: a, b, d
b = 5.0
d = 0.0
a = Divide_DP (b, d, 0.0_DP)
```

关于此函数有几点说明：模块 IEEE_exceptions 中使用了两个命名常量。常量 IEEE_USUAL 是三个异常的数组：[IEEE_OVERFLOW, IEEE_DIVIDE, IEEE_INVALID]。同样，命名常量 IEEE_ALL 是数组 [IEEE_OVERFLOW, IEEE_DIVIDE, IEEE_INVALID, IEEE_UNDERFLOW, IEEE_INEXACT]。

此函数的正确运行取决于满足多个条件。它假设所有异常的停止模式已关闭；否则，程序在发生异常时将停止。程序启动时，可以使用前一个模块 IEEE_Params 中定义的命名参数 OFF，为每个异常标志进行以下调用：

```
call IEEE_set_halting_mode (FLAG, OFF)
```

必须为每个异常标志单独进行此调用，因为该子程序不是元素子程序。对于将使用许多不同 Fortran 处理器构建的程序（这些处理器对浮点异常处理的支持程度可能不同），应首先通过调用以下纯函数来检查停止控制支持：

```
IEEE_support_halting (FLAG)
```

同样需要检查是否支持该异常；这通过调用上述纯函数来完成：

```
IEEE_support_flag (FLAG[, X])
```

如前所述编写的过程 Divide_DP 假设所有这些必要条件都存在。这样一来，如果除法不引发异常，它就可以快速执行：执行除法，仅在将控制权返回给调用过程之前检查异常标志即可。一个更通用但耗时的过程将包括调用 IEEE_support_datatype (x)，如果它返回 .true.，则为正在检查的三个异常调用 IEEE_support_halting (FLAG)。如果这些调用中有任何一个返回 .false.，则将执行替代代码（未显示）以在潜在异常发生前将其捕获。

请注意，进入过程时不会调用函数 IEEE_set_flag 来将标志设置为 quiet。当引用 Divide_DP 时，调用过程中可能有一个或多个标志处于 signaling 状态。标准规定，进入所有过程时，处于 signaling 状态的标志将被设置为 quiet。返回时，进入时处于 signaling 状态的标志将重置为 signaling；any


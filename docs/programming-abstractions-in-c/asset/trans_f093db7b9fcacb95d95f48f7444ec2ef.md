

## 图 2-8 gmath 库的简化接口

```
/* 
 * File: gmath.h 
 * 
 * This file exports the constant PI along with a few degree-based 
 * trigonometric functions, which are typically easier to use. 
 */

#ifndef _gmath_h
#define _gmath_h

/* Constants */

extern const double PI;    /* The mathematical constant pi */

/* 
 * Function: sinDegrees 
 * Usage: double sine = sinDegrees(angle); 
 * 
 * Returns the trigonometric sine of angle expressed in degrees. 
 */

double sinDegrees(double angle);

/* 
 * Function: cosDegrees 
 * Usage: double cosine = cosDegrees(angle); 
 * 
 * Returns the trigonometric cosine of angle expressed in degrees. 
 */

double cosDegrees(double angle);

/* 
 * Function: toDegrees 
 * Usage: double degrees = toDegrees(radians); 
 * 
 * Converts an angle from radians to degrees. 
 */

double toDegrees(double radians);

/* 
 * Function: toRadians 
 * Usage: double radians = toRadians(degrees); 
 * 
 * Converts an angle from degrees to radians. 
 */

double toRadians(double degrees);

#endif
```

## 图 2-9 gmath 库的实现

```cpp
/*
 * File: gmath.cpp
 * -------------
 * This file implements the gmath.h interface.  In all cases, the
 * implementation for each function requires only one line of code,
 * which makes detailed documentation unnecessary.
 */

#include <cmath>
#include "gmath.h"

extern const double PI = 3.14159265358979323846;

double sinDegrees(double angle) {
  return sin(toRadians(angle));
}

double cosDegrees(double angle) {
  return cos(toRadians(angle));
}

double toDegrees(double radians) {
  return radians * 180 / PI;
}

double toRadians(double degrees) {
  return degrees * PI / 180;
}
```

## Stanford 库集合

本书不时会介绍一些新的库接口，如 **error.h**、**direction.h** 和 **gmath.h**，这些接口值得保留以备将来使用。这些接口出现在附录 A 中，通常以包含比文中明确描述更多功能的形式出现。这些接口也可从本书关联的网站下载，还附带了可用于创建新应用程序的库的编译版本。花一点时间弄清楚如何在你使用的编程环境中使用 Stanford 库，但这项努力很快就会获得数倍回报。

## 2.7 接口设计原则

编程之所以困难，原因之一在于程序反映了底层应用程序的复杂性。只要计算机被用来解决日益复杂的问题，编程过程也必然会变得更加复杂。

编写程序来解决大型或困难的问题，迫使你要管理惊人的复杂度。需要设计算法、考虑特殊情况、满足用户需求，并处理无数细节。为了使编程变得可控，你必须尽可能降低编程过程的复杂度。函数降低了一部分复杂度；库在更高层次的细节上提供了类似的编程复杂度降低。函数为其调用者提供了一组共同实现单个操作的步骤。库为其客户端提供了一组函数和类型，这些函数和类型实现了计算机科学家所描述的 *编程抽象*。然而，特定抽象简化编程过程的程度，取决于你设计其接口的好坏。

要设计一个有效的接口，你必须平衡多个标准。一般来说，你应该努力开发具有以下特点的接口：

- **统一。** 单个接口应定义一个具有一致统一主题的抽象。如果某个函数不符合该主题，则应将其定义在单独的接口中。
- **简单。** 只要底层实现本身复杂，接口就必须努力向客户端隐藏这种复杂性。
- **充足。** 当客户端使用抽象时，接口必须提供足够的功能来满足其需求。如果接口中缺少某些关键操作，客户端可能会决定放弃它，并开发他们自己更强大的抽象。与简单性同样重要的是，设计人员必须避免将接口简化到变得无用的程度。
- **通用。** 设计良好的接口应足够灵活，以满足许多不同客户端的需求。为单个客户端执行狭义定义的一组操作的接口，不如可在多种不同情况下使用的接口有用。
- **稳定。** 接口中定义的函数应始终保持完全相同的结构和效果，即使底层实现发生变化。更改接口的行为会迫使客户端更改其程序，这会损害接口的价值。

后续各节将详细讨论每个标准。

## 统一主题的重要性

> 团结就是力量。
> ——伊索，《一捆柴》，约公元前 600 年

设计良好的接口的一个核心特征是，它呈现一个统一且一致的抽象。部分而言，这一标准意味着库中的函数应被选择以反映一个连贯的主题。因此，`<cmath>` 库导出数学函数，`<iostream>` 库导出 `cin`、`cout` 和 `cerr` 流以及执行输入和输出的运算符，而第 2.6 节中介绍的 `error.h` 接口导出一个用于报告错误的函数。这些库导出的每个接口条目都符合该接口的目的。例如，你不会期望在 `<string>` 库中找到 `sqrt`，因为它更自然地融入 `<cmath>` 库的框架中。

统一主题的原则也影响了库接口中函数的设计。接口中的函数应尽可能以一致的方式行为。例如，`<cmath>` 库中的所有函数都以弧度测量角度。如果库的实现者决定添加一个需要不同度量单位的函数，客户端将不得不记住每个函数使用什么单位。

## 简单性与信息隐藏原则

> 拥抱简单；
> ——老子，《道德经》，约公元前 550 年

由于使用接口的主要目标之一是降低编程过程的复杂性，因此简单性是接口设计中一个理想的标准，这很合理。一般来说，接口应尽可能易于使用。底层实现可能执行极其复杂的操作，但客户端应能以简单、更抽象的方式思考这些操作。

在一定程度上，接口充当特定库抽象的参考指南。当你想知道如何使用 `error` 函数时，你会查阅 `error.h` 接口以了解如何操作。接口包含你作为客户端需要知道的确切信息——且不多于此。对客户端来说，获得过多信息与获得过少信息一样糟糕，因为额外的细节可能会使接口更难理解。通常，接口的真正价值不在于它 *揭示* 的信息，而在于它 *隐藏* 的信息。

设计接口时，你应尽可能保护客户端免受实现中众多复杂细节的影响。在这方面，或许最好将接口不主要视为客户端与实现之间的通信渠道，而视为将它们分隔开的一堵墙。

就像希腊神话中分隔恋人皮拉穆斯和提斯比的墙壁一样，代表接口的墙壁包含一道缝隙，允许客户端和实现进行通信。然而，墙壁的主要目的是让双方保持分离。由于我们将其视为位于库所代表抽象的边界上，接口有时被称为 **抽象边界**。理想情况下，库实现中涉及的所有复杂性都位于墙壁的实现一侧。如果接口能将复杂性远离客户端一侧，则该接口是成功的。将细节限制在实现领域内称为 **信息隐藏**。

信息隐藏原则对接口设计具有重要的实际意义。编写接口时，你应确保不泄露实现细节，即使在注释中也是如此。尤其是当你同时编写接口和实现时，你可能会想在接口中描述实现中使用的所有巧妙想法。尽量抵制这种诱惑。接口是为客户端的利益而编写的，应仅包含客户端需要知道的内容。

同样，你应该设计接口中的函数，使其尽可能简单。如果你能减少参数数量或找到消除令人困惑的特殊情况的方法，客户端将更容易理解如何使用这些函数。此外，限制接口导出的函数总数是良好做法，这样客户端就不会在大量函数中迷失，无法理解整体。

## 满足客户端需求

> 万物应尽可能简单，但不能过于简单。
> ——阿尔伯特·爱因斯坦

简单性只是故事的一部分。你可以通过丢弃任何困难或复杂的部分来轻松使接口变得简单。但这样做很可能也会使接口变得无用。有时客户端需要执行具有固有复杂性的任务。仅为了使接口更简单而剥夺客户端所需的工具不是一种有效的策略。你的接口必须提供足够的功能来满足客户端的需求。学习在接口设计中正确平衡简单性和完整性，是编程的基本挑战之一。

在许多情况下，接口的客户端不仅关心某个特定函数是否可用，还关心其实现的效率。例如，如果你正在开发一个空中交通管制系统，并需要调用库接口提供的函数，这些函数必须快速返回正确答案。延迟的答案可能与错误答案一样具有毁灭性。


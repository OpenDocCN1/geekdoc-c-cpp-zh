

```
//**********************************************************
// MyProject.h
// Header file for the project MyProject.c
//**********************************************************
//
// System Control registers (SYSCTL)
//
#define SYSCTL_RCGC2_R      (*((volatile uint32_t *)0x400FE108))
#ifndef SYSCTL_RCGC2_GPIOIF
#define SYSCTL_RCGC2_GPIOIF 0x00000020 // Port F Clock Gating Control
#endif
//
// GPIO registers (PORTF)
//
#define GPIO_PORTF_DIR_R    (*((volatile uint32_t *)0x40025400))
#define GPIO_PORTF_DEN_R    (*((volatile uint32_t *)0x4002551C))
#define GPIO_PORTF_DATA_R   (*((volatile uint32_t *)0x400253FC))
```

图 4.23. 使用 #ifndef 避免多重定义。

多次。例如，#ifndef 语句用于图 4.23 所示的头文件 MyProject.h 中，以避免常量 SYSCTL_RCGC2_GPIOIF 的多重定义。

图 4.24 显示了一个示例头文件 Sample.h，其中包含所有应位于头文件中的常用项目。根据实际应用，并非所有项目都必须包含在头文件中。

## 4.5.6.3 实现文件

实现文件可以属于头文件或 C 代码文件。您必须在应用程序文件中包含此实现文件，以使项目正常工作。

使用实现文件的目的是对所有变量、常量和函数提供详细描述。此文件中还应包含一些所需的头文件。详细的函数体应在此文件中给出。根据面向对象编程（OOP）术语，头文件仅为应用程序提供数据或属性，而实现文件包含应用程序的方法或行为。应用程序本身可以被视为一个对象。

建议在头文件、实现文件或应用程序文件中出现以下项目：

- 文件名
- 文件的功能
- 文件的输入和输出

图 4.25 显示了一个实现文件 Sample.c 的示例。

```
// Sample.h
////////////////////////////////////////////////////////
// Include other header files */
#include <at89x52.h> // system header file
#include <c8051f020.h> // system header file
#include "MyProject.h" // user header file

/* Define global constants used in the project */
unsigned char SYSCTL_RCGC2_GPIOF = 0x00000010;
#define SYSCTL_RCGC2_GPIOF
#define SYSCTL_RCGC2_GPIOF 0x00000020 // Port F Clock Gating Control
#endif

/* structure definitions */
typedef struct
{
    uint32_t PF0; // bit0: Port F ?
    uint32_t PF1; // bit1: Port F ?
    uint32_t PF2; // structure used for bit access.
    uint32_t w; // type used for word access.
} PORTF;

/* global variables and constants */
uint32_t GPIO_PORTA_DATA_R;
uint32_t GPIO_PORTB_DIR_R;
uint32_t GPIO_PORTA_DEN_R;

/* prototypes of all functions */
void get_port_port(uint32_t *ptr);
void set_port_port(uint32_t *ptr);
unsigned int read_gpio_state(uint32_t *ptr);
```

图 4.24. 示例头文件 Sample.h。

```
// Sample.c
////////////////////////////////////////////////////////
// Include required header files */
/* include <gpio.h> // the getPort(), setPort() and readPort() are defined in this gpio.h file.

/* assign values to global variables and constants */
uint32_t GPIO_PORTA_DATA_R = 0x40004000;
uint32_t GPIO_PORTB_DIR_R = 0x40004400;
uint32_t GPIO_PORTA_DEN_R = 0x4000451C;

/* details of all functions */
/* void get_port_port(uint32_t *ptr)
{
    uint32_t res;
    res = get_port(uint32_t *ptr);
    return res;
}

void set_port_port(uint32_t *ptr)
{
    setPort(uint32_t *ptr);
}

unsigned int read_gpio_state(uint32_t *ptr)
{
    unsigned int result;
    result = readPort(uint32_t *ptr);
    return result;
}
```

图 4.25. 示例实现文件 Sample.c。

本项目中使用的变量和常量均通过赋予特定值进行初始化。此文件中还提供了详细的函数体。

需要注意的是，三个函数 getPort()、setPort() 和 readPort() 是系统函数，已在系统头文件 <gpio.h> 中定义。要使用它们，需要在此应用程序文件中包含该系统头文件。

## 4.5.6.4 应用程序文件

应用程序文件是项目的核心或主体。它应将所有文件集成在一起，使项目成为一个目标应用程序。

与头文件和实现文件类似，应用程序文件应包含以下项目：

- 项目中使用的其他必要头文件
- 在其他文件中定义的外部变量、常量和函数
- 用于定义项目中其他有用变量和常量的 #define 语句
- 用于定义其他有用结构体和枚举的 struct、union 或 enum 语句
- 项目中使用的全局变量和常量

在某些情况下，一个 C 代码文件（无论是实现文件还是应用程序文件）在某些复杂项目中是不够的，一个项目可能涉及多个 C 代码文件。在这种情况下，不同的变量、常量甚至函数可能在不同文件中声明和定义。您需要在主应用程序文件中使用 extern 语句，以指示编译器在编译时找到并定位它们。这些变量、常量和函数可以被视为全局项目。

通常，不推荐在项目中使用全局项目，并应避免使用。使用任何变量、常量或函数时，应考虑以下几点：

- 使用不同的访问模式，例如 public、private 和 protected，以限制项目中变量、常量和函数的作用域。
- 使用 static 关键字将变量、常量和函数限制为仅在当前文件中使用，即使它们是全局的。
- 使用 const 关键字使任何常量存储在 ROM 空间中，而不是 RAM 空间中。

图 4.26 显示了一个示例应用程序文件 MyProject.c。

## 4.5.6.5 命名约定与定义

从图 4.26 所示的示例应用程序文件中，您可能会对某些变量和常量的定义感到困惑。这些定义与 TM4C123GH6PM 微控制器中使用的外设或 I/O 设备密切相关。在第 2 章的 2.6.3.4 节中，我们已讨论了该微控制器中使用的大多数 GPIO 端口及其地址。

为了使用这些端口，您需要访问位于这些端口上的相关寄存器。为了方便用户使用这些外设以 C 代码开发软件，已建立以下规则，以帮助开发人员轻松快速地构建程序。

- 1. 每个 GPIO 端口包含一组具有唯一地址的相关寄存器。要在 C 代码中访问每个寄存器，根据其地址为每个寄存器应用符号定义。请参阅

```
// **************************************************************
// MyProject.c

// include other header files */
#include <stdio.h>
// system header file
#include <gpio.h>
// system header file
#include "MyProject.h"
// user header file

/* other variables or constants */
// global variables
extern int analoginput;
// global variable in other file

/* define other variables & constants used in the project */
#define GPIO_PORTF_DIR_R (*((volatile uint32_t *)0x40025400))
#define GPIO_PORTF_DEN_R (*((volatile uint32_t *)0x4002551C))
#define GPIO_PORTF_DATA_R (*((volatile uint32_t *)0x400253FC))

int main(void)
{ // Main body of the project
    volatile uint32_t ui32Loop;
    // Volatile variable is a temporary local variable.
    SYSCTL_RCGC2_R = SYSCTL_RCGC2_GPIOF;
    // Enable the GPIO PORTF connected to on-board LED.
    ui32Loop = SYSCTL_RCGC2_R;
    // Do a dummy read to insert a few cycles.

    // Enable the GPIO pin for the LED (PF3). Set the direction as output, and enable the GPIO pin for digital function.
    GPIO_PORTF_DIR_R = 0x08;
    GPIO_PORTF_DEN_R = 0x08;

    while(1)
    { // Loop forever.
        GPIO_PORTF_DATA_R |= 0x08;
        // Turn on the LED.
        for(ui32Loop = 0; ui32Loop < 200000; ui32Loop++)
        {
        }
        // Delay for a bit.
        GPIO_PORTF_DATA_R &= ~(0x08);
        // Turn off the LED.
        for(ui32Loop = 0; ui32Loop < 200000; ui32Loop++)
        {
        }
        // Delay for a bit.
    }
}
```

图 4.26. 示例应用程序文件 MyProject.c。

第 2.6.3.4 节中的表 2.7，以获取有关这些 GPIO 端口及相关地址的更多详细信息。每个 GPIO 端口最常用的寄存器为：数据寄存器 (GPIO_PORTA_DATA_R)、方向寄存器 (GPIO_PORTA_DIR_R)、数字使能寄存器 (GPIO_PORTA_DEN_R) 和备用功能选择寄存器 (GPIO_PORTA_AFSEL_R)。在您的 C 程序中，需要使用这些符号定义作为相关寄存器的名称来访问它们。

- 2. 要使用这些寄存器，应首先使用 #define 语句对其进行声明。事实上，需要根据其地址在 C 代码中定义每个寄存器。由于 C 代码中的地址可以映射为指针，您可以使用指向该寄存器的指针来定义每个寄存器。一种简单的方法是使用 #define 语句逐个定义每个寄存器。更好的方法是为包含所有寄存器的端口定义一个结构体。Port A 数据寄存器的此定义示例是

```
#define GPIO_PORTA_DATA_R ( (*(volatile uint32_t *) 0x40004000))
```

这看起来像是一个双重指针定义。(volatile uint32_t *) 表示这是一个带有 volatile uint32_t 数据类型的指针或地址，而关键字


```
```c
#define UART_IN_USE 0
#define TIMER_FOR_UART 1
#define BAUD_RATE 115200UL

#if (UART_IN_USE == 0)
sio_port = 0;

// SIO port to use (0 = UART0, 1 = UART1), used in DualUarts.c
SetUpUART(UART_IN_USE, BAUD_RATE, TIMER_FOR_UART);

#if (TIMER_FOR_UART == 1)
message "Set Up UART0, at BAUD_RATE bps using Timer 1"
#elif (TIMER_FOR_UART == 2)
#message "Set up UART0, at BAUD_RATE bps using Timer 2"
#else
#error "Wrong Timer for UART0"
#endif
#endif
```
```

![](bbox=[0.3, 0.53, 0.73, 0.81])
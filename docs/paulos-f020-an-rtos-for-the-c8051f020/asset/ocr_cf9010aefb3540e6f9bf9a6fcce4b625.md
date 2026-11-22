```
enum eTasks {CLOCK_SEC, CLOCK_MIN, CLOCK_HOUR, CLOCK_RESET, BLINK});
```

```
// ----------------------------------------
// Global CONSTANTS
// ----------------------------------------
```

```
bit sio_port; /* SIO port to use (0 = UART0, 1 = UART1) */
```

```
sbit LED = P1^6; // green LED: '1' = ON; '0' = OFF
sbit INTO = P0^2; // EXT0 (/INT0) input pin, routed to this port pin // in the port initialisation routine
```

```
struct time { /* structure of the time record */
unsigned char hour; /* hour */ */
unsigned char min; /* minute */ */
unsigned char sec; /* second */
};
```

```
struct time ctime = { 12, 58, 30 }; /* storage for clock time values */
```

![](bbox=[0.122, 0.502, 0.928, 0.882])
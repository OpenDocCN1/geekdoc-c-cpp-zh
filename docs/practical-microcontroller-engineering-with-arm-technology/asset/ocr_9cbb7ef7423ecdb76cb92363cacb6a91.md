```
```c
#include "driverlib/interrupt.h"
#include "driverlib/sysctl.h"
#include "driverlib/gpio.h"
#define INT_CAN0 55 //CAN0
#define GPIO_PF0_CAN0RX 0x00050003
#define GPIO_PF3_CAN0TX 0x00050C03
#define GPIO_PORTF_BASE 0x40025000 //GPIO Port F
#define GPIO_LOCK_KEY 0x4C4F434B //unlocks key for
#define GPIO_O_LOCK 0x00000520 //GPIOCR register
#define GPIO_O_CR 0x00000524 //GPIO Commit register
#define HWREG(x) (*((volatile uint32_t
_t *)(x)))
int rcFlag = 0; //global msg receiving flag
int errFlag = 0; //global error flag
void SimpleDelay(double seconds) //delay subroutine
{
    SysCtlDelay((seconds * 16000000)/3);
}
```
```

# # 10.2.4 Development of the C Source File

Perform the following operations to complete this project:

+   1. Create a new C file named CANSlave.c and add it into the project CANSlave.
+   2. Refer to steps 5~13 in the last project C file CANMaster.c to build the CAN0 interrupt handler CANInt_Handler().
+   Now using the following steps to build the main program int main(void):
+   3. Declare a local integer variable size.
+   4. Declare a new instance tCANMsg based on the CAN data structure tCANMsgObject.
+   5. Use uint8_t rMsgData[4] to declare a receiving data array.
+   6. Use SysCtlClockSet() API function with the arguments SYSCTL_SYSDIV_1|SYSCTL_USE_OSC|SYSCTL_OSC_MAIN|SYSCTL_XTAL_16MHZ to set up the system clock as 16MHz.
+   7. Use SYSCTL->RCGC2 with appropriate value to clock and enable GPIO Ports B and F.
+   8. Use SYSCTL->RCGC0 with appropriate value to clock and enable CAN0 module.
+   9. Use GPIOB->DEN with appropriate value to set PB3~PB0 as digital function pins.
+   10. Use GPIOB->DIR with appropriate value to set PB3~PB0 as output pins.
+   11. Use GPIOF->DEN with appropriate value to set PF3~PF0 as digital function pins.
+   12. Use GPIOF->DIR with appropriate value to set PF3~PF1 as output pins.
+   13. Use the following codes to unlock, configure PF0 pin as CAN0RX pin, lock the GPIOCR register and configure PF3 pin as CAN0TX pin:

```
```c
HWREG(GPIO_PORTF_BASE + GPIO_O_LOCK) = GPIO_LOCK_KEY; //unlock GPIOCR register
HWREG(GPIO_PORTF_BASE + GPIO_O_CR) = 0x1; //enable PF0 to be modified
GPIO_PinConfigure(GPIO_PF0_CAN0RX); //set PF0 as CAN0RX pin
```
```
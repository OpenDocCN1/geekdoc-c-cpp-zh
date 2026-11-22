```
/////////////////////////////////////////////////////////////////
// SDADCPoll.c - Main Application for ADCO - SSD - Channel 1
/////////////////////////////////////////////////////////////////
#include <stdint.h>
#include <stdbool.h>
#include "inc/hw_memmap.h"
#include "inc/hw_types.h"
#include "inc/hw_ints.h"
#include "driverlib/sysctl.h"
#include "driverlib/gpio.h"
int main(void)
{
    uint32_t ui32Value, ssn = 0, sample = 0;
    // Enable clocks for GPIO Ports B & F and ADCO
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOB);
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOF);
    SysCtlPeripheralEnable(SYSCTL_PERIPH_ADC0);
    // Configure GPIO Ports B & F as GPIO_PORT_BASE, GPIO_PIN_3(GPIO_PIN_2[GPIO_PIN_1);
    GPIOPinTypeGPIOOutput(GPIO_PORTF_BASE, GPIO_PIN_3(GPIO_PIN_2[GPIO_PIN_1];
    GPIOIntTypeSet(GPIO_PORTF_BASE, GPIO_PIN_3(GPIO_PIN_2[GPIO_PIN_1];
    GPIOIntRegister(GPIO_PORTF_BASE, GPIO_PIN_3(GPIO_PIN_2[GPIO_PIN_1];
    // Configure ADCO - SS0 - Channel 1 & the First Sample
    ADCSequenceDisable(ADCO_BASE, ssn);
    ADCSequenceConfigure(ADCO_BASE, ssn, ADC_TRIGGER_PROCESSOR, 0);
    ADCSequenceStepConfigure(ADCO_BASE, ssn, sample, ADC_CTL_IE|ADC_CTL_END|
                             ADC_CTL_CH1);
    ADCSequenceEnable(ADCO_BASE, ssn);
    while (1)
    {
        // Trigger the sample sequencer 0 - SS0.
        ADCProcessorTrigger(ADCO_BASE, ssn);
        // Wait until the sample sequence has completed
        while(!ADCIntStatus(ADCO_BASE, ssn, false));
        // Read the value from the ADC.
        ADCSequenceDataGet(ADCO_BASE, ssn, &ui32Value);
        GPIOPinWrite(GPIO_PORTF_BASE, GPIO_PIN_3(GPIO_PIN_2[GPIO_PIN_1, ui32Value >> 8);
        GPIOPinWrite(GPIO_PORTF_BASE, GPIO_PIN_3(GPIO_PIN_2[GPIO_PIN_1,0,
                    ui32Value >> 8);
        ADCIntClear(ADCO_BASE, ssn);
    }
}
```

Figure 7.30. The codes for the source file SDADCPoll.c.

+   - Some system header files must be included, and the path to access those header files should
+   also be added into the project by using C/C++ tab under the Project|Options for
+   Target Target 1' menu item.
+   - The debug adapter Stellaris ICDI must be selected by using the Debug tab under the
+   - Project|Options for Target Target 1' menu item.

Now let's create a new project SDADCPoll under the C:\ARM\Class Projects
\Chapter 7 folder, and add a new c file named SDADCPoll.c into this project.
Enter the codes shown in Figure 7.30 into this source file. Let's have a closer look at
this piece of codes to see how it works.
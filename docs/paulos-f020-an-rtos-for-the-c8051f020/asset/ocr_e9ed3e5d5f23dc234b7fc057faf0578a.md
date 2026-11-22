```
*
* Description : This system call initialises the RTOS variables, task SPs and enables any
*               required interrupts
*
*
* Arguments   : 0   parameter required but not used here,
*               just to keep compatibility with the other basic PaulOS command
*
*
* Returns     : None
*
****************************************************************************************
*/

void OS_INIT_RTOS(uchar TickTimer)
{
   uchar xdata i,j;

   TickTimer = TickTimer;

/* parameter not used here, just to keep compatibility with basic PaulOS */

#if (TICK_TIMER == 0)
   #message "Using Timer 0 as the tick timer"  // compile time message
   IE  &= 0x7F;
   IE  |= 0x02;      /* Set up 8051 IE register, using timer 0 */
   IP  = 0x02;       /* Assign scheduler interrupt high priority */

#elif (TICK_TIMER == 1)
   #message "Using Timer 1 as the tick timer"
   IE  &= 0x7F;
   IE  |= 0x08;      /* Set up 8051 IE register, using timer 1 */
   IP  = 0x08;       /* Assign scheduler interrupt high priority */

#elif (TICK_TIMER == 2)
   #message "Using Timer 2 as the tick timer"
   IE  &= 0x7F;
   IP  = 0x20;       /* Set up 8051 IE register, using timer 2 */
   IP  = 0x20;       /* Assign scheduler interrupt high priority */

#elif (TICK_TIMER == 3)
   #message "Using Timer 3 as the tick timer"
   EIE2 |= 0x01;     /* Set up 8051 IE register, using timer 3 */
   EIP2 = 0x01;      /* Assign scheduler interrupt high priority */

#endif
```
```
void Xtra_Int_2 (void) interrupt 2 using 1
{
    EA = 0;
    Xtra_Int(IE1_INT); /* Passes IE1_INT for identification purposes */
}
#endif
/*
****************************************************************************************
*/
/*
*
* Function name: Xtra_Int_3
*
* Function type: Interrupt Service Routine
*
* Description : This is the Timer 1 ISR whose associated interrupt number is 3.
*
* Arguments : None
*
* Returns : None
*
****************************************************************************************
*/
/*
#if ( (TICK_TIMER != 1) && (!STAND_ALONE_ISR_03) )

void Xtra_Int_3 (void) interrupt 3 using 1
{
    EA = 0;
    Xtra_Int(TF1_INT); /* Passes TF1_INT for identification purposes */
}
#endif
/*
****************************************************************************************
*/
/*
```
```
* Function name: Xtra_Int_8
*
* Function type: Interrupt Service Routine
*
* Description : This is the AD0 interrupt ISR whose associated interrupt number is 8.
*
* Arguments : None
*
* Returns : None
*
********************************************************************************/

```

```
#if (ISTAND_ALONE_ISR_08)
void Xtra_Int_8 (void) interrupt 8 using 1
(
EA = 0;
Xtra_Int(ADOWIN_INT); /* Passes ADOWIN_INT for identification purposes */
}
#endif

```

```
/*
********************************************************************************
*
* Function name: Xtra_Int_9
*
* Function type: Interrupt Service Routine
*
* Description : This is the PCA interrupt ISR whose associated interrupt number is 9.
*
* Arguments : None
*
* Returns : None
*
********************************************************************************
*/

```

```
#if (ISTAND_ALONE_ISR_09)
void Xtra_Int_9 (void) interrupt 9 using 1
(

```
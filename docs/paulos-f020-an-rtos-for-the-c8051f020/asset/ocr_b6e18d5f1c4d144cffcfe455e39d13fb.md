# A.5  C8051F020.H

```
#ifndef _C8051F020_H_
#define _C8051F020_H_
```

```
/***************************************************************************
;
;   Copyright (C) 2001 CYGNAL INTEGRATED PRODUCTS, INC.
;
;   All rights reserved.
;
;
;   FILE NAME   : C8051F020.H
;   TARGET MCUs : C8051F020, 'F021, 'F022, 'F023
;   DESCRIPTION : Register/bit definitions for the C8051F02x product family.
;
;
;   REVISION 1.1
;
;   Extra sfr16 declarations and additional bit definitions have been added to the non-bit-addressable
;   SFRs - P. Debono
;
;***************************************************************************/
```

```
/* BYTE Registers */
```

```
sfr P0    = 0x80;    /* PORT 0                    */
sfr SP    = 0x81 ;    /* STACK POINTER             */
sfr DPL   = 0x82;    /* DATA POINTER - LOW BYTE   */
sfr DPH   = 0x83;    /* DATA POINTER - HIGH BYTE  */
sfr P4    = 0x84;    /* PORT 4                    */
sfr P5    = 0x85;    /* PORT 5                    */
sfr P6    = 0x86;    /* PORT 6                    */
sfr PCON  = 0x87;    /* POWER CONTROL             */
sfr TCON  = 0x88;    /* TIMER CONTROL             */
sfr TMOD  = 0x89;    /* TIMER MODE                */
sfr TL0   = 0x8A;    /* TIMER 0 - LOW BYTE        */
sfr TL1   = 0x8B;    /* TIMER 1 - LOW BYTE        */
sfr TH0   = 0x8C;    /* TIMER 0 - HIGH BYTE       */
sfr TH1   = 0x8D;    /* TIMER 1 - HIGH BYTE       */
sfr CKCON = 0x8E;    /* CLOCK CONTROL             */
sfr PSCTL = 0x8F;    /* PROGRAM STORE R/W CONTROL */
sfr P1    = 0x90;    /* PORT 1                    */
sfr TMR3CN = 0x91;   /* TIMER 3 CONTROL           */
sfr TMR3RLL = 0x92;  /* TIMER 3 RELOAD REGISTER - LOW BYTE */
```
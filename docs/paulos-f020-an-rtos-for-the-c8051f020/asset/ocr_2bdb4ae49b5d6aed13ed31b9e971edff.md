```
/*
*****************************************************************************************
*/
#endif
```

# A.3 Startup_PaulOS_F020.A51

```
S NOMOD51
;*****************************************************************************************
; This file is part of the C51 Compiler package
; Copyright (c) 1988-2002 Keil Elektronik GmbH and Keil Software, Inc.
; modified by Paul Debono in order to
; handle the C8051F020 micro-controller, running the PaulOS RTOS
;*****************************************************************************************
; Startup_PaulOS_F020.A51: This code is executed after processor reset.
;
; To translate this file use A51 with the following invocation:
;
;       A51 Startup_PaulOS_F020.A51
;
; To link the modified Startup_PaulOS_F020.OBJ file to your application use the
; following BL51 invocation:
;
;       BL51 <your object file list>, Startup_PaulOS_F020.OBJ <controls>
;
;*****************************************************************************************
;
; User-defined Power-On Initialization of Memory
;
; With the following EQU statements the initialization of memory
; at processor reset can be defined:
;
;       ; the absolute start-address of IDATA memory is always 0
IDATALEN    EQU 100H    ; the length of IDATA memory in bytes.
;
XDATASTART  EQU 0H      ; the absolute start-address of XDATA memory
XDATALEN    EQU 4096    ; the length of XDATA memory in bytes.
;
PDATASTART  EQU 0H      ; the absolute start-address of PDATA memory
PDATALEN    EQU 0H      ; the length of PDATA memory in bytes.
```
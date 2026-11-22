Because of the similarity between the SD library and the ARM® Flash API Library Functions, we only discuss the top two ways in the following sections.

For the EEPROM programming, we can also use two ways to access internal EEPROM to perform desired reading and writing operations: using the DRA method and the SD method provided by the TiVaWare™ Peripheral Driver Library.

For the bit-band operations, there are no library and API functions available, and therefore we need to build some accessing API functions ourselves to implement this kind of technology.

In the previous sections we have provided detailed discussions about all registers used for flash memory and EEPROM programming in the memory architecture and memory map parts. These provided good bases for programming the flash memory and EEPROM with the Direct Register Access (DRA) method. In the following sections we will concentrate on the TiVaWare™ Peripheral Driver Library since it provides all API functions to enable us to program flash memory and EEPROM with the Software Driver (SD) method.

# 6.6.1 The API Functions Used for Flash Memory Programming

To facilitate developers to build and develop flash memory projects to program and erase flash memory blocks, the TiVaWare™ for C Series package provides a set of API functions. These APIs provide 14 functions for dealing with the on-chip flash. Functions are provided to program and erase the flash, configure the flash protection, and handle the flash interrupts.

The flash memory block can be erased based on a 1-KB block space interval. When erasing, the entire 1-KB block flash memory spaces are reset or changed from all 0s to all 1s. Each block can be protected or marked as read-only or execute-only. The read-only blocks cannot be erased or programmed, protecting the contents of those blocks from being modified. Execute-only blocks cannot be erased or programmed and can only be read by the processor.

The flash memory block can be programmed on a word-by-word basis. The programming process can only make a bit from 1 to 0 (not from 0 to 1). With a flash buffer written function, 32-word can be programmed or written in a flash memory block on one operation.

The timing for the flash is automatically handled by the flash memory controller. The flash controller has the ability to generate an interrupt when an invalid access is attempted, such as reading from execute-only flash. This capability can be used to validate the operation of a program. The flash memory controller can also generate an interrupt when an erase or programming operation has completed.

All of these API functions are located in the TiVaWare™ Peripheral Driver Library and contained at the file flash.c that is located at C:\ti\TivaWare_C_Series-2.0.1.11577\driverlib, with the header file flash.h containing the API declarations for those functions.

In this section we only discuss some of the most popular and important flash API functions. These functions include FlashErase(), FlashProgram(), FlashIntEnable(), FlashIntRegister(), and FlashIntClear(). For some flash memory protecting functions, we will discuss them in Chapter 12.

Table 6.17 lists some most popular and useful flash memory API functions. The point to be noted is that the two API functions listed on the bottom on this list do not belong to
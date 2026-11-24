# SD CARD RESPONSE FORMAT

| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
| 0 | | | | | | | |

- Bit 0: IDLE STATE
- Bit 1: ERASE RESET
- Bit 2: ILLEGAL COMMAND
- Bit 3: COMMAND CRC ERROR
- Bit 4: ERASE SEQUENCE ERROR
- Bit 5: ADDRESS ERROR
- Bit 6: PARAMETER ERROR

Figure 9-10 Response code binary bit encoding format.

Notice CMD0. This command is very important and literally the first command that we need to issue to the SD card. This command tells the SD card to switch into SPI mode. Therefore, we are going to issue this command first, after which the SD card should respond with a response byte of $01 to indicate success. This brings us to Table 9-4, which is a short listing of SD SPI commands that must be supported and their respective response bytes.

# Logging to the SD Card

Through the use of the SD SPI commands, a processor can read from and write to an SD card a sector at a time. The next step would be to implement software for reading a file system from those sectors. We will not cover file systems in this book; however, for further reading see the following:

+   - Chapter_09/Docs/MS_fat_white_paper.doc
+   - http://en.wikipedia.org/wiki/File_Allocation_Table

Instead of creating our own object for SD card support, we will be using the FSRW Spin object by Radical Eye Software. Again, this can be found on the Parallax Object Exchange Web site, or it can be found here:

+   - Chapter_09/Source/CODE/fsrw.spin
+   - Chapter_09/Source/CODE/sdspi.spin

The FSRW SD card object has a number of public methods for mounting, opening, reading, and writing to a file, which are documented in Table 9-5.
accessed by any other functions in this project. Also the lifetime of this subroutine is the same as that of this project.

+   19. In line 39, a while () loop is used to check the BUSY bit (bit 0) on the I2CMCS register to wait for the SDA line to be idle (BUSY = 0).
+   20. When the SDA line is idle, the returned status of the last operation is returned to the main program. This status includes the bit 3 (DATACT), bit 2 (ADRACK), and bit 1 (ERROR) in the I2CMCS register to indicate whether a transmitted data was acknowledged, a transmitted address was acknowledged, or an error has occurred. A 1 on any of these three bits indicates that either a transmitted item was not acknowledged or an error has occurred.
+   21. The I2C1_Write() subroutine starts at line 42. This subroutine is used to transmit the start or initial commands including the slave address, SECONDS register address, and R/S signal to the slave RTC to make the slave ready to provide request data.
+   22. In line 45, the slave address (0x68) is shifted left by 1 bit to make it a slave writing command address 11010000B (refer to Section 8.4.10.1) and assigned to the I2C1_MSA register.
+   23. Then the address of the SECONDS register in the BQ32000, which is xAddr with a value of 0x00, is assigned to the I2C1_MDR register as the first data to be sent to the slave.
+   24. In line 47, the 0x3 (HS_ACK:STOP:START:RUN) = 00011 is written into the I2C1_MCS register and sent to the slave to ask the latter to respond with ACK signal.
+   25. The codes in lines 48 and 49 are used to wait for this transmission to be done and return any error if any of them has occurred.
+   26. Then the first data to be transmitted, which is 0, is written into the I2C1_MDR register in line 50, and a command 0x5 (HS:ACK:STOP:START:RUN) = 00101 is written to the I2C1_MCS register in line 51 to ask the slave to stop any operation after this operation. Since we do not want to transmit any data to the slave, the transmitted data should be 0.
+   27. The codes in lines 52~54 are used to wait the transactions to be done and check any possible error. If any error has occurred, it is returned to the main program in line 55.

Now let's continue to take care of the second part of the source codes for this project, which is shown in Figure 8.60. The codes in this part contain the I2C1_Read() and delay_ms() two subroutines. The first subroutine is used to continuously read multiple bytes transmitted by the slave, and the second subroutine is used to delay some period of time for the project. Let's have a closer look at the codes in this part.

+   1. An infinite while() loop is used to repeatedly get the data from the slave RTC in line 7.
+   2. As we did in the I2C1_Write() subroutine, the codes in lines 9~13 are used to send commands to the slave to start a data operation. These codes include the slave address, the SECONDS register's address, and a R/S bit (= 0).
+   3. In line 14, the slave address is shifted left by one bit and a 1 is added into the LSB of this address to get a slave reading command address 11010001B (refer to Section 8.4.10.1) and assigned to the I2C1_MSA register.
+   4. The parameter 0x7 (HS:ACK:STOP:START:RUN) = 00111 is written to the I2C1_MCS register in line 15 to ask the slave to read the data from the SECONDS register and sent it back the master. This command is executed by one time (start, run and stop this operation).
+   5. The codes in lines 16 and 17 are used to wait for this transmission to be done and return any error if any of them is occurred.
+   6. The requested data obtained from the slave is stored to the local variable data in line 18.
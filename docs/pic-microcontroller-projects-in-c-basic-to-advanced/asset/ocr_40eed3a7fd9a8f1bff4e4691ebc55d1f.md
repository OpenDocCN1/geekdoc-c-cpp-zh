# Reading Data

The SD card in the SPI mode supports single block and multiple block read operations. The host should set the block length, and after a valid read command, the card responds with a response token, followed by a data block and a CRC check. The block length can be between 1 and 512 bytes. The starting address can be any valid address range of the card.

In multiple block read operations, the card sends data blocks with each block having its own CRC check attached to the end of the block.

# Writing Data

The SD card in the SPI mode supports single or multiple block write operations. After receiving a valid write command from the host, the card will respond with a response token and will wait to receive a data block. A 1 byte “start block” token is added to the beginning of every data block. After receiving the data block, the card responds with a “data response” token and the card will be programmed as long as the data block has been received with no errors.

In multiple write operations, the host sends the data blocks one after the other, each preceded with a “start block” token. The card sends a response byte after receiving each data block.

A card can be inserted and removed from the bus without any damage. This is because all data transfer operations are protected by CRC codes, and any bit changes as a result of inserting or removing a card can easily be detected. SD cards operate with a typical supply voltage of 2.7 V. The maximum allowed power supply voltage is 3.6 V. If the card is to be operated from a standard 5.0-V supply, a voltage regulator should be used to drop the voltage to 2.7 V.

The use of an SD card requires the card to be inserted into a special card holder with external contacts (Figure 7.72). Connections can then be made easily to the required card pins.

![](bbox=[0.4, 0.705, 0.62, 0.88])

Figure 7.72: SD Card Holder.
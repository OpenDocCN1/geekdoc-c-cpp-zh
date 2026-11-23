# TABLE 11-2: Information about Classic MIFARE Chips

| MIFARE TYPE | OPERATIONS SPECIFICATIONS | REWRITE CAPABILITIES | AVAILABLE MEMORY | COMMUNICATION SPEED | PRICE RANGE (PRICE PER UNIT) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Classic 1K | ISO 14443A compatible, but NDEF is formatted using a proprietary protocol. | User rewritable; only manufacturer can mark as read-only | 752 bytes | 106kbit/s | Low (~$1 USD) |
| Classic 4K | ISO 14443A compatible, but NDEF is formatted using a proprietary protocol. | User rewritable; only manufacturer can mark as read-only | 3440 bytes | 106kbit/s | Low-Medium (~$2 USD) |

# Retailers

For the hobbyist or newcomer, shopping for NFC tags might be a bit overwhelming, so here are some suggested online retailers:

+   > For U.S.-based developers, Tagstand (www.tagstand.com) offers NFC starter kits with 15 NFC stickers of four varying sizes. You can order custom logo NFC stickers with a minimum batch size of 50 stickers.

+   > For Europeans, Finnish company UPM also offers plain and custom-printed NFC stickers directly or through its TagAge website (www.tagage.net).

+   > You can order high-volume batches of NFC stickers or cards directly from NXP Semiconductors; especially worth exploring when you want to get MIFARE Classic tags write-protected.

+   > If you are an open source hardware tinkerer, Adafruit Industries sells NFC tags in card and key fob form. It also sells the PN532 NFC/RFID controller breakout board, which can be used for experimenting with NFC outside of your Android device, for example, with an Arduino microcontroller. You can find Adafruit’s NFC inventory here: www.adafruit.com/category/55.

Many other online retailers sell NFC tags and you can find them by doing a web search. An important point to remember when buying NFC tags is that some retailers will simply list them as RFID tags, so keep an eye out for the specific NFC frequency of 13.56 MHz.

# General Advantages and Disadvantages of NFC

Why choose NFC technology for your application? And when should you choose an alternative such as QR barcodes or Bluetooth? This section goes into the pros and cons of
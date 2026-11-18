The cheater detection is significant to prevent fraudulent participants before revealing the secret in the sharing system. According to Step 6 in the secret-retrieving procedure, the involved participants can verify the secret QR codes to each other. Without the genuine barcodes, the derived authentication codes are distinct from the original ones. Once the provided QR tags are regarded as “validated”, the authenticated participants thereby are allowed to retrieve the secret with lossless.

In order to demonstrate secret capacity and cheater detectability, Table 1 lists the payloads of the shared secret and the authentication stream. The payloads are determined dynamically according to the given QR barcode in (1). That is, the higher settings of QR version and error correction level can provide larger secret capacity. To cope with the shared secret payload and detectability, the designed scheme can select an adequate QR version and error correction level dynamically to derive the secret QR codes. The maximum secret payload could be 23 to 9,315 bits for QR versions 1-L to 40-H. For the larger QR version, such as version 40-H, there are 405 authentication bits.

# Table 1. The payloads of authentication code and secret of the secret QR barcode.

| Version | L (7%) | | M (15%) | | Q (25%) | | H (30%) | |
|---|---|---|---|---|---|---|---|---|
| | Authentication (bit) | Secret (bit) | Authentication (bit) | Secret (bit) | Authentication (bit) | Secret (bit) | Authentication (bit) | Secret (bit) |
| 1 | 1 | 23 | 1 | 39 | 1 | 47 | 1 | 63 |
| 5 | 1 | 103 | 2 | 190 | 4 | 284 | 4 | 348 |
| 10 | 8 | 280 | 10 | 510 | 16 | 752 | 16 | 880 |
| 15 | 12 | 516 | 20 | 940 | 24 | 1,416 | 36 | 1,692 |
| 20 | 24 | 872 | 48 | 1,616 | 60 | 2,340 | 75 | 2,725 |
| 25 | 36 | 1,212 | 63 | 2,289 | 87 | 3,393 | 105 | 4,095 |
| 30 | 60 | 1,740 | 116 | 3,132 | 160 | 4,640 | 192 | 5,568 |
| 35 | 76 | 2,204 | 152 | 4,104 | 212 | 6,148 | 252 | 7,308 |
| 40 | 125 | 2,875 | 245 | 5,243 | 340 | 7,820 | 405 | 9,315 |
which utilizes the coefficients in the frequency domain, after transforming the image, as the embedding target. The proposed method first transforms the image into integer wavelet coefficients and then exploits Run-Length Encoding (RLE) to compress the secret message into the compression codes. The compression codes are then embedded into integer wavelet coefficients by using Modulus Function and Least Significant Bit Matching (LSB Matching). This method may embed a large number of messages into the image. Notwithstanding, the stego image is still controlled within a certain level.

# 2 Related Works

We introduce the related techniques in the section.

# 2.1 Integer Wavelet Transform (IWT)

Haar proposed a technique to transform the spatial domain data into frequency domain coefficients in 1910. This method has been used in video compression widely. The method processes the image in the horizontal direction first, as shown in Fig. 1. In Fig. 1(a), the A, B, C and D are four pixels. The averages of the sums and differences for each pair of the pixels are placed in the left and right sides of the figure, as shown in Fig. 1(b). The result of horizontal cutting is then processed vertically, as shown in Fig. 2. The W, X, Y and Z in Fig. 2(a) are the four coefficients after the horizontal operation. The averages of the sums and the differences for each pair of the pixels are placed in the up and down sides of the figure, as shown in Fig. 2(b). These coefficients can be classified into four sub-frequency bands LL, HL, LL and HH, where LL is the most important frequency band, as depicted in Fig. 3.

When an image is transformed from spatial domain into frequency domain, the energy of pixels will focus in the low-frequency position. The property is so important that such as a transform is widely used image compression and information hiding.

| A | B | C | D | (A+B)/2 | (C+D)/2 | ... |
|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |

Fig. 1. DWT coefficients in horizontal direction

| W | X | Y | Z | (W+X)/2 | (Y+Z)/2 | ... |
|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |

Fig. 2. DWT coefficients in vertical direction
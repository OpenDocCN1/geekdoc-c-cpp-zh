With eight binary digits, we can represent 256 different values, because we can count from 00000000 up to 11111111, the number we write in decimal as 255:

![](bbox=[0.18, 0.135, 0.82, 0.19])

This is why the RGB values we use are from 0 to 255: because 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255. Behind the scenes, Processing actually uses an eight-digit binary number (in other words, 1 byte) to store each of the three RGB components—eight binary digits for red, eight binary digits for green, and eight binary digits for blue.* An eight-digit binary number is also known as a **byte**.

However, what about binary fractions? Using digits to the right of the binary point, binary fractions must be represented as a combination of quantities of negative powers of 2. In other words, we must be able to combine quantities of halves (2⁻¹), fourths (2⁻²), eighths (2⁻³), sixteenths (2⁻⁴), thirty-seconds (2⁻⁵), and so on, in such a way that equals a given fraction.

![](bbox=[0.28, 0.405, 0.72, 0.465])

This means that, only fractions that can be represented *exactly* as binary digits are ½s, ¼s, ⅛s, 1/16s, and so on, along with any fractions that are combinations of these. For example, ⅝ is written in binary digits as 0.11 because it is equal to ½ + ¼:

![](bbox=[0.38, 0.545, 0.62, 0.605])

However, the overwhelming majority of fractions *cannot* be represented as combinations of these binary fractions. Thus, the problem of inaccuracy in representing *binary* fractions is much worse than the problem of representing decimal fractions accurately. For example, such a basic fraction as 1/10 cannot be stored exactly in binary:

0 . 0001100110011001100110011001100110011001100110011010 . . .

Rather, the result is a repeating binary fraction:

![](bbox=[0.26, 0.775, 0.74, 0.855])
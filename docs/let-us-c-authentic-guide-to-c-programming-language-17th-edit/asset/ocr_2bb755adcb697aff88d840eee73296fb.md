Truly speaking, the range of an Integer constant depends upon the compiler. For compilers like Visual Studio, GCC, it is -2147483648 to +2147483647, whereas for compilers like Turbo C or Turbo C++, the range is -32768 to +32767.

# Rules for Constructing Real Constants

Real constants are often called Floating Point constants. Real constants could be written in two forms—Fractional form and Exponential form. Following rules must be observed while constructing real constants expressed in fractional form:

+   (a) A real constant must have at least one digit.

+   (b) It must have a decimal point.

+   (c) It can be either positive or negative. Default sign is positive.

+   (d) No commas or blanks are allowed within a real constant.

Ex.: +325.34 426.0 -32.76 -48.5792

The exponential form is usually used if the value of the constant is either too small or too large. It, however, doesn't restrict us in any way from using exponential form for other real constants.

In exponential form, the real constant is represented in two parts. The part appearing before 'e' is called mantissa, whereas the part following 'e' is called exponent. Thus 0.000342 can be written in exponential form as 3.42e-4 (which in normal arithmetic means 3.42 x 10^4).

Following rules must be observed while constructing real constants expressed in exponential form:

+   (a) The mantissa part and the exponential part should be separated by a letter e or E.

+   (b) The mantissa part may have a positive or negative sign. Default sign is positive.

+   (c) The exponent must have at least one digit, which may be a positive or negative integer. Default sign is positive.

+   (d) Range of real constants expressed in exponential form is -3.4e38 to 3.4e38.

Ex.: +3.2e-5 4.1e8 -0.2E+3 -3.2e-5
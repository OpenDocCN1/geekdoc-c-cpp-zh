**11. What is a Unicode encoding scheme?** A Unicode encoding scheme (_called_ a Unicode Transformation Format or UTF for _short_) is a standard scheme by which characters in the Unicode space are represented. There are a different number of schemes, each of which has a different emphasis; for example, UTF-8 is a scheme best used when you know you have a lot of data that is ASCII conformant because UTF-8 encodes these efficiently in one byte. However, UTF-8 is a variable byte scheme which might not be an optimal one for file-seeking purposes. UTF-16 is a fixed 2 or 4 byte scheme and if your application uses all BMP characters, then you have 2 bytes representing each character uniformly. UTF-32 is a fixed 4 byte scheme which uses 4 bytes for each number, however that might be considered a waste of space if you do not use characters in planes higher than BMP.

**12. Give the names of the current most common Unicode encoding schemes.** UTF-8, UTF-16, UTF-32

**13. How many assigned code points are there actually in the BMP?** There are actually only the following code point ranges pre-defined in BMP: 0000 – 0D7FF & E000 – FFFF The gap between both ranges is illegal for use for characters that are represented by 2 bytes. Note also that within the 2nd range specified above, E000 to F8FF are not pre-defined; these are “Private Use Areas” within the BMP.

**14. Why is there a gap in the BMP code point ranges?** The reason for this is in order for UTF-16 to have the ability to support the higher code planes than just BMP. The gap in the BMP code point numbering scheme corresponds to the range D800 – DFFF. Values in this range are used to indicate and also represent the fact that a character from a higher code plane than BMP is coming along in the data stream. Recall that UTF-16 uses either 2 or 4 bytes to represent each character. In a given UTF-16 data stream, if all 65536 characters were used to represent characters, how would we be able to know when we should be looking at 2 bytes or 4 bytes? Therefore we need a range of numbers within the 0 – FFFF space that we will use as indicators to let whatever is interpreting the data stream know that it should assess 4 bytes to be interpreted as a character rather than just 2 bytes.

**15. What is the name given to the 1st 2 bytes of a 4 UTF-16 encoded character?** Lead surrogate (formerly known as high surrogate).

**16. What is the number range of the 1st pair of bytes of a 4 byte UTF-16 encoded character?** 0xD800 - 0xDBFF

**17. What is the name given to the 2nd pair of bytes of a 4 byte UTF-16 encoded character?** Trail surrogate (formerly known as low surrogate).

**18. What, in hexadecimal, is the number range of the 2nd pair of bytes of a 4 byte UTF-16 encoded character?** 0xDC00 - 0xDFFF

**19. Describe the ASCII encoding scheme.** ASCII is a character encoding scheme that predates Unicode. It is a 7 bit scheme, thus supporting only 0-127 = 128 characters.
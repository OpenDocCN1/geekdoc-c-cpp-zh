# Figure 14-1 Metadata for two images in a PDF file

```
/XObject Dictionary
/im1 Stream
/Type Name /XObject
/Subtype Name /Image
/Width Integer 758
/Height Integer 581
/BitsPerComponent Integer 8
/ColorSpace Name /DeviceRGB
/Length Integer 1321195
/im2 Stream
/Type Name /XObject
/Subtype Name /Image
/Width Integer 221
/Height Integer 58
/BitsPerComponent Integer 8
/ColorSpace Name /DeviceRGB
/Length Integer 38455
```

You can obtain much more useful information by accessing PDF metadata. The items in Figure 14-1 are just a sample. For example, you can check to see if a PDF has thumbnail images (shown in Figure 14-2 (page 183)) using the code shown in Listing 14-1.

# Listing 14-1 Getting a thumbnail view of a PDF

```
CGPDFDictionaryRef d;
CGPDFStreamRef stream; // represents a sequence of bytes
d = CGPDFPageGetDictionary(page);
// check for thumbnail data
if (CGPDFDictionaryGetStream (d, "Thumb", &stream)) {
    // get the data if it exists
    data = CGPDFStreamCopyData (stream, &format);
}
```

Quartz performs all the decryption and decoding of the data stream for you.

Here's what the code does:

- 1. Gets the number of pages in the document that you previously opened. See “Open the PDF Document” (page 185).
- 2. Retrieves a page to scan. The page numbers start at 1.
- 3. Creates a content stream for the page.
- 4. Creates a scanner for the content stream. You must pass the content stream and the operator table that you previously created and set with callbacks. See “Create and Set Up the Operator Table” (page 185). You can also pass any data that your callbacks need.
- 5. Parses the content stream associated with the scanner, Quartz invokes your callback each time it encounters one of the operators for which you provided a callback.
- 6. Releases the page.
- 7. Releases the scanner.
- 8. Releases the content stream.
- 9. Releases the operator table after scanning all the pages in the PDF.

## PostScript Conversion

The Preview application automatically converts PostScript files to PDF. The Quartz 2D API provides functions you can use to perform PostScript conversion in your application. The Quartz 2D PostScript conversion functions are not available in iOS.

Follow these steps to convert a PostScript document to a PDF document:

- 1. Write callbacks. Quartz communicates the status of per page processes through callbacks.
- 2. Fill a callbacks structure.
- 3. Create a PostScript converter object.
- 4. Create a data provider object for the PostScript file you want to convert.
- 5. Create a data consumer object for the PDF that results from the conversion.
- 6. Perform the conversion.

Each of these steps is discussed in the sections that follow.

## Writing Callbacks

Callbacks provide a way for Quartz to inform your application of the status of the conversion. If your application has a user interface, you can use the status information to provide feedback to the user, as shown in Figure 15-1.

Figure 15-1 A status message for a PostScript conversion application

![](img/27813df55b86de1947bd9777af9951a0_188_0.png)

You can provide callbacks to inform your application that Quartz 2D is:

- Starting the conversion (`CGPSConverterBeginDocumentCallback`). Quartz 2D passes your callback a generic pointer to data you supply.
- Ending the conversion (`CGPSConverterEndDocumentCallback`). Quartz 2D passes your callback a generic pointer to data you supply and a Boolean value that indicates success (`true`) or failure (`false`).
- Starting a page (`CGPSConverterBeginPageCallback`). Quartz 2D passes your callback a generic pointer to data you supply, the page number, and a `CFDictionary` object, which is currently not used.
- Ending a page (`CGPSConverterEndPageCallback`). Quartz 2D passes your callback a generic pointer to data you supply and a Boolean value that indicates success (`true`) or failure (`false`).
- Progressing with the conversion (`CGPSConverterProgressCallback`). This callback is invoked periodically throughout the conversion. Quartz 2D passes your callback a generic pointer to data you supply.
- Sending a message about the process (`CGPSConverterMessageCallback`). There are several kinds of messages that can be sent during a conversion process. The most likely are font substitution messages, and any messages that the PostScript code itself generates. Any PostScript messages written to `stdout` are routed through this callback—typically these are debugging or status messages. In addition, there can be error messages if the document is malformed.

Quartz 2D passes your callback a generic pointer to data you supply and a `CFString` object that contains a message about the conversion.

- Deallocating the PostScript converter object (`CGPSConverterReleaseInfoCallback`). You can use this callback to deallocate the generic pointer if you’ve provided data and to perform any additional postprocessing tasks. Quartz 2D passes your callback a generic pointer to data you supply.

See the `CGPSConverter Reference` for the prototype each callback follows.

## Filling In a Callbacks Structure

You need to assign a version number and the callbacks you created to the appropriate fields of the `CGPSConverterCallbacks` data structure (shown in Listing 15-1). The version is 0. Assign `NULL` to those fields for which you do not supply a callback.

```
Listing 15-1 The PostScript converter callbacks data structure
struct CGPSConverterCallbacks {
    unsigned int version;
    CGPSConverterBeginDocumentCallback beginDocument;
    CGPSConverterEndDocumentCallback endDocument;
    CGPSConverterBeginPageCallback beginPage;
    CGPSConverterEndPageCallback endPage;
    CGPSConverterProgressCallback noteProgress;
    CGPSConverterMessageCallback noteMessage;
    CGPSConverterReleaseInfoCallback releaseInfo;
};
```

## Creating a PostScript Converter Object

You call the function CGPSConverterCreate to create a PostScript converter object. This function takes three parameters:

- A pointer to generic data that you want passed to your callbacks. You can supply NULL if you don't need to provide any data.
- A pointer to a filled-out CGPSConverterCallbacks data structure.
- NULL. This field is reserved for future use.

> **Important:** Although the CGPSConverterConvert function is thread safe (it uses locks to prevent more than one conversion at a time in the same process), it is not thread safe with respect to the Resource Manager. If your application uses the Resource Manager on a separate thread, you should either use locks to prevent CGPSConverterConvert from executing during your usage of the Resource Manager or you should perform your conversions using the PostScript converter in a separate process.

## Creating Data Provider and Data Consumer Objects

You create a data provider object by calling the function CGDataProviderCreateWithURL, supplying a CFURL object that specifies the address of the PostScript file you want to convert.

Similarly, you create a data consumer object by calling the function CGDataConsumerCreateWithURL, supplying a CFURL object that specifies the address of the PDF document that results from the conversion.

## Performing the Conversion

You call the function CGPSConverterConvert to perform the actual conversion from PostScript to PDF. This function takes as parameters:

- A PostScript converter object.
- A data provider object that supplies PostScript data.
- A data consumer object for the converted data.
- NULL. This parameter is reserved for future use.

The function returns true if the conversion is successful.

You can call the function CGPSConverterIsConverting to check whether the conversion is still progressing.

## Text

This chapter describes the basic text support provided by Quartz and shows how to use Quartz 2D text in an application. Quartz 2D provides a limited, low-level interface for drawing text encoded in the MacRoman text encoding and for drawing glyphs. (See CGFont Reference for the font-related API provided by Quartz 2D.)

If you are developing a text application for iOS, look first at Text, Web, and Editing Programming Guide for iOS, which describes text support in iOS. In particular, UIKit provides classes that implement common tasks, making it easy to add text to your application:

- The UILabel class supports drawing one or multiple lines of static text, such as those you might use to identify other parts of your user interface. The base UILabel class provides control over the appearance of your text, including whether it uses a shadow or draws with a highlight. If needed, you can customize the appearance of your text further by subclassing.
- The UITextField class is designed for gathering small amounts of text from the user and performing some immediate action, such as a search operation, based on that text.
- The UITextView class supports the display of text using a custom font, color, and alignment and also supports text editing. You typically use a text view to display multiple lines of text, such as when displaying the body of a large text document.
- The UIFont class provides the interface for getting and setting font information.
- UIKit extends the NSString class to add methods to measure and draw the string within the current graphics context. See NSString UIKit Additions Reference for more information.

If you are developing a text application for Mac OS X that needs to handle text, look first at the Cocoa text system, described in the Cocoa Text Architecture Guide. Cocoa provides full Unicode support, text input and editing, precise text layout and typesetting, font management, and many other advanced text-handling capabilities.

iOS 3.2 and later and Mac OS X both support Core Text, an advanced low-level technology for laying out text and handling fonts. Core Text is designed for high performance and ease of use and allows you to draw Unicode text directly to a graphics context. If you are writing an application that needs precise control over how text is displayed, see Core Text Programming Guide.

If your application needs nothing more than Quartz 2D’s limited ability to render MacRoman glyphs in a graphics context, then read this chapter.

### How Quartz 2D Draws Text

Quartz 2D uses fonts, which are sets of shapes that are associated with characters, to draw text. A character abstractly represents the concept of, for example, a lowercase “b,” the number “2,” or the arithmetic operator “+.” You do not ever see a character on a display device. What you see on a display device is a glyph, the path that serves as the visual representation of the character. One glyph can represent one character, such

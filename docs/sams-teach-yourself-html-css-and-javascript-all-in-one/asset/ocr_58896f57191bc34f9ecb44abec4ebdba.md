# # The frames Array

Rather than referring to frames in a document by name, you can use the frames array. This array stores information about each of the frames in the document. The frames are indexed starting with zero and beginning with the first <frame> tag in the frameset document.

For example, you could refer to the frames defined in the previous example using array references:

+   - parent.frames[0] is equivalent to the topleft frame.
+   - parent.frames[1] is equivalent to the topright frame.
+   - parent.frames[2] is equivalent to the bottomleft frame.
+   - parent.frames[3] is equivalent to the bottomright frame.

You can refer to a frame using either method interchangeably, and depending on your application, you should use the most convenient method. For example, a document with 10 frames would probably be easier to use by number, but a simple two-frame document is easier to use if the frames have meaningful names.

# # Using Inline Frames

Inline frames do not have the same usability issues that regular frames do, but inline frames are used for different reasons. Instead of being a pure layout trick, the <iframe> is used much like an <object> tag—to place a chunk of something within an existing document. In the case of the <object> tag, that “something” is usually multimedia. You can use an <iframe> to embed an entirely separate HTML document, image, or other source. Listing 20.9 and Listing 20.10 show the code to produce the inline frame shown in Figure 20-7.

LISTING 20.9 XHTML Code to Call an <iframe>

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Using an iframe</title>
<style type="text/css">
body { background-color:#CCCCCC; }
```
# 8.12 Specifying Image Properties and Saving Graphics Output

If you are writing a paper or creating a presentation, you may need to access individual graphs. In the Windows operating environment, you can simply copy and paste images when you view them in SAS. Sometimes that may be all you need. However, at other times you may wish to specify the properties of your graphs or save them in files for later use.

**Specifying properties of images** To specify properties for your images, use the ODS GRAPHICS statement with this general form:

```
ODS GRAPHICS / options;
```

Options include

+   - `HEIGHT = n` — specifies the image height in CM, IN, MM, PT, or PX.
+   - `IMAGENAME = 'filename'` — specifies the base image filename. The default name for an image file is the name of its ODS output object. See section 5.2 for a discussion of output objects.
+   - `OUTPUTFMT = file-type` — specifies the graph format. The default varies by destination. Possible values include BMP, GIF, JPEG, PDF, PNG, PS, SVG, TIFF, and many others.
+   - `RESET` — resets options to their defaults.
+   - `WIDTH = n` — specifies the image width in CM, IN, MM, PT, or PX.

In most cases, the default size for graphs is 640 pixels wide by 480 pixels high. If you specify only one dimension (width but not height, or vice versa), then SAS will adjust the other dimension to maintain a default aspect ratio of 4:3.

When you save image files, SAS will append numerals to the end of the image name. For example, if you specify an image name of Final, then your files will be named Final, Final1, Final2, and so on. If you rerun your code, SAS will, by default, continue counting so that the new files will not overwrite the old. Specifying the RESET option before the IMAGENAME= option tells SAS to start over each time.

**Saving graphical output** For some destinations (including PDF and RTF), graphs and tabular output are integrated together in a single file. For other destinations (including LISTING and HTML), graphs are saved separately from tabular output. The option you use to save graphs depends on whether graphs are separate or integrated. But either way, you use an ODS destination statement with this general form:

```
ODS destination-name options;
```

where *destination-name* is your ODS destination such as HTML, LISTING, PDF, or RTF. Options include

+   - `FILE = 'path/filename'` — specifies a path and filename for saving output images from the PDF and RTF destinations. Images will be saved in a single file along with tabular output.
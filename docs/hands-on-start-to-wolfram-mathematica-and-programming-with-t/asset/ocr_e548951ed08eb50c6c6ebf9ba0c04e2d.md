JVX, KML, LEDA, List, LWO, MAT, MathML, Maya, MGF, MIDI, MOL, MOL2, MP3,
MTX, MX, NASACDF, NB, NetCDF, NEXUS, NOFF, OBJ, OFF, OGG, Package, Pajek,
PBM, PCX, PDB, PDF, PGM, PICT, PLY, PNG, PNM, POV, PPM, PXR, QuickTime,
RawBitmap, RawJSON, Real128, Real32, Real64, RIB, RTF, SCT, SDF, SND,
Sparse6, STL, String, SurferGrid, SVG, SWF, Table, TAR, TerminatedString,
TeX, TeXFragment, Text, TGA, TGF, TIFF, TSV, UnsignedInteger128,
UnsignedInteger16, UnsignedInteger24, UnsignedInteger32, UnsignedInteger64,
UnsignedInteger8, UVE, VideoFrames, VRML, VTK, WAV, Wave64, WDX, WebP,
WLNet, X3D, XBM, XHTML, XHTMLMathML, XLS, XLSX, XML, XYZ, ZIP, ZPR)

# Exporting Lists of Numbers

The **Export** command can be used to write a new file based on an expression, like a list, graphic or sound file. This single command can be used to export any of the supported file types.

The simplest form of **Export** takes two arguments: a file name to export the data to and the expression. The expression can take the form of a variable.

```
data11 = ( 3 pi 1/7 5 ;
     4.5 4.75 4.875 ;
     theta 5! N[pi, 10] );
```

The following **Export** statement creates a new file called myExportedFiles.xls and whose contents are the values stored in the variable **data11**. The output for the **Export** command is the file name. Unless given a complete file path, the file is stored in the current working directory.

```
Export["myExportedFile.xlsx", data11]
```

myExportedFile.xlsx

> Is the variable definition necessary here? No, a list can be entered directly as the second argument to the **Export** command rather than using a variable. The advantage to using a variable is convenience.
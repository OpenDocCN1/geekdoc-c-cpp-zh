
## Exercises

- 1. Use free-form input to calculate the average of the following test scores: 93, 86, 68, 94, 91, 88 and 74.

- 2. Use the Wolfram Language to numerically approximate the result from Exercise 1 to two digits.

- 3. Use the Wolfram Language to create a two-statement program, where the variable steps1 is defined as a list of points of the form i - 1, where i goes from 0 to 5, and where the output of defining steps1 is suppressed. For the second statement, find the numeric approximation of the median of the list of points.

- 4. Use the Wolfram Language to find the numeric approximation of the probability of rolling three fair six-sided dice and receiving a sum of 11 or 12.

- 5. The command BinomialDistribution can be used for events where there are a certain number of trials n and a specific success probability p. Use this command to find the probability that a basketball player who makes 80% of his free throws makes three out of his four free throws during a game.

- 6. Use free-form input to find Larry Bird's free throw percentage in his 1985–86 NBA season. Then use the Wolfram Language to compute the probability of Bird making three or four free throws (of an assumed four attempts) in a game during that season.

- 7. Create a three-statement program where the first statement defines the variable labresults1 to be a table of pairs of values of the form (2i - 1, i^2 - 5i + 1), where i goes from 1 to 25. The second statement should find a linear fit of the data and store the result as linearfit1. The third statement should find a quadratic fit of the data and store the result as quadfit1.

- 8. Create a three-statement program where a list plot of labresults1 is stored as vislabresults1, a plot of linearfit1 from 0 to 50 is stored as vislinearfit1 and a plot of quadfit1 from 0 to 50 is stored as visquadfit1.

- 9. Use the Wolfram Language to display the plots for Exercise 8 on a single set of axes.

- 10. Create a two-statement program that creates the variable rolls and assigns to it the outcome of 100 random choices from the list {1, 2, 3, 4, 5, 6}, which are the outcomes of rolling a common, fair, six-sided die. The second statement in the program should create a histogram of the results. (Note: since a "random" command is being used, the results will be different each time the program is run.)

## CHAPTER 19
Importing and Exporting Data

## Introduction

Previous chapters have addressed Mathematica's representation of lists and how they can be used with plotting or charting functions to visualize data. While these examples have used functions like Table to generate data to illustrate the functionality of particular commands, in real-world use, it is very common to import data with which to work. Mathematica supports import and export of many file formats, so regardless of where the data comes from—a spreadsheet application, a digital camera, an audio capture card or specialized hardware—Mathematica is likely to support the file format. Having a single platform like Mathematica for data analysis and visualization is very useful, but this utility is further increased by Mathematica's data processing capabilities, which allow it to combine and deconstruct separate datasets for more intricate analyses.

## Importing an External File

Mathematica supports many different file types for importing, and evaluating the following symbol will show a list of the supported file formats.

```
$ImportFormats
```

```
{3DS, ACO, Affymetrix, AgilentMicroarray, AIFF, ApacheLog, ArcGRID, AU, AVI,
Base64, BDF, Binary, Bit, BMP, Byte, BYU, BZIP2, CDED, CDF, Character16,
Character8, CIF, Complex128, Complex256, Complex64, CSV, CUR, DAE, DBF,
DICOM, DIF, DIMAICS, Directory, DOT, DXF, EDF, EML, EPS, ExpressionJSON,
ExpressionML, FASTA, FASTQ, FCS, FITS, FLAC, GenBank, GeoTIFF, GIF, GPX,
Graph6, Graphlet, GraphML, GRIB, GTOPO30, GXL, GZIP, HarwellBoeing,
HDF, HDF5, HIN, HTML, ICC, ICNS, ICO, ICS, Integer128, Integer16, Integer24,
Integer32, Integer64, Integer8, JCAMC-DX, JPEG, JPEG2000, JSON, JVX, KML,
LaTeX, LEDA, List, LWO, MAT, MathML, MBOX, MDB, MESH, MGF, MIDI, MMCIF,
MOL, MOL2, MP3, MPS, MTG, MTX, MX, NASCADF, NB, NDK, NetCDF, NEXUS,
NOFF, OBJ, ODS, OFF, OGG, OpenEXR, Package, Pajek, PBM, PCX, PDB, PDF,
PGM, PLY, PNG, PNM, PPM, PXR, QuickTime, Raw, RawBitmap, RawJSON,
Real128, Real32, Real64, RIB, RRS, RRT, SCT, SCD, SDTS, SDTDEM, SFF,
SHP, SMILES, SND, SP3, Sparse6, STL, String, SurferGrid, SXC, Table, TAR,
TerminatedString, Text, TGA, TGF, TIFF, TIGER, TLE, TSV, UnsignedInteger128,
UnsignedInteger16, UnsignedInteger24, UnsignedInteger32, UnsignedInteger64,
UnsignedInteger8, USGSDEM, UUE, VCF, VCS, VTK, WAV, Wave64, WDX, WebP,
WLNet, XBM, XHTML, XHTMLMathML, XLS, XLSX, XML, XPORT, XYZ, ZIP}
```

Supported file types range from numeric data to images, to sound, to markup languages, to specialized formats that may include additional metadata. The documentation contains simple examples for each type of file format, and searching for a specific file format is a quick way to find examples of how to work with that type of data.

Instead of having special import commands for different file types, there is a single command, **Import**, that takes a file path as its primary argument. Besides a user's own data, Mathematica also provides example data files as part of its standard installation, and these can be used for testing and exploration. The following command imports a CSV file from this set of example data files by giving its file path to the **Import** command.

```
Import["ExampleData/numberdata.csv"]
```

```
{{1.2, 4.5, 6.7}, {5.4, 1., 0.}, {0., 2.1, 3.1}}
```

> If you search for ExampleData in the documentation, you can learn about what other files are included, along with examples that you can try out. You can also see a complete list of available files by evaluating ExampleData[All].

As long as the file type is supported, **Import** takes care of the heavy lifting and brings the data into the notebook in a form that can be used for further operations. For example, the following command imports a 3D geometry file, which is rendered and can be rotated like all other 3D objects.

```
Import["ExampleData/spikey.dxf"]
```

![](img/60910083cb2403a38f4aea323205abb9_298_0.png)

## Importing Common File Types

A common starting point when importing external files is to import data containing a list of numbers or an array of values, and such files may also contain textual headers or descriptors. Spreadsheet applications typically display and store numeric approximations, so importing a spreadsheet of numbers will usually create a list with approximated values.

> > This means that even if your spreadsheet contained integers like 1, 4 and 10, they might be imported as 1., 4. and 10. to indicate they are approximations. If the values really are integers and the decimal points bother you, then you can pass the list as an argument to the Round command to convert the values to integers.

In the Wolfram Language, blocks of text are represented as strings, and strings are the default representation for text that is imported into the system. Just as it is possible to assign a list of values to a variable directly, a list of values resulting from the **Import** command can also be assigned to a variable. In the following example, the symbol `data1` is assigned a nested list of real numbers and strings that are imported from a spreadsheet file.

```
data1 = Import["ExampleData/population.xls", {"Data", 1}]

{{1.13197 x 10^9, China}, {1.09535 x 10^9, India},
 {2.98444 x 10^8, United States}, {2.45453 x 10^8, Indonesia},
 {1.88078 x 10^8, Brazil}, {1.65804 x 10^8, Pakistan}, {1.47365 x 10^8, Bangladesh},
 {1.42894 x 10^8, Russia}, {1.3186 x 10^8, Nigeria}, {1.27464 x 10^8, Japan}}
```

> > The second argument given to the **Import** command in the preceding example is to specify that only the first worksheet of the spreadsheet should be imported. This topic is covered in much more detail in the following chapter on data manipulation.

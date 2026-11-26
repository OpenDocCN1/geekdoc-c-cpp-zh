# Explanation

This program reads in three lines of an address. Note that in the third line, only a city and ZIP code are entered. The program uses the ZIPSTATE function to obtain the two-character state abbreviation and insert it into the address. Note the use of the ampersand informat modifier on the third line of the INPUT statement. This causes the delimiter to be two or more blanks, so that city names containing blanks can be read correctly. Notice that there are at least two blanks between the city name and the ZIP code. The addresses are then sent to the output device, using PUT statements (see the following listing).

```
Listing of Data Set ZIP_TO_OTHER
Mr. James Joyce
123 Sesame Street
East Rockaway, NY 11518

Mrs. Deborah Goldstein
87 Hampton Corner Road
Flemington, NJ 08822
```

# Functions That Compute Geographical Distance

# Function: GEODIST

**Purpose:** To compute the straight line distance ("as the crow flies") between two sets of latitude and longitude coordinates. By default, the distance is computed in kilometers. If you want your value to be in miles, be sure to use the m option.

```
**Syntax:** `GEODIST(latitude-1, longitude-1, latitude-2, longitude-2 <,options>)`
```

`latitude` is the distance north or south of the equator in degrees or radians (default is degrees). Locations north of the equator have positive values; locations south of the equator have negative values. Values for `latitude` must be between 0 and 90 or 0 and –90 (in degrees) or between –π and +π (in radians).
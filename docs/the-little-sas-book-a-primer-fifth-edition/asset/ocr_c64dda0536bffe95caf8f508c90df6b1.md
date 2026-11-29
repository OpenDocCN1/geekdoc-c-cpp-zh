**Example** A small town sponsors an annual bicycle criterium. That's a race where bicyclists go round and round a loop. The racers compete in three divisions: Youth, Adult, and Masters. The data include each bicyclist's division and the number of laps they completed in one hour. Notice that each line of data contains results for five competitors.

```
```
Adult    44 Adult    33 Youth    33 Masters  38 Adult    40
Masters  32 Youth    32 Youth    38 Youth    33 Adult    47
Masters  37 Masters  46 Youth    34 Adult    42 Youth    24
Masters  33 Adult    44 Youth    35 Adult    49 Adult    38
Adult    39 Adult    42 Adult    32 Youth    42 Youth    31
Masters  33 Adult    33 Masters  32 Youth    37 Masters  40
```
```

The DATA step below reads the raw data from a file named Criterium.dat. Then an SGPLOT procedure creates vertical box plots of the number of laps. The CATEGORY= option tells SAS to create a separate box plot for each division.

```
```sas
DATA bikerace;
   INFILE 'c:\MyRawData\Criterium.dat';
   INPUT Division $ NumberLaps @@;
RUN;
* Create box plot;
PROC SGLPLOT DATA = bikerace;
   VBOX NumberLaps / CATEGORY = Division;
   TITLE 'Bicycle Criterium Results by Division';
RUN;
```
```

Here is the box plot showing the number of laps by division.

![](bbox=[0.306, 0.491, 0.753, 0.745])
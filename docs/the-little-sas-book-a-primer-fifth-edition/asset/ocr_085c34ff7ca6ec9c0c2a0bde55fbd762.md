# 6.9 Writing Multiple Data Sets Using the OUTPUT Statement

![](bbox=[0.148, 0.218, 0.424, 0.323])

Up to this point, all the DATA steps in this book have created a single data set, except for DATA _NULL_ statements which produce no data set at all. Normally you want to make only one data set in each DATA step. However, there may be times when it is more efficient or more convenient to create multiple data sets in a single DATA step. You can do this by simply putting more than one data set name in your DATA statement. The statement below tells SAS to create three data sets named LIONS, TIGERS, and BEARS:

```
```
DATA lions tigers bears;
```
```

If that is all you do, then SAS will write all the observations to all the data sets, and you will have three identical data sets. Normally, of course, you want to create different data sets. You can do that with an OUTPUT statement.

Every DATA step has an implied OUTPUT statement at the end which tells SAS to write the current observation to the output data set before returning to the beginning of the DATA step to process the next observation. You can override this implicit OUTPUT statement with your own OUTPUT statement. The basic form of the OUTPUT statement is

```
```
OUTPUT data-set-name;
```
```

If you leave out the data set name, then the observation will be written to all data sets named in the DATA statement. OUTPUT statements can be used alone or in IF-THEN or DO-loop processing.

```
```
IF family = 'Ursidae' THEN OUTPUT bears;
```
```

**Example** A local zoo maintains a database about the feeding of the animals. A portion of the data appears below. For each group of animals the data include the scientific class, the enclosure those animals live in, and whether they get fed in the morning, afternoon, or both:

| Animal | Class | Enclosure | Feeding |
|---|---|---|---|
| bears | Mammalia | E2 | both |
| elephants | Mammalia | W3 | am |
| flamingos | Aves | W1 | pm |
| frogs | Amphibia | S2 | pm |
| kangaroos | Mammalia | N4 | am |
| lions | Mammalia | W6 | pm |
| snakes | Reptilia | S1 | pm |
| tigers | Mammalia | W9 | both |
| zebras | Mammalia | W2 | am |

To help with feeding the animals, the following program creates two lists, one for morning feedings and one for afternoon feedings.
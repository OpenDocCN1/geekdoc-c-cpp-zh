
- 9. Use **Manipulate** and **CountryData** to create an interactive model that allows a user to choose a country in Asia to see its corresponding flag.

- 10. Use **GenomeLookup** to find the chromosome in which the gene sequence "GGGTATAGGGTATAGAT" appears.

## CHAPTER 22
Using Wolfram|Alpha Data in Mathematica

### Introduction

Previous chapters have outlined how data can be queried from the Wolfram Knowledgebase by using free-form input, and how formal curated data commands can be used to extract precise results from the vast amount of available data. A third method can be used to query data, and that is by using the WolframAlpha command.

The WolframAlpha command can be used to access data when a formal curated data command does not yet exist, and it also delivers data in a structured form that can be used for immediate computation. Like free-form input and the named curated data commands, the WolframAlpha command requires internet connectivity in order to work.

### The WolframAlpha Command

The simplest syntax for the WolframAlpha function takes a single argument as a string, which represents the desired query. The results returned by the WolframAlpha function are the same as they would appear on the Wolfram|Alpha website. As such, if a general query is given, the result may include a lot of information. A specific query may return a single result, and a variety of related results may be displayed as well. The following is an example of a general query.

```
WolframAlpha["caffeine"]
```

Assuming "caffeine" is a chemical compound | Use as a word or a movie instead

Input interpretation: caffeine

- Chemical names and formulas »
- Structure diagram »

3D structure:

![](img/60910083cb2403a38f4aea323205abb9_384_0.png)

- Basic properties »
- Hydrophobicity and permeability properties »
- Basic drug properties »
- Solid properties (at STP) »
- Thermodynamic properties »
- Chemical identifiers »
- NFPA label »
- Safety properties »
- Toxicity properties »

A second argument can be given to the command to control the desired form of the output or to get more specific information. For example, by learning what pods are returned for a specific query by passing "PodIDs" as an argument, the data from a specific pod can be examined.

```
WolframAlpha["caffeine", "PodIDs"]
```

```
{Input, ChemicalNames:Formulas:ChemicalData,
StructureDiagramPod:ChemicalData, 3DStructure:ChemicalData,
Basic:ChemicalData, HydrophobicityPermeabilityProperties:ChemicalData,
DrugNamesProperties:ChemicalData,
SolidProperties:ChemicalData, Thermodynamics:ChemicalData,
ChemicalIdentifiers:ChemicalData, NFPALabel:ChemicalData,
SafetyProperties:ChemicalData, ToxicityProperties:ChemicalData}
```

```
WolframAlpha["caffeine", {"StructureDiagramPod:ChemicalData"}]
```

```
{{{StructureDiagramPod:ChemicalData, 0, Title},
{{StructureDiagramPod:ChemicalData, 0, Scanner},
{{StructureDiagramPod:ChemicalData, 0, ID},
{{StructureDiagramPod:ChemicalData, 0, Position},
{{StructureDiagramPod:ChemicalData, 1, Cell},
{{StructureDiagramPod:ChemicalData, 1, Content},
{{StructureDiagramPod:ChemicalData, 1, Image},
{{StructureDiagramPod:ChemicalData, 1, DataFormats}}}
```

Once the lowest level is reached, a specific piece of data from a specific pod can be retrieved.

```
WolframAlpha["caffeine", {{"StructureDiagramPod:ChemicalData", 1}, "Image"}]
```

![](img/60910083cb2403a38f4aea323205abb9_385_0.png)

When using formal curated data commands like ChemicalData, the function arguments require capitalization. The WolframAlpha command, however, accepts free-form input, so it can accept arguments like “caffeine” or even a certain threshold of misspellings.

Specifying pod IDs and content descriptors with the WolframAlpha command is the most exact way to extract information from Wolfram|Alpha results, but there are some additional ways to get at the data. For example, free-form input queries will often return results that can be expanded by clicking the orange plus icon.

```
population of Illinois
EntityValue[ [Illinois, United States (administrative division)] , population ]
```

```
Input Interpretation:
EntityValue[ [Illinois, United States (administrative division)] , population ]
Illinois population
```

Result:
12,880,580 people (2014)

![](img/60910083cb2403a38f4aea323205abb9_386_0.png)

- Population »
- Comparisons »
- 12,880,580 people

While the **WolframAlpha** command can be used to extract data from any of the pods, right-clicking the pods gives a context menu that allows the data to be copied in a variety of ways; the form of the data is dependent on the type of information displayed in the pod. For example, right-clicking the time series plot of the population allows the data to be copied as time series data, which can be pasted into other commands.

![](img/60910083cb2403a38f4aea323205abb9_387_0.png)

![](img/60910083cb2403a38f4aea323205abb9_387_1.png)

Another useful function displayed when right-clicking Wolfram|Alpha results is the Paste input for menu. Choosing Subpod content from this menu item will paste the syntax for the WolframAlpha command that can be evaluated to retrieve that piece of data.

![](img/60910083cb2403a38f4aea323205abb9_388_0.png)

Another choice in the Paste input for menu is Formatted pod, which will paste the WolframAlpha command to summon a standalone version of the formatted pod that is displayed in the full list of results. Formatted pods maintain their interactive features, such as an interactive tracer that may be displayed when mousing over a set of time series data.

```
WolframAlpha["population of Illinois", {{"History:Population:USStateData", 1}, "Content"}]
```

![](img/60910083cb2403a38f4aea323205abb9_389_0.png)

(from 1810 to 2015) (in millions of people)

The string of text "population of Illinois" works just like it does with free-form input, so it does not require capitalization in order to retrieve a result.

Right-clicking Wolfram|Alpha output provides an easy way to construct a WolframAlpha command to programmatically access a particular result. Once the necessary syntax to use the WolframAlpha command to retrieve a particular piece of data is identified, it can easily be modified to capture related data. Using the same example for the population of Illinois and the methods just discussed, it is easy to find the WolframAlpha command to get the most recent population data directly.

```
WolframAlpha["population of Illinois (US state)", {{"Result", 1}, "NumberData"}]
```

1.286 × 10⁷

The same command can be modified to find the population of the state of Missouri.

```
WolframAlpha["population of Missouri (US state)", {{"Result", 1}, "NumberData"}]
```

6.084 × 10⁶

The next logical step might be to run this command for the rest of the US states. Rather than typing each state name manually, the data can be queried from Wolfram|Alpha and assigned to a variable.

![](img/60910083cb2403a38f4aea323205abb9_390_0.png)

{Arizona, California, Georgia, Indiana, Montana, Ohio, Virginia, Kansas, Massachusetts, Nebraska, Oklahoma, Alaska, South Dakota, Hawaii, Alabama, Arkansas, Colorado, Connecticut, Delaware, Florida, Idaho, Illinois, Iowa, Kentucky, Louisiana, Maine, Maryland, Michigan, Minnesota, Mississippi, Missouri, Nevada, New Hampshire, New Jersey, New Mexico, New York, North Carolina, North Dakota, Oregon, Pennsylvania, Rhode Island, South Carolina, Tennessee, Texas, Utah, Vermont, Washington, West Virginia, Wisconsin, Wyoming}

```
states = {"Arizona", "California", "Georgia", "Indiana", "Montana", "Ohio",
"Virginia", "Kansas", "Massachusetts", "Nebraska", "Oklahoma", "Alaska",
"South Dakota", "Hawaii", "Alabama", "Arkansas", "Colorado", "Connecticut",
"Delaware", "Florida", "Idaho", "Illinois", "Iowa", "Kentucky", "Louisiana",
"Maine", "Maryland", "Michigan", "Minnesota", "Mississippi", "Missouri",
"Nevada", "New Hampshire", "New Jersey", "New Mexico", "New York",
"North Carolina", "North Dakota", "Oregon", "Pennsylvania", "Rhode Island",
"South Carolina", "Tennessee", "Texas", "Utah", "Vermont", "Washington",
"West Virginia", "Wisconsin", "Wyoming"};
```

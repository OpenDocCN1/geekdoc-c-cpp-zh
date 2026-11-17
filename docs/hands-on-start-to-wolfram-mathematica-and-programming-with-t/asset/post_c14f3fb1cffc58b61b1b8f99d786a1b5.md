
```
BarChart[closingPrices[All, 2], ChartLabels -> closingPrices[All, 1]]
```

![](img/60910083cb2403a38f4aea323205abb9_359_0.png)

The ChartLabels option can be switched to ChartLegends to display the years to the right of the bar chart.

## Mathematical Data

The examples thus far have focused on outputting numerical data, but other datasets provide graphical output. PolyhedronData is an example of a command that can be used to return graphics objects instead of pure data.

```
PolyhedronData["Dodecahedron"]
```

![](img/60910083cb2403a38f4aea323205abb9_359_1.png)

Note that this object is interactive like other 3D graphics and figures, allowing for rotation, zooming and panning.

KnotData and GraphData are other curated data commands whose default behavior is to return images of the objects in question.

```
KnotData["FigureEight"]
```

![](img/60910083cb2403a38f4aea323205abb9_360_0.png)

Just like the other curated datasets, free-form input works quite well for visualizing single properties of the data. The previous knot can be created with free-form input.

```
display a figure eight knot
KnotData["FigureEight", "Image"]
```

![](img/60910083cb2403a38f4aea323205abb9_360_1.png)

Once free-form input provides a function name, the proper Mathematica function can then be used to explore the scope of the dataset. For example, clicking the plus icon in the following example reveals that GraphData was used to create the graph.

![](img/60910083cb2403a38f4aea323205abb9_361_0.png)

![](img/60910083cb2403a38f4aea323205abb9_361_1.png)

Other properties for these objects (polyhedra, knots and graphs) are available by querying the available classes, similarly to querying properties.

```
GraphData["PetersenGraph", "Classes"]
{AlmostHamiltonian, ArcTransitive, Biconnected, Bridgeless,
Cage, ChromaticallyUnique, Class2, Connected, Cubic, Cyclic,
DeterminedByResistance, DeterminedBySpectrum, DistanceRegular,
DistanceTransitive, EdgeTransitive, GeneralizedPetersen, Hypohamiltonian,
IGraph, Imperfect, Integral, Kneser, Local, MaximallyNonhamiltonian, Moore,
Noncayley, Nonempty, Noneulerian, Nonhamiltonian, Nonplanar, Odd,
PerfectMatching, Regular, Simple, Snark, SquareFree, StronglyRegular,
Symmetric, Toroidal, Traceable, TriangleFree, UnitDistance, VertexTransitive}
```

Adding a second argument to the curated data command allows a different, nondefault property to be returned.

```
GraphData["PetersenGraph", "ComplementGraph"]
```

![](img/60910083cb2403a38f4aea323205abb9_362_0.png)

> For certain free-form input calculations, there is not a corresponding Wolfram Language function to recreate the query to the dataset. Chapter 22: Using Wolfram|Alpha Data in Mathematica will outline how to use the WolframAlpha function to more effectively use the Wolfram Language with free-form input queries that do not have a corresponding function.

## Geographic Data

CityData is a dataset similar to CountryData but is much larger, since it contains data on most cities in the world. Since there is more redundancy possible with this dataset—thanks to the existence of multiple cities with the same name—CityData commonly uses a list as the first argument to specify a city name along with a state or country to identify the intended element in the list.

CityData includes heuristics that help balance the need for exact syntax with ease of use. For example, when querying for the population of either London or Paris, Mathematica assumes that the user is interested in the most well-known instances of those city names, which are London, England, and Paris, France. By making the first argument a list, the user can specify a different city named Paris, such as Paris, Illinois.

```
CityData["London", "Population"]
8173941 people
```

```
CityData["Paris", "Population"]
2233818 people
```

```
CityData[{"Paris", "Illinois"}, "Population"]
8498 people
```

Use of free-form input can reduce the likelihood that data for an unintended city will be returned. This is a case where free-form input is quite good at accepting additional specifications such as countries or states to differentiate between different bits of data.

![](img/60910083cb2403a38f4aea323205abb9_363_0.png)

CityData includes a variety of interesting properties, like latitude and longitude coordinates and elevation of cities.

```
CityData[{"Chicago", "Illinois", "UnitedStates"}, "Coordinates"]
{41.8376, -87.6818}
```

```
CityData[{"Chicago", "Illinois", "UnitedStates"}, "Elevation"]
179 m
```

```
CityData[{"Boston", "Massachusetts", "UnitedStates"}, "Elevation"]
14 m
```

The natural language processing in free-form input can also usually compare two pieces of information. For example, free-form input can be used to compare the elevation for two specific cities.

```
elevation of boston massachusetts versus the elevation of chicago illinois
{CityData[{"Boston", "Massachusetts", "UnitedStates"}, "Elevation"],
CityData[{"Chicago", "Illinois", "UnitedStates"}, "Elevation"]}
{ 14 m , 179 m }
```

The free-form input parser is very flexible, so it can accept things like "vs." instead of "versus," used in the preceding example.

Some of the data commands have arguments that allow a group of data to be queried. This can be used as a shortcut to fetch only data of interest instead of fetching more than is necessary and then using filtering techniques. An example is the use of **Large** with **CityData** to find all large cities in a region, with large cities being defined as having a population above 100,000.

```
CityData[{"Large", "Illinois", "UnitedStates"}]
```

- { Chicago, Aurora, Rockford, Joliet, Naperville, Springfield, Peoria, Elgin }

Using the approach in the preceding example might be easier than using a command like **Select** to filter the data, although using **Select** does give the user more fine-grained control. For example, **Select** can return all cities with a population above 50,000, or above 500,000, or above 712,684, or whatever number is important for your project.

## Scientific and Technical Data

Commands like ChemicalData, ElementData, GenomeData and ProteinData provide a wealth of information without needing to interrupt a workflow to find and consult additional sources.

Many chemicals and corresponding properties are available.

```
Short[ChemicalData[All]]
{ liquid hydrogen, hydrogen, deuterium hydride, liquid helium, helium, deuterium, tritium deuteride, lithium, lithium hydride, lithium deuteride, beryllium, boron, beryllium hydride, diamond, activated charcoal, graphite, carbon-13, <<44056>>, 1-16:0-lysophosphatidylcholine, 1-18:0-lysophosphatidylcholine, 2-hydroxylaimonobenzoate, 1-carboxymethylpyridinium, adenosylcobinamide-gdp, 1-18:1-lysophosphatidylcholine, 1-18:2-lysophosphatidylcholine, ubiquinol-6, o-sinapoylcholine, polymyxin b sulfate, 3-hexaprenyl-4-hydroxybenzoate, 1-16:0-2-18:1-phosphatidylcholine, n-methylvaline, isowillardine, 7-methylinosine, DL-glyceraldehyde dimer }
```

```
Length[ChemicalData["Properties"]]
```

95

```
ChemicalData["Caffeine", "MoleculePlot"]
```

![](img/60910083cb2403a38f4aea323205abb9_365_0.png)

ElementData can be used to look up information about elements and groups of elements.

```
ElementData["Gold", "MolarVolume"]
```

0.0000102 m³/mol

```
ElementData["NobleGas"]
```

```
{
  helium, neon, argon,
  krypton, xenon, radon, ununoctium
}
```

Much like exploring a complete listing of elements that are available in a curated dataset, the element groups that are available can be found by evaluating a similar command.

```
Short[ElementData["Groups"]]
```

```
{
  actinides, alkali metals, alkaline earth metals,
  antiferromagnetic elements, chalcogens, conductors,
  diamagnetic elements, f-block elements, ferromagnetic elements,
  gaseous elements, group 1 elements, group 10 elements,
  group 11 elements, group 12 elements, group 13 elements,
  group 14 elements, group 15 elements, group 16 elements,
  <<21>>, period 1 elements, period 2 elements,
  period 3 elements, period 4 elements,
  period 5 elements, period 6 elements, period 7 elements, poor metals,
  radioactive elements, rare earth metals, s-block elements,
  semiconductors, solid elements, stable elements,
  super-heavy elements, synthetic elements, transition metals
}
```
